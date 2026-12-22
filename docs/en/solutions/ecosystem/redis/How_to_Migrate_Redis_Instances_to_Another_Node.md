---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - 4.x
---

# How to Migrate Redis Instances to Another Node

:::info Applicable Versions
Alauda Data Services Cache E1 4.x and 5.x (formerly Alauda Cache Service for Redis OSS / Alauda Cache Service E1) on ACP 4.x, covering both Cluster (`spec.arch: cluster`) and Sentinel (`spec.arch: sentinel`) instances backed by dynamically provisioned node-local storage such as TopoLVM.
:::

## Background {#background}

A TopoLVM volume stays on the worker node that provisioned it. When that node needs to be drained or decommissioned, evicting a Redis pod does not move its storage: the recreated pod still references its existing PersistentVolumeClaim (PVC), so it either schedules back onto the original node or remains `Pending` once that node is cordoned.

How pods and volumes are organized depends on the instance architecture:

- **Cluster mode (`spec.arch: cluster`)**: deploys one `StatefulSet` per shard (`drc-<instance>-<shard>`). Each pod runs `redis` and `agent` containers (plus `exporter` when `spec.exporter.enabled` is `true`) and owns a `redis-data-drc-<instance>-<shard>-<ordinal>` PVC.
- **Sentinel mode (`spec.arch: sentinel`)**: deploys two `StatefulSet`s:
  - `rfr-<instance>`: Redis data pods (`redis` container, plus `redis-exporter` when `spec.exporter.enabled` is `true`), each backed by a `redis-data-rfr-<instance>-<ordinal>` PVC.
  - `rfs-<instance>`: Sentinel pods (`sentinel` and `agent` containers), which carry no PVCs.

To move a data pod onto another node, delete its PVC together with the pod while scheduling is restricted to the target node. Its `StatefulSet` creates a fresh PVC on the target node, and `redis-operator` rejoins the empty pod as a replica so it resynchronizes from the current primary. Stateless Sentinel pods have no PVCs and reschedule directly when deleted.

:::danger Never wipe an active primary or bypass Sentinel
Deleting a data pod's PVC destroys its local dataset. Every Cluster shard or Sentinel instance you migrate must have at least one synced replica, and you must fail any primary over to a replica **before** deleting its PVC. Do not run this procedure on a zero-replica Cluster (`spec.replicas.cluster.slave: 0`) or a single-node Sentinel instance (`spec.replicas.sentinel.slave: 0`). In Sentinel mode, always trigger switchover through Sentinel (`SENTINEL FAILOVER mymaster`), **not** by running `SLAVEOF NO ONE` or `REPLICAOF NO ONE` on a replica; bypassing Sentinel leaves Sentinel unaware of the promotion, causing it to demote the node back or split writes.
:::

## Prerequisites {#prerequisites}

The examples below evacuate `node-0` (`192.168.10.10`) onto a replacement node `node-3` in namespace `demo`, while `node-1` (`192.168.10.11`) and `node-2` (`192.168.10.12`) remain in service.

### Target node capacity {#check-capacity}

Confirm `node-3` is `Ready` and has enough free TopoLVM volume-group capacity (reported in bytes; replace `00default` if your StorageClass uses a non-default `topolvm.cybozu.com/device-class`) for the data PVCs being moved:

```bash
kubectl get nodes -o custom-columns='NODE:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOPOLVM_FREE:.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default'
```

### Pod anti-affinity {#check-anti-affinity}

Check the active anti-affinity rules before cordoning nodes so the recreated pod does not get stuck `Pending` on `node-3`:

- **Cluster mode**: `redis-operator` uses `spec.affinityPolicy` unless overridden by `spec.affinity`. Instances created from the web console default to `AntiAffinity`; manifests omitting both fields default to `SoftAntiAffinity`. Inspect both the CR field and a running pod:

  ```bash
  kubectl -n demo get redis mycluster -o jsonpath='{.spec.affinityPolicy}{"\n"}'
  kubectl -n demo get pod drc-mycluster-0-0 -o jsonpath='{.spec.affinity.podAntiAffinity}{"\n"}'
  ```

  - `AntiAffinity` enforces hard anti-affinity across the entire instance (at most one `drc-mycluster-*` pod per node), so `node-3` cannot already run any `drc-mycluster-*` pod. Changing `spec.affinityPolicy` triggers a rolling restart across all shards.
  - `AntiAffinityInSharding` enforces hard anti-affinity within each shard (`drc-mycluster-<shard>-*`); `node-3` cannot already host a peer pod from the same shard.
  - `SoftAntiAffinity` uses `preferredDuringSchedulingIgnoredDuringExecution`, allowing pods onto any uncordoned node with storage space. Avoid placing a shard's primary and its only replica on the same node.

- **Sentinel mode**: `redis-operator` ignores `spec.affinityPolicy` and applies `spec.affinity` to data pods (`rfr-*`) and `spec.sentinel.affinity` to Sentinel pods (`rfs-*`). Instances created from the web console default both to hard `podAntiAffinity` (`requiredDuringSchedulingIgnoredDuringExecution` on `kubernetes.io/hostname`), so inspect the pods directly:

  ```bash
  kubectl -n demo get pod rfr-mysentinel-0 -o jsonpath='{.spec.affinity.podAntiAffinity}{"\n"}'
  kubectl -n demo get pod rfs-mysentinel-0 -o jsonpath='{.spec.affinity.podAntiAffinity}{"\n"}'
  ```

  When `requiredDuringSchedulingIgnoredDuringExecution` is present, `node-3` cannot already run another `rfr-mysentinel-*` pod (or another `rfs-mysentinel-*` pod when moving a Sentinel).

### Running `redis-cli` when TLS is enabled {#tls-redis-cli}

If `spec.enableTLS` is `true`, both Redis (`6379`) and Sentinel (`26379`) disable plaintext ports and require mutual TLS. After startup, plaintext certificates are removed while `/tmp/{ca,tls}.*` (data pods) and `/data/{ca,tls}.*` (Sentinel pods, whose root filesystem is read-only with no `/tmp` mount) retain encrypted copies used by health checks.

Do not overwrite or delete those existing files. When running any `redis-cli` command below on a TLS-enabled instance, extract temporary plaintext certificates to distinct `cli-*` paths inside `sh -c` (`/tmp/cli-*` on `drc-*` or `rfr-*` data pods; `/data/cli-*` on `rfs-*` Sentinel pods) and remove `cli-*` afterwards:

```bash
# Data pod example (Cluster drc-* or Sentinel rfr-*, port 6379)
kubectl -n demo exec <data-pod> -c redis -- sh -c '
  for k in ca.crt tls.crt tls.key; do
    /opt/redis-tools helper get-secret --name "$TLS_SECRET_NAME" --key "$k" > "/tmp/cli-$k"
  done
  REDISCLI_AUTH="<password>" redis-cli --tls \
    --cacert /tmp/cli-ca.crt --cert /tmp/cli-tls.crt --key /tmp/cli-tls.key \
    ROLE
  rm -f /tmp/cli-ca.crt /tmp/cli-tls.crt /tmp/cli-tls.key
'

# Sentinel pod example (rfs-*, port 26379)
kubectl -n demo exec <sentinel-pod> -c sentinel -- sh -c '
  for k in ca.crt tls.crt tls.key; do
    /opt/redis-tools helper get-secret --name "$TLS_SECRET_NAME" --key "$k" > "/data/cli-$k"
  done
  REDISCLI_AUTH="<sentinel-password>" redis-cli -p 26379 --tls \
    --cacert /data/cli-ca.crt --cert /data/cli-tls.crt --key /data/cli-tls.key \
    INFO sentinel
  rm -f /data/cli-ca.crt /data/cli-tls.crt /data/cli-tls.key
'
```

Follow the section matching your instance architecture:

