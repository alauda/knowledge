---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - 4.x
---

# How to Migrate Redis Sentinel Pods to Another Node

:::info Applicable Versions
Alauda Data Services Cache E1 4.x and 5.x (formerly Alauda Cache Service for Redis OSS / Alauda Cache Service E1) on ACP 4.x, using node-local storage such as TopoLVM.
:::

## Background

A Sentinel-mode `Redis` instance deploys two `StatefulSet`s:

- `rfr-<instance>`: Redis data pods (`redis` and `redis-exporter` containers), each backed by a `redis-data-rfr-<instance>-<ordinal>` PersistentVolumeClaim (PVC).
- `rfs-<instance>`: Sentinel pods (`sentinel` and `agent` containers), which use no PVCs.

When data pods use node-local storage such as TopoLVM, each PVC is bound to the node where it was created. Evicting or deleting a data pod does not move its volume; to relocate the pod onto another node, you delete its PVC along with the pod while scheduling is restricted to the target node, and let the new pod resynchronize from the current primary. Sentinel pods carry no PVCs and reschedule directly when deleted.

:::danger Do not use `SLAVEOF NO ONE` or wipe the active primary
- Never delete the PVC of the pod currently acting as `master`, and do not run this procedure on a single-node (`slave: 0`) instance.
- To move the current primary, trigger switchover through Sentinel (`SENTINEL FAILOVER mymaster`), **not** by running `SLAVEOF NO ONE` / `REPLICAOF NO ONE` on a replica. Bypassing Sentinel leaves Sentinel unaware of the promotion, causing it to demote the node back or split writes.
:::

## Before You Start

The examples below evacuate `node-0` onto `node-3` for instance `mysentinel` in namespace `demo` (1 primary + 2 replicas, 3 Sentinels, with `node-1` and `node-2` remaining in service).

### 1. Check capacity and anti-affinity

Confirm `node-3` is `Ready` and has enough free TopoLVM capacity (in bytes) for the data PVCs being moved:

```bash
kubectl get nodes -o custom-columns='NODE:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOPOLVM_FREE:.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default'
```

Check `spec.affinityPolicy` on the `Redis` resource:

```bash
kubectl -n demo get redis mysentinel -o jsonpath='{.spec.affinityPolicy}{"\n"}'
```

With the default `SoftAntiAffinity`, pods prefer different nodes but can co-locate if needed. If `AntiAffinity` (hard `requiredDuringSchedulingIgnoredDuringExecution`) is configured, `node-3` must not already run another `rfr-mysentinel-*` data pod (or `rfs-mysentinel-*` Sentinel pod when moving a Sentinel), or the recreated pod will stay `Pending`.

### 2. Check current roles, placement, and Sentinel quorum

List all pods, PVCs, and current replication roles:

```bash
kubectl -n demo get pod -l middleware.instance/name=mysentinel -o wide
kubectl -n demo get pvc -l middleware.instance/name=mysentinel \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n demo get redis mysentinel \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.ip}{"\t"}{.nodeName}{"\n"}{end}'
```

Sample placement where `node-0` hosts `rfr-mysentinel-0` (current primary) and `rfs-mysentinel-2` (one Sentinel), and suppose `rfr-mysentinel-2` is a replica you also want to relocate:

```text
rfr-mysentinel-0   Master   10.244.2.153   192.168.10.10   # node-0
rfr-mysentinel-1   Slave    10.244.2.157   192.168.10.12   # node-2
rfr-mysentinel-2   Slave    10.244.2.158   192.168.10.11   # node-1
```

Confirm Sentinel sees a healthy `master`, both replicas, and both peer Sentinels (`num-slaves` `2`, `num-other-sentinels` `2`). If a Sentinel password is set (see [How to Set a Password on Redis Sentinel Nodes](./How_to_Set_Sentinel_Node_Password.md)), prefix `redis-cli` with `env REDISCLI_AUTH='<sentinel-password>'`:

```bash
kubectl -n demo exec rfs-mysentinel-0 -c sentinel -- \
  redis-cli -p 26379 SENTINEL MASTER mymaster | \
  grep -A 1 -E '^(name|ip|port|flags|num-slaves|num-other-sentinels|quorum)$'
```

## Procedure

Move pods **one at a time**: migrate any replica data pods first, then fail over and migrate the primary data pod, and finally move any Sentinel pod on the node.

### Step 1: Migrate a replica data pod

If a replica data pod (for example `rfr-mysentinel-2`) needs to move to `node-3`, first verify its role is `slave` (omit `REDISCLI_AUTH` if no data password is set; add TLS flags if TLS is enabled):

```bash
kubectl -n demo exec rfr-mysentinel-2 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli ROLE
```

Cordon the other schedulable nodes so only `node-3` can accept new pods, then delete the replica's PVC and pod:

```bash
kubectl cordon node-0 node-1 node-2
kubectl -n demo delete pvc redis-data-rfr-mysentinel-2 --wait=false
kubectl -n demo delete pod rfr-mysentinel-2
```

