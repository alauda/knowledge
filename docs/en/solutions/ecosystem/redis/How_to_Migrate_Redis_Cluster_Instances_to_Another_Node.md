---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - 4.x
---

# How to Migrate Redis Cluster Instances to Another Node

:::info Applicable Versions
Alauda Container Platform **4.x** with **Alauda Data Services Cache E1** (formerly **Alauda Cache Service for Redis OSS** / **Alauda Cache Service E1**; `redis-operator` 4.x / 5.x, Redis 6.0 / 7.2) using node-local persistent storage (such as TopoLVM).
:::

:::note Terminology
This document uses **Primary** and **Replica** in prose to refer to the main Redis shard node and its replicas, while preserving the literal `master` and `slave` strings reported by `redis-cli` and operator status fields.
:::

## Issue

A Redis Cluster instance managed by `redis-operator` uses node-local persistent storage (for example, TopoLVM with `volumeBindingMode: WaitForFirstConsumer`). One or more Kubernetes worker nodes hosting Redis pods must be decommissioned, replaced, or cleared for maintenance.

Because node-local PersistentVolumes are pinned to their host node, simply deleting or draining a Redis pod leaves it bound to its existing PVC and forces it to reschedule back onto the original node (or remain `Pending` if that node is cordoned).

## Environment

- **Platform**: Alauda Container Platform (ACP) 4.x.
- **Service**: Alauda Data Services Cache E1 (`middleware.alauda.io/v1` `Redis` with `spec.arch: cluster`, backed by `DistributedRedisCluster` `redis.kun/v1alpha1` and one `StatefulSet` per shard named `drc-<instance>-<shard>`).
- **Storage**: Node-local CSI storage such as TopoLVM (`ReadWriteOnce`, `WaitForFirstConsumer`).
- **Topology requirement**: Every shard hosting a pod to be migrated must have **at least one healthy Replica** (`spec.replicas.cluster.slave >= 1`).

> Validated on ACP 4.5.0 (Kubernetes `v1.36.4-acp.3`, `topolvm-operator` v4.5.13, `redis-operator` 5.x, Redis 7.2.17): migrated both a Replica pod and a Primary pod (after `CLUSTER FAILOVER`) off a source worker node onto different worker nodes with TopoLVM; all 16,384 slots remained covered and 1,000/1,000 test keys were verified intact.

## How Node Migration Works

