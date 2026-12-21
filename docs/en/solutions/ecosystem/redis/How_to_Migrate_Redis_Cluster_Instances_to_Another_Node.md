---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - 4.x
---

# How to Migrate Redis Cluster Pods to Another Node

:::info Applicable Versions
Alauda Data Services Cache E1 4.x and 5.x (formerly Alauda Cache Service for Redis OSS / Alauda Cache Service E1) on ACP 4.x, using node-local storage such as TopoLVM.
:::

## Background

A TopoLVM volume stays on the worker node that provisioned it. When that node needs to be drained or decommissioned, evicting a Redis pod does not move its storage: the recreated pod still references its existing PersistentVolumeClaim (PVC), so it either schedules back onto the original node or remains `Pending` once that node is cordoned.

To move a Redis Cluster pod onto another node, delete its PVC together with the pod while scheduling is restricted to the target node. The shard's `StatefulSet` creates a fresh PVC on the target node, and `redis-operator` (together with the pod's `agent` sidecar) rejoins the empty pod to its shard and replicates the data back from the shard's primary.

:::danger Shards without replicas lose data
Deleting a pod's PVC wipes that pod's local copy of the shard. Every shard you touch must have at least one synced replica (`spec.replicas.cluster.slave >= 1`), and you must fail a primary over to its replica **before** deleting its PVC. Never delete the PVC of a pod whose current role is `master`, and do not use this procedure on a zero-replica cluster.
:::

## Before You Start

The examples below evacuate `node-0` onto a replacement node `node-3` for instance `mycluster` in namespace `demo` (3 shards, 1 replica per shard, `node-1` and `node-2` remaining in service).

### 1. Check capacity and anti-affinity

Confirm `node-3` is `Ready` and has enough free TopoLVM volume-group capacity (reported in bytes on the node annotation) for the PVCs you plan to move:

```bash
kubectl get nodes -o custom-columns='NODE:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOPOLVM_FREE:.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default'
```

Check `spec.affinityPolicy` on the `Redis` resource (defaults to `SoftAntiAffinity` when unset):

```bash
kubectl -n demo get redis mycluster -o jsonpath='{.spec.affinityPolicy}{"\n"}'
```

- `SoftAntiAffinity` uses `preferredDuringSchedulingIgnoredDuringExecution`, so pods can land on any uncordoned node with storage space, though keeping a primary and its replica on separate nodes is still good practice.
- `AntiAffinityInSharding` enforces hard anti-affinity within each shard (`drc-mycluster-<shard>-*`); the target node cannot already host another pod from the same shard.
- `AntiAffinity` enforces hard anti-affinity across the entire instance; the target node cannot host any `drc-mycluster-*` pod, so a spare worker node is required.

### 2. Inspect pod placement and cluster health

Check which pods and PVCs sit on `node-0` and which role each pod currently holds:

```bash
kubectl -n demo get pod -l redis.kun/name=mycluster -o wide
kubectl -n demo get pvc -l redis.kun/name=mycluster \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n demo get redis mycluster \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.ip}{"\t"}{.nodeName}{"\t"}{.slots}{"\n"}{end}'
```

Sample output showing `node-0` (`192.168.10.10`) hosting one primary (`drc-mycluster-0-0`) and one replica (`drc-mycluster-2-1`):

```text
drc-mycluster-0-0   Master   10.244.2.44   192.168.10.10   [0-5461]
drc-mycluster-0-1   Slave    10.244.2.53   192.168.10.11
drc-mycluster-1-0   Master   10.244.2.45   192.168.10.11   [5462-10922]
drc-mycluster-1-1   Slave    10.244.2.55   192.168.10.12
drc-mycluster-2-0   Master   10.244.2.46   192.168.10.12   [10923-16383]
drc-mycluster-2-1   Slave    10.244.2.54   192.168.10.10
```

Verify that all 16,384 hash slots are covered and no node is in `fail` state before changing anything. Each pod runs three containers (`redis`, `agent`, `exporter`), so pass `-c redis`. Omit `REDISCLI_AUTH` if the `default` user has no password; add `--tls --cacert ... --cert ... --key ...` if TLS is enabled:

```bash
kubectl -n demo exec drc-mycluster-0-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli --cluster check 127.0.0.1:6379
```

Stop and resolve any open slots or `fail` nodes first if the check does not end with `[OK] All 16384 slots covered.`

## Procedure

Move pods **one at a time**, starting with replicas and handling primaries after failing them over.

### Step 1: Migrate the replica pod (`drc-mycluster-2-1`)

Confirm the pod on `node-0` is still a replica:

```bash
kubectl -n demo exec drc-mycluster-2-1 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli ROLE
```