As soon as `rfr-mysentinel-2` schedules onto `node-3` and its new PVC binds (typically 5–15 seconds), uncordon the healthy bystander nodes (`node-1`, `node-2`) while keeping `node-0` cordoned:

```bash
kubectl -n demo get pod rfr-mysentinel-2 -o wide
kubectl -n demo get pvc redis-data-rfr-mysentinel-2
kubectl uncordon node-1 node-2
```

Wait for `rfr-mysentinel-2` (`2/2`) to become `Ready` and confirm full synchronization has completed:

```bash
kubectl -n demo wait pod/rfr-mysentinel-2 --for=condition=Ready --timeout=180s
kubectl -n demo exec rfr-mysentinel-2 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
  grep -E '^(role|master_host|master_link_status|master_sync_in_progress):'
```

Wait until `master_link_status:up` and `master_sync_in_progress:0` before continuing.

### Step 2: Fail over and migrate the primary data pod (`rfr-mysentinel-0`)

Trigger a manual failover from any Sentinel pod on port `26379` (causing a brief 1–10 second write pause while clients reconnect to the new primary; see [How to Trigger a Manual Sentinel Failover](./How_to_Trigger_Manual_Sentinel_Failover.md) if Sentinel returns `NOGOODSLAVE`):

```bash
kubectl -n demo exec rfs-mysentinel-0 -c sentinel -- \
  redis-cli -p 26379 SENTINEL FAILOVER mymaster
```

Wait ~10 seconds, then verify `rfr-mysentinel-0` now reports `slave` and Sentinel points at the new primary:

```bash
kubectl -n demo exec rfr-mysentinel-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli ROLE
kubectl -n demo exec rfs-mysentinel-0 -c sentinel -- \
  redis-cli -p 26379 SENTINEL GET-MASTER-ADDR-BY-NAME mymaster
```

Once `rfr-mysentinel-0` is confirmed to be `slave`, move it onto `node-3`:

```bash
kubectl cordon node-1 node-2
kubectl -n demo delete pvc redis-data-rfr-mysentinel-0 --wait=false
kubectl -n demo delete pod rfr-mysentinel-0
```

When `rfr-mysentinel-0` is scheduled on `node-3` with a new bound PVC, uncordon `node-1` and `node-2` and wait for the pod to finish syncing:

```bash
kubectl -n demo get pod rfr-mysentinel-0 -o wide
kubectl uncordon node-1 node-2
kubectl -n demo wait pod/rfr-mysentinel-0 --for=condition=Ready --timeout=180s
kubectl -n demo exec rfr-mysentinel-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
  grep -E '^(role|master_host|master_link_status|master_sync_in_progress):'
```

### Step 3: Migrate the Sentinel pod (`rfs-mysentinel-2`)

Sentinel pods have no PVCs. With `node-0` still cordoned, cordon `node-1` and `node-2` if you want `rfs-mysentinel-2` specifically on `node-3` (or leave `node-1` and `node-2` uncordoned if any active node is acceptable), delete the pod, and wait for it to return to `Ready`:

```bash
kubectl cordon node-1 node-2
kubectl -n demo delete pod rfs-mysentinel-2
kubectl -n demo get pod rfs-mysentinel-2 -o wide
kubectl uncordon node-1 node-2
kubectl -n demo wait pod/rfs-mysentinel-2 --for=condition=Ready --timeout=120s
```

If `node-0` is staying in the cluster rather than being retired, uncordon `node-0` now as well.

### Step 4: Verify the instance

Confirm `Redis`, `RedisFailover`, and `RedisSentinel` all report `Ready`, nothing remains on `node-0`, Sentinel sees 2 replicas and 2 peer Sentinels, and `DBSIZE` matches across all data pods:

```bash
kubectl -n demo get redis,redisfailover,redissentinel mysentinel
kubectl -n demo get pod -l middleware.instance/name=mysentinel -o wide
kubectl -n demo get pvc -l middleware.instance/name=mysentinel \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'

kubectl -n demo exec rfs-mysentinel-0 -c sentinel -- \
  redis-cli -p 26379 SENTINEL MASTER mymaster | \
  grep -A 1 -E '^(flags|num-slaves|num-other-sentinels)$'

for pod in rfr-mysentinel-0 rfr-mysentinel-1 rfr-mysentinel-2; do
  kubectl -n demo exec "$pod" -c redis -- \
    env REDISCLI_AUTH='<password>' redis-cli DBSIZE
done
```

## Troubleshooting

- **Recreated pod stays `Pending`**: Inspect `kubectl -n demo describe pod <pod>` for TopoLVM volume-group exhaustion on `node-3`, hard `AntiAffinity` conflicts, or leftover cordons.
- **Replica resync loops on large datasets**: Heavy concurrent writes during RDB transfer can overflow `client-output-buffer-limit` on the primary. See [Resolve Master-Replica Sync Failure](./How_to_Resolve_Master_Replica_Sync_Failure.md).
- **Second manual failover rejected**: Sentinel enforces `failover-timeout` (3 minutes by default) between failovers; wait for that window to elapse before retrying `SENTINEL FAILOVER`.
