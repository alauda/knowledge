---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - 4.x
---

# How to Migrate Redis Sentinel Instances to Another Node

:::info Applicable Versions
Alauda Container Platform **4.x** with **Alauda Data Services Cache E1** (formerly **Alauda Cache Service for Redis OSS** / **Alauda Cache Service E1**; `redis-operator` 4.x / 5.x, Redis 6.0 / 7.2) using node-local persistent storage (such as TopoLVM).
:::

:::note Terminology
This document uses **Primary** and **Replica** in prose to refer to the main Redis node and its replicas, while preserving the literal `master` and `slave` strings reported by `redis-cli` and operator status fields.
:::

## Issue

A Redis Sentinel instance managed by `redis-operator` uses node-local persistent storage (for example, TopoLVM with `volumeBindingMode: WaitForFirstConsumer`). One or more Kubernetes worker nodes hosting Redis data pods (`rfr-<instance>-*`) or Sentinel pods (`rfs-<instance>-*`) must be decommissioned, replaced, or cleared for maintenance.

Because node-local PersistentVolumes are pinned to their host node, simply deleting or draining a Redis data pod leaves it bound to its existing PVC and forces it to reschedule back onto the original node (or remain `Pending` if that node is cordoned).

## Environment

- **Platform**: Alauda Container Platform (ACP) 4.x.
- **Service**: Alauda Data Services Cache E1 (`middleware.alauda.io/v1` `Redis` with `spec.arch: sentinel`, backed by `RedisFailover` and `RedisSentinel` `databases.spotahome.com/v1`):
  - **Redis data pods**: `StatefulSet` `rfr-<instance>` (pods `rfr-<instance>-0..N`, containers `redis` and `redis-exporter`, PVCs `redis-data-rfr-<instance>-<ordinal>`).
  - **Sentinel pods**: `StatefulSet` `rfs-<instance>` (pods `rfs-<instance>-0..2`, containers `sentinel` and `agent`, **stateless — no PVCs**).
- **Storage**: Node-local CSI storage such as TopoLVM (`ReadWriteOnce`, `WaitForFirstConsumer`).
- **Topology requirement**: At least one healthy Replica (`spec.replicas.sentinel.slave >= 1`) and a healthy Sentinel quorum (typically 3 Sentinel pods, quorum 2).

> Validated on ACP 4.5.0 (Kubernetes `v1.36.4-acp.3`, `topolvm-operator` v4.5.13, `redis-operator` 5.x, Redis 7.2.17): migrated a Replica data pod, triggered `SENTINEL FAILOVER mymaster` and migrated the former Primary data pod, and migrated a stateless Sentinel pod onto different worker nodes with TopoLVM; Sentinel quorum remained healthy (`flags: master`, `num-slaves: 2`, `num-other-sentinels: 2`) and 1,000/1,000 test keys were verified intact on all three data nodes.

## How Node Migration Works

- **Data pods (`rfr-<instance>-*`)**: Deleting a Replica's PVC and pod together causes the `rfr-<instance>` `StatefulSet` to recreate the pod on an eligible schedulable target node with a newly provisioned TopoLVM PVC. Redis automatically rejoins as a Replica and performs a full resynchronization from the current Primary. Data is preserved through replication rather than by moving the underlying local block volume.
- **Primary data pod**: Before migrating the current Primary, trigger a graceful Sentinel-coordinated failover (`SENTINEL FAILOVER mymaster`) so Sentinel promotes a synced Replica and demotes the old Primary to Replica. Then migrate the former Primary as a Replica.
- **Sentinel pods (`rfs-<instance>-*`)**: Because Sentinel pods do not mount persistent volumes, they only need to be deleted **one at a time** while non-target nodes are cordoned so the Sentinel quorum stays intact.

:::warning Safety Rules
- **Never run `SLAVEOF NO ONE` / `REPLICAOF NO ONE` manually on a Replica in Sentinel mode.** Bypassing Sentinel causes split-brain or Sentinel immediately demoting the node back. Always trigger switchover with `SENTINEL FAILOVER mymaster` on a Sentinel pod.
- **Migrate Replicas before the Primary, one pod at a time.** Never delete the PVC of the active Primary.
- **Do not use this procedure on a zero-replica instance (`slave: 0`).** Temporarily scale to at least one Replica and confirm full sync before migrating, or take a backup and restore.
- **Back up data before starting** whenever possible (for example, via a `RedisBackup` snapshot).
:::

