---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - 4.x
id: KB261200033
---

# How to Migrate Redis Instances to Another Node

:::info Applicable Versions
Alauda Data Services Cache E1 4.x and 5.x on ACP 4.x, for Cluster (`spec.arch: cluster`) and Sentinel (`spec.arch: sentinel`) instances using dynamically provisioned node-local storage (TopoLVM).
:::

## Issue {#background}

Node-local TopoLVM PVCs (`redis-data-drc-<instance>-<shard>-<ordinal>` in Cluster mode; `redis-data-rfr-<instance>-<ordinal>` in Sentinel mode) stay bound to the worker node that provisioned them. Draining or cordoning that node leaves evicted data pods `Pending`.

To relocate an instance off `node-0` onto `node-3`, switch primary leadership off `node-0` first, then delete each replica's PVC and pod one at a time while scheduling is restricted to `node-3` so `redis-operator` provisions a new volume and resynchronizes data. Sentinel pods (`rfs-<instance>`) have no PVCs and reschedule directly when deleted.

:::danger Data safety rules
Every migrated Cluster shard or Sentinel instance must have at least one synced replica (`slave >= 1`). Confirm every data pod on `node-0` reports `Slave` in `Redis.status.clusterNodes` before deleting its PVC, and never run `SLAVEOF NO ONE` or `REPLICAOF NO ONE` on a replica.
:::

## Prerequisites {#prerequisites}

Examples below evacuate `node-0` (`192.168.10.10`) onto `node-3` in namespace `demo`, with `node-1` (`192.168.10.11`) and `node-2` (`192.168.10.12`) staying in service.

1. **Check free TopoLVM capacity on `node-3`** (in bytes; replace `00default` if your StorageClass uses another `device-class`):

   ```bash
   kubectl get nodes -o custom-columns='NODE:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOPOLVM_FREE:.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default'
   ```

2. **Check `Redis` bundle version and scheduling constraints**:

   ```bash
   kubectl -n demo get redis <instance> \
     -o jsonpath='crVersion={.status.upgradeStatus.crVersion} affinityPolicy={.spec.affinityPolicy} nodeSelector={.spec.nodeSelector} tolerations={.spec.tolerations}{"\n"}'
   kubectl -n demo get pod <any-instance-pod> -o jsonpath='{.spec.affinity.podAntiAffinity}{"\n"}'
   ```

   - If `nodeSelector` or `tolerations` are set, widen them via **Web Console > Actions > Update Scheduling Configuration** (or on the `Redis` CR) to include `node-3` while keeping `node-0` matched until migration finishes.
   - If `requiredDuringSchedulingIgnoredDuringExecution` is present (console default `AntiAffinity` in Cluster mode; default `spec.affinity` / `spec.sentinel.affinity` in Sentinel mode), `node-3` cannot already host another pod of the same instance/component (`AntiAffinityInSharding` only blocks pods from the same shard).

3. **TLS wrapper for supplementary `redis-cli` commands (`spec.enableTLS: true` only)**:

   Operator checks and `preStop` handovers handle credentials and mTLS automatically. When running `redis-cli` manually on a TLS instance, write temporary certs to `cli-*` paths (never touch existing `/tmp/{ca,tls}.*` or `/data/{ca,tls}.*` files used by probes; Sentinel pods have a read-only rootfs and only `/data` is writable):

   ```bash
   # Data pod (port 6379; use /data/cli-* and -p 26379 -c sentinel on rfs-* pods)
   kubectl -n demo exec <data-pod> -c redis -- sh -c '
     for k in ca.crt tls.crt tls.key; do
       /opt/redis-tools helper get-secret --name "$TLS_SECRET_NAME" --key "$k" > "/tmp/cli-$k"
     done
     REDISCLI_AUTH="<password>" redis-cli --tls \
       --cacert /tmp/cli-ca.crt --cert /tmp/cli-tls.crt --key /tmp/cli-tls.key INFO replication
     rm -f /tmp/cli-ca.crt /tmp/cli-tls.crt /tmp/cli-tls.key
   '
   ```