When a Redis Cluster pod's PVC and pod are deleted together, the shard's `StatefulSet` recreates the pod, Kubernetes provisions a fresh PVC on an eligible schedulable target node, and `redis-operator` (together with the pod's `agent` sidecar) automatically rejoins the recreated pod into its shard and resynchronizes all data from the shard's Primary via Redis replication. Data is preserved through replication rather than by moving the underlying local block volume.

:::warning Safety Rules
- **Migrate Replicas before Primaries, one pod at a time.** Never delete the PVC of a pod that currently holds the `master` role — always run `CLUSTER FAILOVER` on a healthy Replica in the same shard first, confirm the old Primary has transitioned to `slave`, and only then delete its PVC and pod.
- **Do not use this procedure on shards with zero Replicas (`slave: 0`).** Deleting the sole node's PVC permanently destroys all keys stored in that shard's slots.
- **Back up data before starting** whenever possible (for example, via a `RedisBackup` / `RedisClusterBackup` snapshot).
:::

## Prerequisites

Set shell variables for your target instance to avoid typos in the commands below:

```bash
export NS="<namespace>"
export INSTANCE="<redis-instance-name>"
export TARGET_NODE="<target-worker-node>"
export REDIS_PWD="<redis-password>"   # Leave empty if the default user has no password
```

### 1. Check Target Node Compute and TopoLVM Capacity

Verify that `<target-node>` is `Ready`, has enough allocatable CPU/memory, and has sufficient free TopoLVM volume-group space (`capacity.topolvm.cybozu.com/...`, reported in bytes) to provision the migrated PVC(s):

```bash
kubectl get nodes -o wide
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default}{"\n"}{end}'
```

### 2. Check Pod Anti-Affinity Policy

Inspect the `Redis` instance's `affinityPolicy` (default is `SoftAntiAffinity`) and the generated `StatefulSet` affinity rules:

```bash
kubectl -n "$NS" get redis "$INSTANCE" -o jsonpath='{.spec.affinityPolicy}{"\n"}'
kubectl -n "$NS" get sts "drc-${INSTANCE}-0" -o jsonpath='{.spec.template.spec.affinity}{"\n"}'
```

| `spec.affinityPolicy` | Behavior During Migration |
| --- | --- |
| `SoftAntiAffinity` (default) | Uses `preferredDuringSchedulingIgnoredDuringExecution` (weight 80 within the same shard, weight 20 across the cluster). A pod can move to any uncordoned node with storage capacity, though placing a Primary and its own Replica on different nodes is still strongly recommended. |
| `AntiAffinityInSharding` | Hard (`requiredDuringSchedulingIgnoredDuringExecution`) anti-affinity between Primary and Replica of the same shard. The target node must **not** already host another pod from the same shard (`drc-<instance>-<shard>-*`), or the recreated pod will stay `Pending`. |
| `AntiAffinity` | Hard anti-affinity across all pods of the Redis Cluster. The target node must be a clean node with **no** pods from this Redis instance; add a replacement node before migrating. |

### 3. Verify Current Placement, Roles, and Cluster Health

List pods, PVCs, and current shard roles:

```bash
kubectl -n "$NS" get pod -l "redis.kun/name=${INSTANCE}" -o wide
kubectl -n "$NS" get pvc -l "redis.kun/name=${INSTANCE}" \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n "$NS" get redis "$INSTANCE" \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.ip}{"\t"}{.nodeName}{"\t"}{.slots}{"\n"}{end}'
```

Confirm all 16,384 slots are healthy and no nodes are in `fail` or `pfail` state before making changes. Each Redis Cluster pod on ACP 4.x runs three containers (`redis`, `agent`, `exporter`), so always specify `-c redis`:

```bash
# If password authentication is configured on the default user:
kubectl -n "$NS" exec "drc-${INSTANCE}-0-0" -c redis -- \
  env REDISCLI_AUTH="$REDIS_PWD" redis-cli --cluster check 127.0.0.1:6379

# If the default user has no password configured, omit REDISCLI_AUTH:
# kubectl -n "$NS" exec "drc-${INSTANCE}-0-0" -c redis -- redis-cli --cluster check 127.0.0.1:6379
```

:::note TLS-Enabled Instances
If `spec.enableTLS: true` is enabled on the `Redis` CR, pass `--tls --cacert <ca> --cert <cert> --key <key>` (using the mounted certificate paths inside the `redis` container) to every `redis-cli` invocation.
:::

Expect `[OK] All nodes agree about slots configuration.` and `[OK] All 16384 slots covered.` Do not proceed if any slot is open or any node is marked `fail`.

## Migration Procedure

Repeat the relevant section below **one pod at a time** for every pod hosted on the node you want to evacuate. Always finish migrating all **Replica** pods on the source node before failing over and migrating any **Primary** pods on that node.

### Migrate a Replica Pod

Suppose `<replica-pod>` (for example, `drc-<instance>-2-1`) is confirmed to have role `Slave` and its PVC is `redis-data-<replica-pod>`.

#### Step 1 — Confirm the Pod Is a Replica

```bash
export POD="<replica-pod>"
export PVC="redis-data-${POD}"

kubectl -n "$NS" exec "$POD" -c redis -- \
  env REDISCLI_AUTH="$REDIS_PWD" redis-cli ROLE
```

The first line of output must be `slave`. If it is `master`, follow [Migrate a Primary Pod](#migrate-a-primary-pod) instead.

Record the current PV name so you can confirm a fresh volume is created on the target node:

```bash
kubectl -n "$NS" get pvc "$PVC" -o jsonpath='{.spec.volumeName}{"\n"}'
```

#### Step 2 — Restrict Scheduling to the Target Node

Cordon all schedulable nodes **except** `$TARGET_NODE` so the recreated pod lands only on `$TARGET_NODE` (keep the source node cordoned throughout the entire evacuation):

```bash
kubectl cordon <source-node> <other-node-1> <other-node-2>
kubectl get nodes
```

Confirm `$TARGET_NODE` shows `Ready` (without `SchedulingDisabled`).

#### Step 3 — Delete the PVC and Pod Together

Because `kubernetes.io/pvc-protection` holds a PVC in `Terminating` while a pod still mounts it, request non-blocking PVC deletion first and immediately delete the pod:

```bash
kubectl -n "$NS" delete pvc "$PVC" --wait=false
kubectl -n "$NS" delete pod "$POD"
```

#### Step 4 — Uncordon Non-Source Nodes Once Scheduled

Watch until the recreated pod is assigned to `$TARGET_NODE` and its new PVC is bound (typically within 5–15 seconds):

```bash
kubectl -n "$NS" get pod "$POD" -o wide
kubectl -n "$NS" get pvc "$PVC" \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

As soon as `$POD` is scheduled on `$TARGET_NODE` with a new PV bound on `$TARGET_NODE`, uncordon the other healthy cluster nodes (leave `<source-node>` cordoned if you are decommissioning it) so unrelated workloads are not blocked while Redis finishes resynchronizing:

```bash
kubectl uncordon <other-node-1> <other-node-2>
```

#### Step 5 — Wait for Readiness and Verify Replication

Wait for all three containers (`3/3`) to become `Ready`:

```bash
kubectl -n "$NS" wait "pod/${POD}" --for=condition=Ready --timeout=180s
```

Verify that the recreated pod automatically rejoined its shard as a synced Replica and that all slots remain healthy:

```bash
kubectl -n "$NS" exec "$POD" -c redis -- \
  env REDISCLI_AUTH="$REDIS_PWD" redis-cli INFO replication | \
  grep -E '^(role|master_host|master_link_status|master_sync_in_progress):'

kubectl -n "$NS" exec "$POD" -c redis -- \
  env REDISCLI_AUTH="$REDIS_PWD" redis-cli --cluster check 127.0.0.1:6379
```

Confirm:

- `role:slave`, `master_link_status:up`, `master_sync_in_progress:0`.
- `CLUSTER NODES` lists no `fail` or `pfail` entries.
- `[OK] All nodes agree about slots configuration.` and `[OK] All 16384 slots covered.`

### Migrate a Primary Pod

Suppose `<primary-pod>` (for example, `drc-<instance>-0-0`) is currently a shard Primary (`master`) and `<peer-replica-pod>` (for example, `drc-<instance>-0-1`) is a healthy Replica in the **same shard** (`drc-<instance>-0`).

#### Step 1 — Verify the Peer Replica Is Fully Synced

```bash
export PRIMARY_POD="<primary-pod>"
export PEER_REPLICA_POD="<peer-replica-pod>"

kubectl -n "$NS" exec "$PEER_REPLICA_POD" -c redis -- \
  env REDISCLI_AUTH="$REDIS_PWD" redis-cli INFO replication | \
  grep -E '^(role|master_host|master_link_status|master_sync_in_progress):'
```

Confirm `role:slave`, `master_link_status:up`, and `master_sync_in_progress:0`.

#### Step 2 — Run `CLUSTER FAILOVER` on the Peer Replica

Run `CLUSTER FAILOVER` inside the **Replica pod** (`$PEER_REPLICA_POD`) — **not** on the Primary pod:

```bash
kubectl -n "$NS" exec "$PEER_REPLICA_POD" -c redis -- \
  env REDISCLI_AUTH="$REDIS_PWD" redis-cli CLUSTER FAILOVER
```

Expect `OK`. Confirm that `$PRIMARY_POD` has stepped down to `slave` and `$PEER_REPLICA_POD` is now `master`:

```bash
kubectl -n "$NS" exec "$PRIMARY_POD" -c redis -- \
  env REDISCLI_AUTH="$REDIS_PWD" redis-cli ROLE
kubectl -n "$NS" exec "$PEER_REPLICA_POD" -c redis -- \
  env REDISCLI_AUTH="$REDIS_PWD" redis-cli ROLE
```

#### Step 3 — Migrate the Former Primary as a Replica

Now that `$PRIMARY_POD` is a Replica, follow Steps 1–5 of [Migrate a Replica Pod](#migrate-a-replica-pod) with `POD="$PRIMARY_POD"` and `PVC="redis-data-${PRIMARY_POD}"`.

## Post-Migration Verification

After all target pods have been moved off `<source-node>`:

1. **Confirm scheduling is restored** on all nodes that should remain active:

   ```bash
   kubectl uncordon <other-node-1> <other-node-2>
   # Also uncordon <source-node> if it is staying in the cluster
   kubectl get nodes
   ```

2. **Confirm no pods or PVCs remain on `<source-node>`** and that the `Redis` CR reports `Ready`:

   ```bash
   kubectl -n "$NS" get redis "$INSTANCE"
   kubectl -n "$NS" get pod -l "redis.kun/name=${INSTANCE}" -o wide
   kubectl -n "$NS" get pvc -l "redis.kun/name=${INSTANCE}" \
     -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
   ```

3. **Run a final cluster integrity check** from any pod:

   ```bash
   kubectl -n "$NS" exec "drc-${INSTANCE}-0-0" -c redis -- \
     env REDISCLI_AUTH="$REDIS_PWD" redis-cli CLUSTER NODES
   kubectl -n "$NS" exec "drc-${INSTANCE}-0-0" -c redis -- \
     env REDISCLI_AUTH="$REDIS_PWD" redis-cli --cluster check 127.0.0.1:6379
   ```

## Troubleshooting and Notes

- **Pod stays `Pending` after deletion**: Run `kubectl -n "$NS" describe pod "$POD"`. Common causes are insufficient TopoLVM free volume-group capacity on `$TARGET_NODE`, an overly strict `affinityPolicy` (`AntiAffinityInSharding` or `AntiAffinity`) preventing placement on a node that already runs a peer pod, or all eligible nodes remaining cordoned.
- **Large datasets and replication buffer overflow**: During full resynchronization of a newly recreated Replica, heavy write traffic or large RDB transfers can trigger a `client-output-buffer-limit` disconnect on the Primary. If resync loops, see [Resolve Master-Replica Sync Failure](./How_to_Resolve_Master_Replica_Sync_Failure.md).
- **Stale `fail` entries on dynamic-IP CNIs**: With Kube-OVN (ACP's default CNI), StatefulSet pods preserve their IP across recreation and `redis-operator` automatically reconciles cluster membership with no orphaned entries. On CNIs that assign a new pod IP (such as Calico), if an orphaned `fail` node remains in `CLUSTER NODES` after migration, clean it up using [Cleanup Invalid Redis Cluster Nodes](./How_to_Cleanup_Invalid_Cluster_Nodes.md).
- **Avoid migrating a second pod before the first finishes resyncing**: Moving two pods of the same shard simultaneously causes data loss and `CLUSTERDOWN`.