## Prerequisites

Set shell variables for your target instance:

```bash
export NS="<namespace>"
export INSTANCE="<redis-instance-name>"
export TARGET_NODE="<target-worker-node>"
export REDIS_PWD="<redis-password>"        # Leave empty if the default user has no password
export SENTINEL_PWD=""                     # Set only if spec.sentinel.passwordSecret is configured
```

### 1. Check Target Node Compute and TopoLVM Capacity

Verify that `$TARGET_NODE` is `Ready`, has enough allocatable CPU/memory, and has sufficient free TopoLVM volume-group space (`capacity.topolvm.cybozu.com/...`, reported in bytes) to provision the migrated PVC(s):

```bash
kubectl get nodes -o wide
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default}{"\n"}{end}'
```

### 2. Check Pod Anti-Affinity Policy

Inspect the `Redis` instance's `affinityPolicy` (default is `SoftAntiAffinity`) and the generated `StatefulSet` affinity rules:

```bash
kubectl -n "$NS" get redis "$INSTANCE" -o jsonpath='{.spec.affinityPolicy}{"\n"}'
kubectl -n "$NS" get sts "rfr-${INSTANCE}" -o jsonpath='{.spec.template.spec.affinity}{"\n"}'
kubectl -n "$NS" get sts "rfs-${INSTANCE}" -o jsonpath='{.spec.template.spec.affinity}{"\n"}'
```

- With default `SoftAntiAffinity` (`preferredDuringSchedulingIgnoredDuringExecution`, weight 100), pods prefer separate nodes but can temporarily share a node if no clean node is available.
- With hard `AntiAffinity` (`requiredDuringSchedulingIgnoredDuringExecution`), a Redis data pod cannot schedule onto a node that already runs another data pod of the same instance (and likewise for Sentinel pods). Ensure a clean replacement node is available before migrating, or the recreated pod will stay `Pending`.

### 3. Verify Current Placement, Replication, and Sentinel Quorum

List all data pods, Sentinel pods, and TopoLVM PVCs:

```bash
kubectl -n "$NS" get pod -l "middleware.instance/name=${INSTANCE}" -o wide
kubectl -n "$NS" get pvc -l "middleware.instance/name=${INSTANCE}" \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n "$NS" get redis "$INSTANCE" \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.ip}{"\t"}{.nodeName}{"\n"}{end}'
```

Verify replication status on each data pod (`-c redis`) and Sentinel health on any Sentinel pod (`-c sentinel`, port `26379`):

```bash
for pod in $(kubectl -n "$NS" get pod -l "app.kubernetes.io/component=redis,middleware.instance/name=${INSTANCE}" -o jsonpath='{.items[*].metadata.name}'); do
  echo "=== $pod ==="
  kubectl -n "$NS" exec "$pod" -c redis -- \
    env REDISCLI_AUTH="$REDIS_PWD" redis-cli INFO replication | \
    grep -E '^(role|connected_slaves|master_host|master_link_status|master_sync_in_progress):'
done

kubectl -n "$NS" exec "rfs-${INSTANCE}-0" -c sentinel -- \
  redis-cli -p 26379 SENTINEL MASTER mymaster | \
  grep -A 1 -E '^(name|ip|port|flags|num-slaves|num-other-sentinels|quorum)$'
```

:::note Sentinel Password and TLS
- If Sentinel authentication is enabled (see [How to Set a Password on Redis Sentinel Nodes](./How_to_Set_Sentinel_Node_Password.md)), run Sentinel commands with `env REDISCLI_AUTH="$SENTINEL_PWD" redis-cli -p 26379 ...`.
- If `spec.enableTLS: true` or `spec.sentinel.enableTLS: true` is enabled, pass `--tls --cacert <ca> --cert <cert> --key <key>` to `redis-cli`.
:::

Confirm `flags` is `master` (not `s_down` or `o_down`), `num-slaves` matches your Replica count, and `num-other-sentinels` matches `sentinel.replicas - 1`.

## Migration Procedure

When evacuating `<source-node>`, migrate pods **one at a time** in this order:

1. Any **Replica** data pods (`rfr-<instance>-*`) on `<source-node>`.
2. The **Primary** data pod (`rfr-<instance>-*`) on `<source-node>`, after triggering `SENTINEL FAILOVER mymaster`.
3. Any **Sentinel** pods (`rfs-<instance>-*`) on `<source-node>`.

