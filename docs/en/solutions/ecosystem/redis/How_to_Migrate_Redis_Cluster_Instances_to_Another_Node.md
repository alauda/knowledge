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
Alauda Data Services Cache E1 4.x and 5.x (formerly Alauda Cache Service for Redis OSS / Alauda Cache Service E1) on ACP 4.x, using dynamically provisioned node-local storage such as TopoLVM.
:::

## Background

A TopoLVM volume stays on the worker node that provisioned it. When that node needs to be drained or decommissioned, evicting a Redis pod does not move its storage: the recreated pod still references its existing PersistentVolumeClaim (PVC), so it either schedules back onto the original node or remains `Pending` once that node is cordoned.

To move a Redis Cluster pod onto another node, delete its PVC together with the pod while scheduling is restricted to the target node. The shard's `StatefulSet` creates a fresh PVC on the target node, and `redis-operator` (together with the pod's `agent` container) rejoins the empty pod to its shard and replicates the data back from the shard's primary.

:::danger Shards without replicas lose data
Deleting a pod's PVC wipes that pod's local copy of the shard. Every shard you migrate must have at least one synced replica (`spec.replicas.cluster.slave >= 1`), and you must fail a primary over to its replica **before** deleting its PVC. Never delete the PVC of a pod whose current role is `master`, and do not run this procedure on a zero-replica cluster.
:::

## Prerequisites {#prerequisites}

The examples below evacuate `node-0` (`192.168.10.10`) onto a replacement node `node-3` for instance `mycluster` in namespace `demo` (3 shards, 1 replica per shard, with `node-1` at `192.168.10.11` and `node-2` at `192.168.10.12` remaining in service).

### Capacity and anti-affinity

Confirm `node-3` is `Ready` and has enough free TopoLVM volume-group capacity (reported in bytes; replace `00default` if your StorageClass uses a non-default `topolvm.cybozu.com/device-class`) for the PVCs you plan to move:

```bash
kubectl get nodes -o custom-columns='NODE:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOPOLVM_FREE:.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default'
```

Check `spec.affinityPolicy` on the `Redis` resource and the effective `podAntiAffinity` on a running pod (`spec.affinity` overrides `spec.affinityPolicy` when set directly). Instances created from the web console default to `AntiAffinity`; manifests that omit both fields default to `SoftAntiAffinity`:

```bash
kubectl -n demo get redis mycluster -o jsonpath='{.spec.affinityPolicy}{"\n"}'
kubectl -n demo get pod drc-mycluster-0-0 -o jsonpath='{.spec.affinity.podAntiAffinity}{"\n"}'
```

- `AntiAffinity` enforces hard anti-affinity across the entire instance (at most one `drc-mycluster-*` pod per node), so `node-3` cannot already run any `drc-mycluster-*` pod. Changing `spec.affinityPolicy` triggers a rolling restart across all shards.
- `AntiAffinityInSharding` enforces hard anti-affinity within each shard (`drc-mycluster-<shard>-*`); `node-3` cannot already host a peer pod from the same shard.
- `SoftAntiAffinity` uses `preferredDuringSchedulingIgnoredDuringExecution`, so pods can land on any uncordoned node with storage space. Avoid placing a shard's primary and its only replica on the same node.

### Pod placement and cluster health

Check which pods and PVCs sit on `node-0` and which role each pod currently holds:

```bash
kubectl -n demo get pod -l redis.kun/name=mycluster -o wide
kubectl -n demo get pvc -l redis.kun/name=mycluster \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n demo get redis mycluster \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.ip}{"\t"}{.nodeName}{"\t"}{.slots}{"\n"}{end}'
```

Sample output where `node-0` (`192.168.10.10`) hosts one primary (`drc-mycluster-0-0`) and one replica (`drc-mycluster-2-1`), under `AntiAffinityInSharding` or `SoftAntiAffinity`:

```text
drc-mycluster-0-0   Master   10.244.2.44   192.168.10.10   ["0-5461"]
drc-mycluster-0-1   Slave    10.244.2.53   192.168.10.11
drc-mycluster-1-0   Master   10.244.2.45   192.168.10.11   ["5462-10922"]
drc-mycluster-1-1   Slave    10.244.2.55   192.168.10.12
drc-mycluster-2-0   Master   10.244.2.46   192.168.10.12   ["10923-16383"]
drc-mycluster-2-1   Slave    10.244.2.54   192.168.10.10
```

Verify that all 16,384 hash slots are covered and no node is in `fail` state before changing anything. Each pod runs `redis` and `agent` containers (plus `exporter` when `spec.exporter.enabled` is `true`), so pass `-c redis`. Omit `REDISCLI_AUTH` if the `default` user has no password:

```bash
kubectl -n demo exec drc-mycluster-0-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli --cluster check 127.0.0.1:6379
```

Stop and resolve any open slots or `fail` nodes first if the check does not end with `[OK] All 16384 slots covered.`

If `spec.enableTLS` is `true`, `redis-server` requires mutual TLS on port `6379` (`--port 0 --tls-port 6379`) and deletes its temporary plaintext certificates after startup, while `/tmp/ca.crt`, `/tmp/tls.crt`, and `/tmp/tls.key` hold encrypted copies used by the operator's health checks. Do not overwrite or delete those files; extract plaintext certificates to distinct `/tmp/cli-*` paths inside `sh -c` and remove `/tmp/cli-*` afterwards:

```bash
kubectl -n demo exec drc-mycluster-0-0 -c redis -- sh -c '
  for k in ca.crt tls.crt tls.key; do
    /opt/redis-tools helper get-secret --name "$TLS_SECRET_NAME" --key "$k" > "/tmp/cli-$k"
  done
  REDISCLI_AUTH="<password>" redis-cli --tls \
    --cacert /tmp/cli-ca.crt --cert /tmp/cli-tls.crt --key /tmp/cli-tls.key \
    --cluster check 127.0.0.1:6379
  rm -f /tmp/cli-ca.crt /tmp/cli-tls.crt /tmp/cli-tls.key
'
```

## Procedure

Move pods **one at a time**, starting with replicas and handling primaries after failing them over.

### Step 1 — Migrate the replica pod (`drc-mycluster-2-1`)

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

Wait up to 60 seconds for the scheduler to bind the replacement pod to `node-3`, then uncordon `node-1` and `node-2` right away so other workloads are not blocked while Redis syncs (if the pod stays `Pending`, check `kubectl -n demo describe pod drc-mycluster-2-1` and uncordon `node-1` and `node-2` once resolved). Leave `node-0` cordoned:

```bash
for i in $(seq 1 30); do
  [ "$(kubectl -n demo get pod drc-mycluster-2-1 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] && break
  sleep 2
done
[ "$(kubectl -n demo get pod drc-mycluster-2-1 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] \
  && kubectl uncordon node-1 node-2 \
  || echo "drc-mycluster-2-1 not yet scheduled on node-3; inspect 'describe pod' and uncordon node-1 node-2"
kubectl -n demo get pod drc-mycluster-2-1 -o wide
kubectl -n demo get pvc redis-data-drc-mycluster-2-1
```

Wait for all containers in the pod (`3/3` when `exporter` is enabled, `2/2` otherwise) to report `Ready`, and confirm replication has finished before moving the next pod. On large shards where initial RDB synchronization exceeds 180 seconds, re-run `kubectl wait` until it succeeds:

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

### Step 2 — Fail over the primary pod (`drc-mycluster-0-0`)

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

`CLUSTER FAILOVER` is asynchronous. Wait a few seconds and confirm `drc-mycluster-0-0` has stepped down to `slave` (do not proceed while the first line still reads `master`):

```bash
kubectl -n demo exec drc-mycluster-0-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli ROLE
```

### Step 3 — Migrate the former primary (`drc-mycluster-0-0`)

With `drc-mycluster-0-0` now acting as a replica, move it to `node-3`:

```bash
kubectl cordon node-1 node-2
kubectl -n demo delete pvc redis-data-drc-mycluster-0-0 --wait=false
kubectl -n demo delete pod drc-mycluster-0-0
```

Wait for `drc-mycluster-0-0` to bind to `node-3`, uncordon `node-1` and `node-2` (and `node-0` if it is returning to service rather than being retired), and confirm `drc-mycluster-0-0` finishes syncing from `drc-mycluster-0-1` (re-run `kubectl wait` if a large RDB transfer exceeds 180 seconds):

```bash
for i in $(seq 1 30); do
  [ "$(kubectl -n demo get pod drc-mycluster-0-0 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] && break
  sleep 2
done
[ "$(kubectl -n demo get pod drc-mycluster-0-0 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] \
  && kubectl uncordon node-1 node-2 \
  || echo "drc-mycluster-0-0 not yet scheduled on node-3; inspect 'describe pod' and uncordon node-1 node-2"
kubectl -n demo wait pod/drc-mycluster-0-0 --for=condition=Ready --timeout=180s
kubectl -n demo exec drc-mycluster-0-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
  grep -E '^(role|master_host|master_link_status|master_sync_in_progress):'
```

Confirm `role:slave`, `master_link_status:up`, and `master_sync_in_progress:0`.

### Step 4 — Verify the cluster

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

- **Recreated pod stays `Pending`**: Check `kubectl -n demo describe pod <pod>`. Either `node-3` lacks TopoLVM space in the StorageClass's device class, a hard anti-affinity rule (`AntiAffinityInSharding`, `AntiAffinity`, or custom `spec.affinity`) blocks co-location with a pod already on `node-3`, or all eligible nodes are still cordoned. Remember to uncordon `node-1` and `node-2` if you abort the move.
- **Full resync drops repeatedly on large shards**: Heavy writes during initial RDB transfer can overflow the primary's `client-output-buffer-limit` for replicas. See [Resolve Master-Replica Sync Failure](./How_to_Resolve_Master_Replica_Sync_Failure.md).
- **Orphaned `fail` entry in `CLUSTER NODES`**: `redis-operator` preserves a deterministic Redis node ID per `<namespace>/<podName>` across PVC deletion. On CNIs that assign a new pod IP on recreation (such as Calico), check `CLUSTER MYID` on every running pod before running `CLUSTER FORGET`, even when the `fail` entry lists an old IP that no current pod owns: a transient `fail` entry carrying a live pod's node ID heals automatically (via startup peer-address rewrite in `redis-operator` 5.1+ or cluster gossip in earlier releases) and must **not** be forgotten. Only follow [Cleanup Invalid Redis Cluster Nodes](./How_to_Cleanup_Invalid_Cluster_Nodes.md) when the `fail` node ID does not match `CLUSTER MYID` on any live pod.

## Limitations and Notes {#limitations-and-notes}

- **What was tested**: Exercised end-to-end on ACP `4.5.0` with TopoLVM (`topolvm-operator` `v4.5.13`) and Alauda Data Services Cache E1 (`redis-operator` `v5.2.0-beta` pre-release build with Redis `7.2.17`, cross-checked against GA `v5.1.1`; 3 shards with 1 replica per shard, password authentication, IPv4 Kube-OVN without TLS), covering replica migration, `CLUSTER FAILOVER`, former-primary migration, and key verification across all 16,384 slots. TLS-enabled and pod-IP-change paths were verified against the operator implementation rather than live execution.