- [Migrate a Redis Cluster Instance](#migrate-cluster) (`spec.arch: cluster`)
- [Migrate a Redis Sentinel Instance](#migrate-sentinel) (`spec.arch: sentinel`)

## Migrate a Redis Cluster Instance {#migrate-cluster}

This walkthrough evacuates `node-0` onto `node-3` for Cluster instance `mycluster` (3 shards, 1 replica per shard). Move pods **one at a time**, migrating replicas first and primaries only after failing them over.

### Step 1 — Inspect placement and cluster health {#cluster-step-1}

Check which pods and PVCs sit on `node-0` and which role each pod currently holds:

```bash
kubectl -n demo get pod -l redis.kun/name=mycluster -o wide
kubectl -n demo get pvc -l redis.kun/name=mycluster \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n demo get redis mycluster \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.ip}{"\t"}{.nodeName}{"\t"}{.slots}{"\n"}{end}'
```

Sample output where `node-0` (`192.168.10.10`) hosts primary `drc-mycluster-0-0` and replica `drc-mycluster-2-1`, under `AntiAffinityInSharding` or `SoftAntiAffinity`:

```text
drc-mycluster-0-0   Master   10.244.2.44   192.168.10.10   ["0-5461"]
drc-mycluster-0-1   Slave    10.244.2.53   192.168.10.11
drc-mycluster-1-0   Master   10.244.2.45   192.168.10.11   ["5462-10922"]
drc-mycluster-1-1   Slave    10.244.2.55   192.168.10.12
drc-mycluster-2-0   Master   10.244.2.46   192.168.10.12   ["10923-16383"]
drc-mycluster-2-1   Slave    10.244.2.54   192.168.10.10
```

Verify that all 16,384 hash slots are covered and no node is in `fail` state (omit `REDISCLI_AUTH` if the `default` user has no password):

```bash
kubectl -n demo exec drc-mycluster-0-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli --cluster check 127.0.0.1:6379
```

Stop and resolve any open slots or `fail` nodes first if the output does not end with `[OK] All 16384 slots covered.`

### Step 2 — Migrate the replica pod (`drc-mycluster-2-1`) {#cluster-step-2}

Confirm the pod on `node-0` is a replica (`slave` on the first line):

```bash
kubectl -n demo exec drc-mycluster-2-1 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli ROLE
```

Cordon the source node and the other worker nodes so `node-3` is the only schedulable node with TopoLVM storage (cordon control-plane nodes too if they are schedulable), then delete the PVC and pod together (`--wait=false` avoids blocking on `kubernetes.io/pvc-protection` before the pod exits):

```bash
kubectl cordon node-0 node-1 node-2
kubectl -n demo delete pvc redis-data-drc-mycluster-2-1 --wait=false
kubectl -n demo delete pod drc-mycluster-2-1
```

Wait up to 60 seconds for the scheduler to bind `drc-mycluster-2-1` to `node-3`, then uncordon `node-1` and `node-2` right away while keeping `node-0` cordoned (if the pod stays `Pending`, check `kubectl -n demo describe pod drc-mycluster-2-1` and uncordon `node-1` and `node-2` once resolved):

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

Wait for all containers (`3/3` when `exporter` is enabled, `2/2` otherwise) to report `Ready` and confirm replication has finished before moving the next pod. If initial RDB sync on a large shard exceeds 180 seconds, re-run `kubectl wait` until it succeeds:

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

### Step 3 — Fail over and migrate the primary pod (`drc-mycluster-0-0`) {#cluster-step-3}

Verify that shard 0's peer replica `drc-mycluster-0-1` is connected and caught up (`role:slave`, `master_link_status:up`, `master_sync_in_progress:0`), then run `CLUSTER FAILOVER` **inside the peer replica** (`drc-mycluster-0-1`):

```bash
kubectl -n demo exec drc-mycluster-0-1 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
  grep -E '^(role|master_link_status|master_sync_in_progress):'
kubectl -n demo exec drc-mycluster-0-1 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli CLUSTER FAILOVER
```

`CLUSTER FAILOVER` is asynchronous. Wait a few seconds and confirm `drc-mycluster-0-0` has stepped down to `slave` (do not proceed while it still reports `master`):

```bash
kubectl -n demo exec drc-mycluster-0-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli ROLE
```

Move `drc-mycluster-0-0` to `node-3`, uncordon `node-1` and `node-2` (and `node-0` if it is returning to service rather than being retired), and confirm `drc-mycluster-0-0` finishes syncing from `drc-mycluster-0-1` (re-run `kubectl wait` if RDB sync exceeds 180 seconds):

```bash
kubectl cordon node-1 node-2
kubectl -n demo delete pvc redis-data-drc-mycluster-0-0 --wait=false
kubectl -n demo delete pod drc-mycluster-0-0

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

### Step 4 — Verify the Cluster instance {#cluster-step-4}

Confirm the `Redis` CR is `Ready`, no pods or PVCs remain on `node-0`, and all 16,384 slots and replicas agree:

```bash
kubectl -n demo get redis mycluster
kubectl -n demo get pod -l redis.kun/name=mycluster -o wide
kubectl -n demo get pvc -l redis.kun/name=mycluster \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n demo exec drc-mycluster-0-1 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli --cluster check 127.0.0.1:6379
```

## Migrate a Redis Sentinel Instance {#migrate-sentinel}

This walkthrough evacuates `node-0` onto `node-3` for Sentinel instance `mysentinel` (1 primary + 2 replicas, 3 Sentinels). Move only the pods sitting on `node-0`, **one pod at a time**.

### Step 1 — Inspect roles, placement, and Sentinel quorum {#sentinel-step-1}

List all pods, PVCs, and current replication roles:

```bash
kubectl -n demo get pod -l middleware.instance/name=mysentinel -o wide
kubectl -n demo get pvc -l middleware.instance/name=mysentinel \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n demo get redis mysentinel \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.ip}{"\t"}{.nodeName}{"\n"}{end}'
```

Sample output where `node-0` (`192.168.10.10`) hosts data pod `rfr-mysentinel-0` (currently `Master`) and `kubectl get pod -o wide` shows Sentinel pod `rfs-mysentinel-2` also running on `node-0`:

```text
rfr-mysentinel-0   Master   10.244.2.153   192.168.10.10
rfr-mysentinel-1   Slave    10.244.2.157   192.168.10.12
rfr-mysentinel-2   Slave    10.244.2.158   192.168.10.11
```

Confirm Sentinel sees `status=ok`, `slaves=2`, and `sentinels=3`. The web console configures a Sentinel password (`spec.sentinel.passwordSecret`, separate from the data-node password; see [How to Set a Password on Redis Sentinel Nodes](./How_to_Set_Sentinel_Node_Password.md)) by default; omit `REDISCLI_AUTH` only if `spec.sentinel.passwordSecret` is unset:

```bash
kubectl -n demo exec rfs-mysentinel-0 -c sentinel -- \
  env REDISCLI_AUTH='<sentinel-password>' redis-cli -p 26379 INFO sentinel
```

### Step 2 — Fail over the primary (if `node-0` hosts the current `master`) {#sentinel-step-2}

Check the live role of the data pod on `node-0` (omit `REDISCLI_AUTH` if no data-node password is set):

```bash
kubectl -n demo exec rfr-mysentinel-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli ROLE
```

If the first line already reads `slave`, skip directly to [Step 3](#sentinel-step-3).

If it reads `master`, fail it over through Sentinel before deleting its PVC.

:::warning Manual failover has an unacknowledged-write loss window
`SENTINEL FAILOVER` promotes a replica without freezing writes on the old primary. Connected clients can keep writing to the old primary for roughly 10 seconds until Sentinel's next `INFO` poll reconfigures it as a replica, and **any writes accepted by the old primary during that window are discarded** when it resynchronizes from the new primary. Stop write traffic in client applications before running `SENTINEL FAILOVER` if losing recent writes is not acceptable (do **not** run `CLIENT PAUSE WRITE` on the primary, as command pausing blocks Sentinel from demoting the old primary until the pause expires).
:::

Trigger the switchover from a Sentinel pod that is not on `node-0`:

```bash
kubectl -n demo exec rfs-mysentinel-0 -c sentinel -- \
  env REDISCLI_AUTH='<sentinel-password>' redis-cli -p 26379 SENTINEL FAILOVER mymaster
```

Wait about 10–15 seconds, then confirm `rfr-mysentinel-0` has stepped down to `slave` and Sentinel reports the new primary's IP:

```bash
kubectl -n demo exec rfr-mysentinel-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli ROLE
kubectl -n demo exec rfs-mysentinel-0 -c sentinel -- \
  env REDISCLI_AUTH='<sentinel-password>' redis-cli -p 26379 SENTINEL GET-MASTER-ADDR-BY-NAME mymaster
```

Do not proceed until `rfr-mysentinel-0` reports `slave`.

### Step 3 — Migrate the data pod off `node-0` {#sentinel-step-3}

With the data pod on `node-0` (`rfr-mysentinel-0`) confirmed to be a `slave`, cordon the source node and the other worker nodes so only `node-3` can accept the recreated pod and volume (cordon control-plane nodes too if they are schedulable), then delete its PVC and pod:

```bash
kubectl cordon node-0 node-1 node-2
kubectl -n demo delete pvc redis-data-rfr-mysentinel-0 --wait=false
kubectl -n demo delete pod rfr-mysentinel-0
```

Wait up to 60 seconds for the scheduler to bind `rfr-mysentinel-0` to `node-3`, then uncordon `node-1` and `node-2` while leaving `node-0` cordoned (if the pod stays `Pending`, check `kubectl -n demo describe pod rfr-mysentinel-0` and uncordon `node-1` and `node-2` once resolved):

```bash
for i in $(seq 1 30); do
  [ "$(kubectl -n demo get pod rfr-mysentinel-0 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] && break
  sleep 2
done
[ "$(kubectl -n demo get pod rfr-mysentinel-0 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] \
  && kubectl uncordon node-1 node-2 \
  || echo "rfr-mysentinel-0 not yet scheduled on node-3; inspect 'describe pod' and uncordon node-1 node-2"
kubectl -n demo get pod rfr-mysentinel-0 -o wide
kubectl -n demo get pvc redis-data-rfr-mysentinel-0
```

Wait for `rfr-mysentinel-0` to become `Ready` (`2/2` when `redis-exporter` is enabled, `1/1` otherwise) and confirm full synchronization has completed (re-run `kubectl wait` if initial RDB transfer on a large dataset exceeds 180 seconds):

```bash
kubectl -n demo wait pod/rfr-mysentinel-0 --for=condition=Ready --timeout=180s
kubectl -n demo exec rfr-mysentinel-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
  grep -E '^(role|master_host|master_link_status|master_sync_in_progress):'
```

Confirm `role:slave`, `master_link_status:up`, and `master_sync_in_progress:0` before moving the Sentinel pod.

### Step 4 — Migrate the Sentinel pod off `node-0` (`rfs-mysentinel-2`) {#sentinel-step-4}

Sentinel pods have no PVCs. With `node-0` still cordoned, cordon `node-1` and `node-2` so `rfs-mysentinel-2` lands on `node-3` (under hard anti-affinity, `node-1` and `node-2` already host `rfs-mysentinel-0` and `rfs-mysentinel-1`), delete the pod, wait up to 60 seconds for it to bind to `node-3`, and uncordon `node-1` and `node-2`:

```bash
kubectl cordon node-1 node-2
kubectl -n demo delete pod rfs-mysentinel-2
for i in $(seq 1 30); do
  [ "$(kubectl -n demo get pod rfs-mysentinel-2 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] && break
  sleep 2
done
[ "$(kubectl -n demo get pod rfs-mysentinel-2 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] \
  && kubectl uncordon node-1 node-2 \
  || echo "rfs-mysentinel-2 not yet scheduled on node-3; inspect 'describe pod' and uncordon node-1 node-2"
kubectl -n demo wait pod/rfs-mysentinel-2 --for=condition=Ready --timeout=120s
```

If `node-0` is returning to service rather than being retired, uncordon `node-0` now as well.

### Step 5 — Verify the Sentinel instance {#sentinel-step-5}

Confirm `Redis`, `RedisFailover`, and `RedisSentinel` all report `Ready`, no pods or PVCs remain on `node-0`, and Sentinel reports `status=ok,address=...,slaves=2,sentinels=3`:

```bash
kubectl -n demo get redis,redisfailover,redissentinel mysentinel
kubectl -n demo get pod -l middleware.instance/name=mysentinel -o wide
kubectl -n demo get pvc -l middleware.instance/name=mysentinel \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'

kubectl -n demo exec rfs-mysentinel-0 -c sentinel -- \
  env REDISCLI_AUTH='<sentinel-password>' redis-cli -p 26379 INFO sentinel
```

When writes are idle and keys are not actively expiring, `DBSIZE` matches across all three data pods (under active traffic or TTL expiry, compare `master_repl_offset` and `slave_repl_offset` in `INFO replication` instead):

```bash
for pod in rfr-mysentinel-0 rfr-mysentinel-1 rfr-mysentinel-2; do
  kubectl -n demo exec "$pod" -c redis -- \
    env REDISCLI_AUTH='<password>' redis-cli DBSIZE
done
```

## Troubleshooting {#troubleshooting}

- **Recreated pod stays `Pending`**: Inspect `kubectl -n demo describe pod <pod>` for TopoLVM volume-group exhaustion on `node-3`, hard anti-affinity conflicts with an existing pod of the same instance on `node-3` (`spec.affinityPolicy` / `spec.affinity` in Cluster mode; `spec.affinity` / `spec.sentinel.affinity` in Sentinel mode), or leftover cordons. Remember to uncordon `node-1` and `node-2` if you abort the migration.
- **Full resync drops or loops on large datasets**: Heavy concurrent writes during initial RDB transfer can overflow `client-output-buffer-limit` on the primary. See [Resolve Master-Replica Sync Failure](./How_to_Resolve_Master_Replica_Sync_Failure.md).
- **Cluster mode: Orphaned `fail` entry in `CLUSTER NODES`**: `redis-operator` preserves a deterministic Redis node ID per `<namespace>/<podName>` across PVC deletion. On CNIs that assign a new pod IP on recreation (such as Calico), check `CLUSTER MYID` on every running pod before running `CLUSTER FORGET`, even when the `fail` entry lists an old IP that no current pod owns: a transient `fail` entry carrying a live pod's node ID heals automatically (via startup peer-address rewrite in `redis-operator` 5.1+ or cluster gossip in earlier releases) and must **not** be forgotten. Only follow [Cleanup Invalid Redis Cluster Nodes](./How_to_Cleanup_Invalid_Cluster_Nodes.md) when the `fail` node ID does not match `CLUSTER MYID` on any live pod.
- **Sentinel mode: `SENTINEL FAILOVER` returns `NOGOODSLAVE` or `INPROG`**: `INPROG` means a failover is already underway; wait for it to finish and check `INFO sentinel`. `NOGOODSLAVE` means no replica is online and eligible for promotion (for example, `master_link_status` is down or `replica-priority` is `0`); check `INFO replication` on each replica before retrying.
- **Sentinel mode: `INFO sentinel` reports an extra replica (`slaves=3`) after a pod IP change**: On CNIs that assign a new pod IP on recreation (such as Calico), Sentinel can retain the old replica address in `s_down` state because automatic operator reset ignores `s_down`-only entries. Once all live replicas have finished syncing (`master_sync_in_progress:0`), run `SENTINEL RESET mymaster` on each Sentinel pod so Sentinel rediscovers only the active replicas.

## Limitations and Notes {#limitations-and-notes}

- **What was tested**: Both Cluster mode (3 shards with 1 replica per shard) and Sentinel mode (1 primary + 2 replicas, 3 Sentinels) were exercised end-to-end on ACP `4.5.0` with TopoLVM (`topolvm-operator` `v4.5.13`) and Alauda Data Services Cache E1 (`redis-operator` `v5.2.0-beta` pre-release build with Redis `7.2.17`, cross-checked against GA `v5.1.1`; password authentication, IPv4 Kube-OVN without TLS), covering replica migration, `CLUSTER FAILOVER` / `SENTINEL FAILOVER`, former-primary migration, stateless Sentinel migration, and key verification. TLS-enabled startup behavior, pod-IP-change handling, and Sentinel failover write-loss mechanics were verified against the operator implementation.