### Migrate a Replica Data Pod

Suppose `<replica-pod>` (for example, `rfr-<instance>-2`) is confirmed to have `role:slave` and mounts PVC `redis-data-<replica-pod>`.

#### Step 1 — Confirm the Pod Is a Replica and Record Its Current PV

```bash
export POD="<replica-pod>"
export PVC="redis-data-${POD}"

kubectl -n "$NS" exec "$POD" -c redis -- \
  env REDISCLI_AUTH="$REDIS_PWD" redis-cli ROLE

kubectl -n "$NS" get pvc "$PVC" -o jsonpath='{.spec.volumeName}{"\n"}'
```

The first line of `ROLE` must be `slave`. If it is `master`, follow [Migrate the Primary Data Pod](#migrate-the-primary-data-pod) instead.

#### Step 2 — Restrict Scheduling to the Target Node

Cordon all schedulable nodes **except** `$TARGET_NODE` (keep `<source-node>` cordoned until all pods are evacuated):

```bash
kubectl cordon <source-node> <other-node-1> <other-node-2>
kubectl get nodes
```

Confirm `$TARGET_NODE` is `Ready` without `SchedulingDisabled`.

#### Step 3 — Delete the PVC and Pod Together

Request non-blocking PVC deletion (held by `kubernetes.io/pvc-protection` until the pod exits) and immediately delete the pod:

```bash
kubectl -n "$NS" delete pvc "$PVC" --wait=false
kubectl -n "$NS" delete pod "$POD"
```

#### Step 4 — Uncordon Non-Source Nodes Once Scheduled

Watch until the recreated pod schedules onto `$TARGET_NODE` and its new TopoLVM PVC binds (typically within 5–15 seconds):

```bash
kubectl -n "$NS" get pod "$POD" -o wide
kubectl -n "$NS" get pvc "$PVC" \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

As soon as `$POD` is scheduled on `$TARGET_NODE` with a new PV bound on `$TARGET_NODE`, uncordon the other healthy cluster nodes (leave `<source-node>` cordoned if decommissioning it) so unrelated cluster workloads are not blocked while Redis resynchronizes:

```bash
kubectl uncordon <other-node-1> <other-node-2>
```

#### Step 5 — Wait for Readiness and Verify Replication

Wait for the pod (`2/2`) to become `Ready`:

```bash
kubectl -n "$NS" wait "pod/${POD}" --for=condition=Ready --timeout=180s
```

Verify replication status and key count (`DBSIZE`) on the migrated Replica:

```bash
kubectl -n "$NS" exec "$POD" -c redis -- \
  env REDISCLI_AUTH="$REDIS_PWD" redis-cli INFO replication | \
  grep -E '^(role|master_host|master_link_status|master_sync_in_progress):'

kubectl -n "$NS" exec "$POD" -c redis -- \
  env REDISCLI_AUTH="$REDIS_PWD" redis-cli DBSIZE
```

Confirm `role:slave`, `master_link_status:up`, `master_sync_in_progress:0`, and `DBSIZE` matches the Primary before proceeding.

### Migrate the Primary Data Pod

Before migrating the active Primary pod (`$PRIMARY_POD`), perform a Sentinel-coordinated failover so Sentinel promotes a synced Replica and reconfigures all peers and clients cleanly.

#### Step 1 — Trigger a Graceful Sentinel Failover

Run `SENTINEL FAILOVER mymaster` on any Sentinel pod (`-c sentinel`, port `26379`):

```bash
export PRIMARY_POD="<primary-pod>"

kubectl -n "$NS" exec "rfs-${INSTANCE}-0" -c sentinel -- \
  redis-cli -p 26379 SENTINEL FAILOVER mymaster
```

Expect `OK`. Wait ~10 seconds and confirm that `$PRIMARY_POD` has transitioned to `slave` and Sentinel reports the new Primary IP:

```bash
kubectl -n "$NS" exec "$PRIMARY_POD" -c redis -- \
  env REDISCLI_AUTH="$REDIS_PWD" redis-cli ROLE

kubectl -n "$NS" exec "rfs-${INSTANCE}-0" -c sentinel -- \
  redis-cli -p 26379 SENTINEL GET-MASTER-ADDR-BY-NAME mymaster
```

For failover troubleshooting (such as `NOGOODSLAVE` or Sentinel cooldown windows), see [How to Trigger a Manual Sentinel Failover](./How_to_Trigger_Manual_Sentinel_Failover.md).

#### Step 2 — Migrate the Former Primary as a Replica

Once `$PRIMARY_POD` reports `slave`, follow Steps 1–5 of [Migrate a Replica Data Pod](#migrate-a-replica-data-pod) with `POD="$PRIMARY_POD"` and `PVC="redis-data-${PRIMARY_POD}"`.

### Migrate a Sentinel Pod

Sentinel pods (`rfs-<instance>-*`) are stateless and have no PVCs. Migrate **one Sentinel pod at a time** so the Sentinel quorum stays healthy:

```bash
export SENTINEL_POD="<sentinel-pod-on-source-node>"

# Cordon non-target nodes so only $TARGET_NODE is schedulable
kubectl cordon <source-node> <other-node-1> <other-node-2>

# Delete the Sentinel pod; the rfs-<instance> StatefulSet recreates it on $TARGET_NODE
kubectl -n "$NS" delete pod "$SENTINEL_POD"

# Once scheduled on $TARGET_NODE, uncordon non-source nodes and wait for Ready
kubectl -n "$NS" get pod "$SENTINEL_POD" -o wide
kubectl uncordon <other-node-1> <other-node-2>
kubectl -n "$NS" wait "pod/${SENTINEL_POD}" --for=condition=Ready --timeout=120s
```

Verify that the recreated Sentinel has rejoined the quorum:

```bash
kubectl -n "$NS" exec "rfs-${INSTANCE}-0" -c sentinel -- \
  redis-cli -p 26379 SENTINEL MASTER mymaster | \
  grep -A 1 -E '^(name|ip|port|flags|num-slaves|num-other-sentinels|quorum)$'
```

## Post-Migration Verification

1. **Restore node scheduling** on all nodes that remain active:

   ```bash
   kubectl uncordon <other-node-1> <other-node-2>
   # Also uncordon <source-node> if it is staying in the cluster
   kubectl get nodes
   ```

2. **Confirm no pods or PVCs remain on `<source-node>`** and that `Redis`, `RedisFailover`, and `RedisSentinel` all report `Ready`:

   ```bash
   kubectl -n "$NS" get redis,redisfailover,redissentinel "$INSTANCE"
   kubectl -n "$NS" get pod -l "middleware.instance/name=${INSTANCE}" -o wide
   kubectl -n "$NS" get pvc -l "middleware.instance/name=${INSTANCE}" \
     -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
   ```

3. **Verify replication and data consistency across all data nodes**:

   ```bash
   for pod in $(kubectl -n "$NS" get pod -l "app.kubernetes.io/component=redis,middleware.instance/name=${INSTANCE}" -o jsonpath='{.items[*].metadata.name}'); do
     role=$(kubectl -n "$NS" exec "$pod" -c redis -- env REDISCLI_AUTH="$REDIS_PWD" redis-cli ROLE | head -n 1 | tr -d '\r')
     keys=$(kubectl -n "$NS" exec "$pod" -c redis -- env REDISCLI_AUTH="$REDIS_PWD" redis-cli DBSIZE | tr -d '\r')
     echo "$pod: role=$role dbsize=$keys"
   done
   ```

## Troubleshooting and Notes

- **Pod stays `Pending` after deletion**: Run `kubectl -n "$NS" describe pod "$POD"`. Common causes are insufficient TopoLVM free capacity on `$TARGET_NODE`, hard `AntiAffinity` (`spec.affinityPolicy: AntiAffinity`) preventing placement on a node that already hosts another Redis or Sentinel pod, or all eligible nodes remaining cordoned.
- **Large datasets and replication buffer overflow**: Full resynchronization of a newly recreated Replica under heavy write load can exceed `client-output-buffer-limit` on the Primary. If resync loops, see [Resolve Master-Replica Sync Failure](./How_to_Resolve_Master_Replica_Sync_Failure.md).
- **Brief client reconnection during Primary failover**: `SENTINEL FAILOVER mymaster` briefly interrupts writes (~1–10 seconds) while Sentinel promotes the new Primary and clients refresh the Primary address. Schedule Primary migration inside an appropriate maintenance window.
- **Sentinel cooldown**: Sentinel enforces a `failover-timeout` cooldown (default 3 minutes) between consecutive failovers. Wait for the cooldown to expire if you need to trigger a second manual failover.