The first line must read `slave`.

Cordon the source node and the other worker nodes so `node-3` is the only schedulable node with TopoLVM storage (if control-plane nodes are schedulable in your cluster, cordon them as well):

```bash
kubectl cordon node-0 node-1 node-2
```

Delete the pod's PVC and pod together. `kubernetes.io/pvc-protection` holds the PVC in `Terminating` until the pod exits, so pass `--wait=false` on the PVC delete:

```bash
kubectl -n demo delete pvc redis-data-drc-mycluster-2-1 --wait=false
kubectl -n demo delete pod drc-mycluster-2-1
```

Once the replacement pod is scheduled onto `node-3` and its new PVC is `Bound` (usually within 10–15 seconds), uncordon `node-1` and `node-2` right away so other workloads in the cluster are not blocked while Redis syncs. Leave `node-0` cordoned:

```bash
kubectl -n demo get pod drc-mycluster-2-1 -o wide
kubectl -n demo get pvc redis-data-drc-mycluster-2-1
kubectl uncordon node-1 node-2
```

Wait for all three containers (`3/3`) to report `Ready` and confirm replication has finished before touching the next pod:

```bash
kubectl -n demo wait pod/drc-mycluster-2-1 --for=condition=Ready --timeout=180s
kubectl -n demo exec drc-mycluster-2-1 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
  grep -E '^(role|master_host|master_link_status|master_sync_in_progress):'
```

Expected output:

```text
role:slave
master_host:10.244.2.46
master_link_status:up
master_sync_in_progress:0
```

### Step 2: Fail over the primary pod (`drc-mycluster-0-0`)

`drc-mycluster-0-0` is the primary of shard 0. Before deleting its volume, verify that its peer replica `drc-mycluster-0-1` is connected and caught up:

```bash
kubectl -n demo exec drc-mycluster-0-1 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
  grep -E '^(role|master_link_status|master_sync_in_progress):'
```

Run `CLUSTER FAILOVER` **inside the peer replica** (`drc-mycluster-0-1`), not inside the primary:

```bash
kubectl -n demo exec drc-mycluster-0-1 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli CLUSTER FAILOVER
```

Confirm `drc-mycluster-0-0` has stepped down to `slave`:

```bash
kubectl -n demo exec drc-mycluster-0-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli ROLE
```

### Step 3: Migrate the former primary (`drc-mycluster-0-0`)

With `drc-mycluster-0-0` now acting as a replica, move it to `node-3` the same way:

```bash
kubectl cordon node-1 node-2
kubectl -n demo delete pvc redis-data-drc-mycluster-0-0 --wait=false
kubectl -n demo delete pod drc-mycluster-0-0
```

Wait until `drc-mycluster-0-0` is assigned to `node-3` and `redis-data-drc-mycluster-0-0` binds to a new volume, then uncordon `node-1` and `node-2` (and `node-0` as well if it is returning to service rather than being retired):

```bash
kubectl -n demo get pod drc-mycluster-0-0 -o wide
kubectl uncordon node-1 node-2
kubectl -n demo wait pod/drc-mycluster-0-0 --for=condition=Ready --timeout=180s
```

### Step 4: Verify the cluster

Confirm the `Redis` CR is `Ready`, no pods or PVCs remain on `node-0`, and all slots and replicas agree:

```bash
kubectl -n demo get redis mycluster
kubectl -n demo get pod -l redis.kun/name=mycluster -o wide
kubectl -n demo get pvc -l redis.kun/name=mycluster \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n demo exec drc-mycluster-0-1 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli --cluster check 127.0.0.1:6379
```

## Troubleshooting

- **Recreated pod stays `Pending`**: Check `kubectl -n demo describe pod <pod>`. Either `node-3` lacks TopoLVM space in the StorageClass's device class, a hard `affinityPolicy` (`AntiAffinityInSharding` or `AntiAffinity`) blocks co-location with a pod already on `node-3`, or all eligible nodes are still cordoned.
- **Full resync drops repeatedly on large shards**: Heavy writes during initial RDB transfer can overflow the primary's `client-output-buffer-limit` for replicas. See [Resolve Master-Replica Sync Failure](./How_to_Resolve_Master_Replica_Sync_Failure.md).
- **Orphaned `fail` entry in `CLUSTER NODES`**: On Kube-OVN, `StatefulSet` pod IPs persist across recreation and `redis-operator` reconciles membership without leftover entries. On CNIs that assign a new pod IP (such as Calico), if an old node ID stays in `fail` state after migration, remove it with [Cleanup Invalid Redis Cluster Nodes](./How_to_Cleanup_Invalid_Cluster_Nodes.md).