Jump to your architecture: [Cluster Mode](#migrate-cluster) | [Sentinel Mode](#migrate-sentinel)

## Migrate a Redis Cluster Instance {#migrate-cluster}

### Step 1 — Check CR status and pod placement {#cluster-step-1}

```bash
kubectl -n demo get redis mycluster
kubectl -n demo get distributedrediscluster mycluster \
  -o custom-columns='NAME:.metadata.name,SHARDS:.status.numberOfMaster,REPLICAS:.spec.clusterReplicas,SERVICE:.status.clusterStatus,STATUS:.status.status,REASON:.status.reason'
kubectl -n demo get redis mycluster \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.id}{"\t"}{.ip}{"\t"}{.nodeName}{"\t"}{.slots}{"\n"}{end}'
kubectl -n demo get pvc -l redis.kun/name=mycluster \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

Require `SERVICE=InService`, `STATUS=Healthy`, and `REPLICAS >= 1` before proceeding. Suppose `node-0` (`192.168.10.10`) hosts primary `drc-mycluster-0-0` (peer replica `drc-mycluster-0-1`) and replica `drc-mycluster-2-1`.

### Step 2 — Switch primary leadership off `node-0` {#cluster-step-2}

Skip to [Step 3](#cluster-step-3) if `node-0` only hosts `Slave` pods.

:::warning Bundle versions earlier than 5.1.1
On `crVersion < 5.1.1`, `preStop` sends `CLUSTER FAILOVER FORCE` and can drop recent writes; use **Option B** instead of deleting the primary pod.
:::

- **Option A (`crVersion >= 5.1.1`, `node-0` still uncordoned)** — delete only the primary pod (keep its PVC) so `preStop` performs a coordinated failover and restarts it on `node-0` as `Slave`:

  ```bash
  kubectl -n demo delete pod drc-mycluster-0-0
  until kubectl -n demo get pod drc-mycluster-0-0 >/dev/null 2>&1; do sleep 2; done
  kubectl -n demo wait pod/drc-mycluster-0-0 --for=condition=Ready --timeout=180s
  ```

- **Option B (`crVersion < 5.1.1`, or `node-0` already cordoned)** — trigger coordinated failover from peer replica `drc-mycluster-0-1` (use the [TLS wrapper](#prerequisites) if TLS is enabled):

  ```bash
  kubectl -n demo exec drc-mycluster-0-1 -c redis -- \
    env REDISCLI_AUTH='<password>' redis-cli CLUSTER FAILOVER
  ```

Confirm `drc-mycluster-0-0` now reports `Slave` in `Redis.status.clusterNodes` (do not continue while any pod on `node-0` is `Master`):

```bash
kubectl -n demo get redis mycluster \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.nodeName}{"\t"}{.slots}{"\n"}{end}'
```

### Step 3 — Move replica pods off `node-0` one at a time {#cluster-step-3}

1. Cordon non-target nodes (include control-plane nodes if schedulable) and delete `drc-mycluster-2-1`'s PVC and pod:

   ```bash
   kubectl cordon node-0 node-1 node-2
   kubectl -n demo delete pvc redis-data-drc-mycluster-2-1 --wait=false
   kubectl -n demo delete pod drc-mycluster-2-1
   ```

2. Once scheduled onto `node-3`, uncordon `node-1` and `node-2` immediately (keeping `node-0` cordoned):

   ```bash
   for i in $(seq 1 30); do
     [ "$(kubectl -n demo get pod drc-mycluster-2-1 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] && break
     sleep 2
   done
   [ "$(kubectl -n demo get pod drc-mycluster-2-1 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] \
     && kubectl uncordon node-1 node-2 \
     || echo "Still Pending; check 'kubectl -n demo describe pod drc-mycluster-2-1' and uncordon node-1 node-2"
   ```

3. Wait for pod readiness, `Redis` `Ready` status (re-run `kubectl wait` if large RDB load exceeds 180s), and replication sync:

   ```bash
   kubectl -n demo wait pod/drc-mycluster-2-1 --for=condition=Ready --timeout=180s
   until [ "$(kubectl -n demo get redis mycluster -o jsonpath='{.status.phase}')" = "Ready" ]; do sleep 5; done
   kubectl -n demo exec drc-mycluster-2-1 -c redis -- \
     env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
     grep -E '^(role|master_link_status|master_sync_in_progress):'
   ```

   Require `role:slave`, `master_link_status:up`, and `master_sync_in_progress:0`.

4. Re-check `Redis.status.clusterNodes` to confirm `drc-mycluster-0-0` is still `Slave`, then run sub-steps 1–3 for `drc-mycluster-0-0` (uncordoning `node-0` at the end only if `node-0` is returning to service).

### Step 4 — Verify {#cluster-step-4}

```bash
kubectl -n demo get redis,distributedrediscluster mycluster
kubectl -n demo get redis mycluster \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.nodeName}{"\t"}{.slots}{"\n"}{end}'
kubectl -n demo get pvc -l redis.kun/name=mycluster \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'

# Optional protocol check
kubectl -n demo exec drc-mycluster-0-1 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli --cluster check 127.0.0.1:6379
```

## Migrate a Redis Sentinel Instance {#migrate-sentinel}

### Step 1 — Check CR status and pod placement {#sentinel-step-1}

```bash
kubectl -n demo get redis,redisfailover,redissentinel mysentinel
kubectl -n demo get redisfailover mysentinel \
  -o jsonpath='phase={.status.phase} ready={.status.instance.redis.ready}/{.status.instance.redis.size} master={.status.master.address} ({.status.master.status}){"\n"}'
kubectl -n demo get pod -l middleware.instance/name=mysentinel -L redis.middleware.alauda.io/role -o wide
kubectl -n demo get pvc -l middleware.instance/name=mysentinel \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

Require `phase=Ready` and `master=... (ok)`. Suppose `node-0` hosts `rfr-mysentinel-0` (`ROLE=master`) and `rfs-mysentinel-2`.

### Step 2 — Switch primary leadership off `node-0` {#sentinel-step-2}

Skip to [Step 3](#sentinel-step-3) if the data pod on `node-0` already shows `ROLE=slave`.

:::warning Write-loss window on older bundles or manual failover
Bundle `crVersion >= 5.1.1` on Redis `6.2+` automatically freezes writes during `preStop` handover. On `crVersion < 5.1.1`, Redis `6.0`, or manual `SENTINEL FAILOVER`, stop application writes beforehand (~10s old-primary write loss window; never run `CLIENT PAUSE WRITE` manually, as it blocks Sentinel demotion).
:::

- **When `node-0` is uncordoned** — delete only `rfr-mysentinel-0` (keep its PVC; `preStop` takes ~65s to promote a replica and restart `rfr-mysentinel-0` as `slave`):

  ```bash
  kubectl -n demo delete pod rfr-mysentinel-0
  until kubectl -n demo get pod rfr-mysentinel-0 >/dev/null 2>&1; do sleep 2; done
  kubectl -n demo wait pod/rfr-mysentinel-0 --for=condition=Ready --timeout=180s
  ```

- **Fallback if `node-0` is already cordoned or `rfr-mysentinel-0` remains `master`** (omit `REDISCLI_AUTH` only if `spec.sentinel.passwordSecret` is unset):

  ```bash
  kubectl -n demo exec rfs-mysentinel-0 -c sentinel -- \
    env REDISCLI_AUTH='<sentinel-password>' redis-cli -p 26379 SENTINEL FAILOVER mymaster
  ```

Confirm `rfr-mysentinel-0` shows `ROLE=slave` and `RedisFailover.status.master` points to the new primary before proceeding:

```bash
kubectl -n demo get redisfailover mysentinel -o jsonpath='master={.status.master.address} ({.status.master.status}){"\n"}'
kubectl -n demo get pod rfr-mysentinel-0 -L redis.middleware.alauda.io/role
```

### Step 3 — Move the replica data pod (`rfr-mysentinel-0`) {#sentinel-step-3}

```bash
kubectl cordon node-0 node-1 node-2
kubectl -n demo delete pvc redis-data-rfr-mysentinel-0 --wait=false
kubectl -n demo delete pod rfr-mysentinel-0

for i in $(seq 1 30); do
  [ "$(kubectl -n demo get pod rfr-mysentinel-0 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] && break
  sleep 2
done
[ "$(kubectl -n demo get pod rfr-mysentinel-0 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] \
  && kubectl uncordon node-1 node-2 \
  || echo "Still Pending; check 'kubectl -n demo describe pod rfr-mysentinel-0' and uncordon node-1 node-2"

kubectl -n demo wait pod/rfr-mysentinel-0 --for=condition=Ready --timeout=180s
until [ "$(kubectl -n demo get redisfailover mysentinel -o jsonpath='{.status.phase}')" = "Ready" ]; do sleep 5; done
kubectl -n demo exec rfr-mysentinel-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
  grep -E '^(role|master_link_status|master_sync_in_progress):'
```

Require `role:slave`, `master_link_status:up`, and `master_sync_in_progress:0`.

### Step 4 — Move the Sentinel pod (`rfs-mysentinel-2`) {#sentinel-step-4}

```bash
kubectl cordon node-1 node-2
kubectl -n demo delete pod rfs-mysentinel-2
for i in $(seq 1 30); do
  [ "$(kubectl -n demo get pod rfs-mysentinel-2 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] && break
  sleep 2
done
[ "$(kubectl -n demo get pod rfs-mysentinel-2 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] \
  && kubectl uncordon node-1 node-2 \
  || echo "Still Pending; check 'kubectl -n demo describe pod rfs-mysentinel-2' and uncordon node-1 node-2"
kubectl -n demo wait pod/rfs-mysentinel-2 --for=condition=Ready --timeout=120s
```

Uncordon `node-0` if it is returning to service rather than being retired.

### Step 5 — Verify {#sentinel-step-5}

```bash
kubectl -n demo get redis,redisfailover,redissentinel mysentinel
kubectl -n demo get pod -l middleware.instance/name=mysentinel -L redis.middleware.alauda.io/role -o wide
kubectl -n demo get endpoints rfr-mysentinel-read-write rfr-mysentinel-read-only
kubectl -n demo get pvc -l middleware.instance/name=mysentinel \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

## Troubleshooting {#troubleshooting}

- **CR stays `Initializing` / `Creating` / `Error`**: Check `Redis.status.message`, `DistributedRedisCluster.status.reason`, or `RedisFailover.status.message` for the exact blocker (`pods ... unschedulable`, `replica ... master link is not up`, `not all nodes monitored`).
- **Recreated pod stays `Pending`**: Check `kubectl -n demo describe pod <pod>` for TopoLVM capacity shortage on `node-3`, `nodeSelector`/`tolerations` mismatch, or hard anti-affinity conflicts. Uncordon `node-1` and `node-2` if you abort the move.
- **RDB resync drops repeatedly on large datasets**: Raise `client-output-buffer-limit` in `Redis.spec.customConfig`; see [Resolve Master-Replica Sync Failure](./How_to_Resolve_Master_Replica_Sync_Failure.md).
- **Cluster: `fail` entry in `CLUSTER NODES` after pod IP change**: Compare the `fail` ID against `Redis.status.clusterNodes[].id` (and `CLUSTER MYID` on running pods) first; never `CLUSTER FORGET` an ID owned by a live pod. For genuinely orphaned IDs, see [Cleanup Invalid Redis Cluster Nodes](./How_to_Cleanup_Invalid_Cluster_Nodes.md).
- **Sentinel: `SENTINEL FAILOVER` returns `INPROG` or `NOGOODSLAVE`**: Wait for an in-progress failover to update `RedisFailover.status.master`, or check `INFO replication` on each replica if none is online/eligible.
- **Sentinel: `INFO sentinel` shows `slaves=3` after pod IP change**: Once `RedisFailover` is `Ready`, run `SENTINEL RESET mymaster` on each Sentinel pod to clear stale `s_down` replica IPs.
