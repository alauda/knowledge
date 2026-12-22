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

A TopoLVM volume stays on the worker node that provisioned it. When that node needs to be drained or decommissioned, evicting a Redis pod does not move its storage: the recreated pod keeps referencing its existing PersistentVolumeClaim (PVC), so it either schedules back onto the original node or remains `Pending` once that node is cordoned.

### CRD Hierarchy and Operator Capabilities {#crd-and-operator-role}

In Alauda Data Services Cache E1, you manage instances through the top-level **`Redis`** resource (`redis.middleware.alauda.io/v1`), which `redis-operator` reconciles into architecture-specific sub-resources and workloads:

- **Top-level `Redis` CR**: Aggregates instance phase (`.status.phase`), error or progress details (`.status.message`), active bundle version (`.status.upgradeStatus.crVersion`), credential Secret reference (`.status.passwordSecretName`), PVC selector labels (`.status.matchLabels`), extended metrics reference (`.status.detailedStatusRef`), and live per-pod topology (`.status.clusterNodes[]`, including pod name, `Master`/`Slave` role, deterministic Redis node ID, `masterRef`, worker node IP, and hash slots).
- **Cluster mode (`spec.arch: cluster`)**: Reconciles a **`DistributedRedisCluster`** (`distributedredisclusters.redis.kun/v1alpha1`), per-shard `StatefulSet`s (`drc-<instance>-<shard>`), per-pod `nodes.conf` backup `ConfigMap`s, and `RedisUser` ACL resources. Each pod owns a `redis-data-drc-<instance>-<shard>-<ordinal>` PVC.
- **Sentinel mode (`spec.arch: sentinel`)**: Reconciles a **`RedisFailover`** (`redisfailovers.databases.spotahome.com/v1`) managing data `StatefulSet` `rfr-<instance>` (`redis-data-rfr-<instance>-<ordinal>` PVCs) and a **`RedisSentinel`** (`redissentinels.databases.spotahome.com/v1`) managing stateless Sentinel `StatefulSet` `rfs-<instance>` (no PVCs). `redis-operator` continuously stamps live `redis.middleware.alauda.io/role=master|slave` labels onto `rfr-*` pods to route the `rfr-<instance>-read-write` and `rfr-<instance>-read-only` Services, and records the elected primary in `RedisFailover.status.master`.

During node migration, `redis-operator` and the built-in `/opt/redis-tools` lifecycle hooks handle the Redis-layer heavy lifting automatically:

1. **Graceful `preStop` primary handover (bundle `5.1.1+`)**: Deleting a primary pod (without deleting its PVC) invokes `/opt/redis-tools cluster shutdown` (Cluster) or `/opt/redis-tools failover shutdown` (Sentinel) using operator-managed credentials and mTLS certificates. From instance bundle `5.1.1` onward (`.status.upgradeStatus.crVersion`), Cluster mode runs a coordinated `CLUSTER FAILOVER` to its shard replica, and Sentinel mode (on Redis `6.2+`) lowers `replica-priority` to `0`, engages a short write-freeze lease, waits for replicas to catch up to `master_repl_offset`, runs `SENTINEL FAILOVER`, and demotes the old primary without losing acknowledged writes. (On bundles earlier than `5.1.1`, use explicit manual switchover or stop application writes first as noted in Step 2 of each section.)
2. **Automatic rejoin on a fresh PVC**: Once a replica pod's PVC and pod are deleted onto a replacement node, its `StatefulSet` binds a new local volume there. On boot, `/opt/redis-tools` restores the pod's deterministic Redis node ID (Cluster) or resolves the current primary from Sentinel (Sentinel), and `redis-operator` rejoins it to replication.
3. **Replication-link and topology convergence in CR status**: The pod readiness probe blocks while RDB data is loading into memory, and `DistributedRedisCluster` (`4.1.2+`) / `RedisFailover` / `Redis` only return to `Healthy` / `Ready` once `master_link_status` is `up` across all replicas and all slots or Sentinel monitors are healthy.

:::danger Never wipe an active primary or bypass Sentinel
Deleting a data pod's PVC destroys its local dataset. Every Cluster shard or Sentinel instance you migrate must have at least one synced replica, and you must hand primary leadership over to a replica (confirming the pod on the retiring node reports `Slave` in `Redis.status.clusterNodes`) **before** deleting its PVC. Do not run this procedure on a zero-replica Cluster (`spec.replicas.cluster.slave: 0`) or a single-node Sentinel instance (`spec.replicas.sentinel.slave: 0`). In Sentinel mode, never run `SLAVEOF NO ONE` or `REPLICAOF NO ONE` directly on a replica.
:::

## Prerequisites {#prerequisites}

The examples below evacuate `node-0` (`192.168.10.10`) onto a replacement node `node-3` in namespace `demo`, while `node-1` (`192.168.10.11`) and `node-2` (`192.168.10.12`) remain in service.

### Target node capacity {#check-capacity}

Confirm `node-3` is `Ready` and has enough free TopoLVM volume-group capacity (reported in bytes; replace `00default` if your StorageClass uses a non-default `topolvm.cybozu.com/device-class`) for the data PVCs being moved:

```bash
kubectl get nodes -o custom-columns='NODE:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOPOLVM_FREE:.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default'
```

### Scheduling and anti-affinity rules on the `Redis` CR {#check-anti-affinity}

Inspect node selection, tolerations, and pod anti-affinity through the `Redis` CR before cordoning nodes:

1. **Instance bundle version, node labels, and tolerations**: Check `.status.upgradeStatus.crVersion`, `spec.nodeSelector`, and `spec.tolerations` on the `Redis` CR (`crVersion` determines which `/opt/redis-tools` `preStop` implementation the pods run):

   ```bash
   kubectl -n demo get redis <instance> \
     -o jsonpath='crVersion={.status.upgradeStatus.crVersion} nodeSelector={.spec.nodeSelector} tolerations={.spec.tolerations}{"\n"}'
   ```

   If the instance restricts placement to labeled or tainted nodes, widen the rule via **Web Console > Actions > Update Scheduling Configuration** (or on the `Redis` CR) so `node-3` is eligible **while still matching `node-0`, `node-1`, and `node-2`** until `node-0` is evacuated.

2. **Pod anti-affinity**:
   - **Cluster mode**: `redis-operator` applies `spec.affinityPolicy` unless overridden by `spec.affinity`. Instances created from the web console default to `AntiAffinity`; manifests omitting both fields default to `SoftAntiAffinity`:

     ```bash
     kubectl -n demo get redis mycluster -o jsonpath='affinityPolicy={.spec.affinityPolicy}{"\n"}'
     kubectl -n demo get pod drc-mycluster-0-0 -o jsonpath='{.spec.affinity.podAntiAffinity}{"\n"}'
     ```

     - `AntiAffinity`: Hard anti-affinity across the entire instance (at most one `drc-mycluster-*` pod per node), so `node-3` cannot already run any `drc-mycluster-*` pod. Changing `spec.affinityPolicy` triggers a rolling restart across all shards.
     - `AntiAffinityInSharding`: Hard anti-affinity within each shard (`drc-mycluster-<shard>-*`); `node-3` cannot already host a peer pod from the same shard.
     - `SoftAntiAffinity`: Preferred anti-affinity; pods can schedule onto any uncordoned node with storage space, though you should avoid placing a shard's primary and its only replica on the same node.

   - **Sentinel mode**: `redis-operator` ignores `spec.affinityPolicy` and applies `spec.affinity` to data pods (`rfr-*`) and `spec.sentinel.affinity` to Sentinel pods (`rfs-*`). Instances created from the web console default both to hard `podAntiAffinity` (`requiredDuringSchedulingIgnoredDuringExecution` on `kubernetes.io/hostname`), so inspect the pods directly:

     ```bash
     kubectl -n demo get pod rfr-mysentinel-0 -o jsonpath='{.spec.affinity.podAntiAffinity}{"\n"}'
     kubectl -n demo get pod rfs-mysentinel-0 -o jsonpath='{.spec.affinity.podAntiAffinity}{"\n"}'
     ```

     When `requiredDuringSchedulingIgnoredDuringExecution` is present, `node-3` cannot already host another `rfr-mysentinel-*` pod (or another `rfs-mysentinel-*` pod when moving a Sentinel).

### Supplementary `redis-cli` credentials and TLS {#native-redis-cli}

Routine status checks and `preStop` primary handovers use the CR status fields and operator hooks directly and require no manual `redis-cli` login. When you run supplementary `redis-cli` diagnostics:

- **Credentials**: Read the data-node password Secret name from `Redis.status.passwordSecretName` and (in Sentinel mode, enabled by default in the web console from `v5.1.0`) the Sentinel password Secret name from `Redis.spec.sentinel.passwordSecret` (see [How to Set a Password on Redis Sentinel Nodes](./How_to_Set_Sentinel_Node_Password.md)).
- **Mutual TLS (`spec.enableTLS: true`)**: Both Redis (`6379`) and Sentinel (`26379`) disable plaintext ports. After startup, plaintext certificates are removed while `/tmp/{ca,tls}.*` (data pods) and `/data/{ca,tls}.*` (Sentinel pods, whose root filesystem is read-only with no `/tmp` mount) hold encrypted copies used by `/opt/redis-tools` probes. Never overwrite or delete those files; extract temporary certificates to distinct `cli-*` filenames inside `sh -c` and clean them up immediately:

  ```bash
  # Data pod (drc-* or rfr-*, port 6379)
  kubectl -n demo exec <data-pod> -c redis -- sh -c '
    for k in ca.crt tls.crt tls.key; do
      /opt/redis-tools helper get-secret --name "$TLS_SECRET_NAME" --key "$k" > "/tmp/cli-$k"
    done
    REDISCLI_AUTH="<password>" redis-cli --tls \
      --cacert /tmp/cli-ca.crt --cert /tmp/cli-tls.crt --key /tmp/cli-tls.key \
      INFO replication
    rm -f /tmp/cli-ca.crt /tmp/cli-tls.crt /tmp/cli-tls.key
  '

  # Sentinel pod (rfs-*, port 26379)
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

This walkthrough evacuates `node-0` onto `node-3` for Cluster instance `mycluster` (3 shards, 1 replica per shard).

### Step 1 — Inspect topology and health via `Redis` and `DistributedRedisCluster` {#cluster-step-1}

Verify that `Redis` reports `Ready`, `DistributedRedisCluster` reports `Healthy` and `InService` with `REPLICAS >= 1`, and inspect pod-to-node placement, roles, deterministic Redis node IDs, and slot ranges from `Redis.status.clusterNodes`:

```bash
kubectl -n demo get redis mycluster
kubectl -n demo get distributedrediscluster mycluster \
  -o custom-columns='NAME:.metadata.name,SHARDS:.status.numberOfMaster,REPLICAS:.spec.clusterReplicas,SERVICE:.status.clusterStatus,STATUS:.status.status,REASON:.status.reason'
kubectl -n demo get redis mycluster \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.id}{"\t"}{.ip}{"\t"}{.nodeName}{"\t"}{.slots}{"\n"}{end}'
kubectl -n demo get pvc -l redis.kun/name=mycluster \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

Sample `Redis.status.clusterNodes` output where `node-0` (`192.168.10.10`) hosts shard-0 primary `drc-mycluster-0-0` and shard-2 replica `drc-mycluster-2-1` (under `AntiAffinityInSharding` or `SoftAntiAffinity`):

```text
drc-mycluster-0-0   Master   8c1e7b9a...   10.244.2.44   192.168.10.10   ["0-5461"]
drc-mycluster-0-1   Slave    3a4f9d12...   10.244.2.53   192.168.10.11
drc-mycluster-1-0   Master   5f2c0e81...   10.244.2.45   192.168.10.11   ["5462-10922"]
drc-mycluster-1-1   Slave    9b0d4c33...   10.244.2.55   192.168.10.12
drc-mycluster-2-0   Master   1d7a6e54...   10.244.2.46   192.168.10.12   ["10923-16383"]
drc-mycluster-2-1   Slave    7e5b2a90...   10.244.2.54   192.168.10.10
```

Stop and resolve any unhealthy shard if `DistributedRedisCluster` does not report `SERVICE=InService`, `STATUS=Healthy`, and `REPLICAS >= 1`. As a supplementary protocol-level check, you can also run `redis-cli --cluster check 127.0.0.1:6379` inside `drc-mycluster-0-0 -c redis` (see [Supplementary redis-cli credentials and TLS](#native-redis-cli) when password or TLS is enabled).

### Step 2 — Hand over primary leadership on `node-0` (`drc-mycluster-0-0`) {#cluster-step-2}

If `node-0` only hosts `Slave` pods in `Redis.status.clusterNodes`, skip to [Step 3](#cluster-step-3).

:::warning Cluster preStop handover on bundles earlier than 5.1.1
Check `Redis.status.upgradeStatus.crVersion` from [Prerequisites](#check-anti-affinity). On bundles earlier than `5.1.1` (`4.x`, `5.0.x`, and `5.1.0`), `/opt/redis-tools cluster shutdown` sends `CLUSTER FAILOVER FORCE` instead of a coordinated handover, which can discard recent acknowledged writes not yet streamed to the replica. On bundles `< 5.1.1` (or if `node-0` is already cordoned), **do not delete `drc-mycluster-0-0` here**: instead, run coordinated `CLUSTER FAILOVER` inside peer replica `drc-mycluster-0-1` (Option B below) and proceed directly to Step 3 once `Redis.status.clusterNodes` shows `drc-mycluster-0-0` as `Slave`.
:::

- **Option A — Operator `preStop` handover (bundle `crVersion >= 5.1.1`, with `node-0` still uncordoned)**:

  Delete **only** the primary pod `drc-mycluster-0-0` (keep its PVC intact):

  ```bash
  kubectl -n demo delete pod drc-mycluster-0-0
  until kubectl -n demo get pod drc-mycluster-0-0 >/dev/null 2>&1; do sleep 2; done
  kubectl -n demo wait pod/drc-mycluster-0-0 --for=condition=Ready --timeout=180s
  ```

  Its `preStop` hook (`/opt/redis-tools cluster shutdown`) sleeps a 1–50 second anti-collision jitter, locates ready peer replica `drc-mycluster-0-1`, and runs a coordinated `CLUSTER FAILOVER` before shutting down; `drc-mycluster-0-0` then restarts on `node-0` against its intact PVC as a `Slave`.

- **Option B — Coordinated `redis-cli` switchover (bundles `< 5.1.1`, or if `node-0` is already cordoned)**:

  Run `CLUSTER FAILOVER` inside peer replica `drc-mycluster-0-1` (add the TLS wrapper from [Supplementary redis-cli credentials and TLS](#native-redis-cli) if `spec.enableTLS` is `true`):

  ```bash
  kubectl -n demo exec drc-mycluster-0-1 -c redis -- \
    env REDISCLI_AUTH='<password>' redis-cli CLUSTER FAILOVER
  ```

After either option, verify in `DistributedRedisCluster` and `Redis.status.clusterNodes` that `drc-mycluster-0-1` holds `Master` (`["0-5461"]`) and `drc-mycluster-0-0` reports `Slave`:

```bash
kubectl -n demo get distributedrediscluster mycluster
kubectl -n demo get redis mycluster \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.nodeName}{"\t"}{.slots}{"\n"}{end}'
```

Do not proceed to Step 3 while any pod on `node-0` still reports `Master`.

### Step 3 — Migrate the replica pods off `node-0` (`drc-mycluster-2-1`, then `drc-mycluster-0-0`) {#cluster-step-3}

With every pod on `node-0` confirmed as `Slave` in `Redis.status.clusterNodes`, relocate them onto `node-3` **one pod at a time**.

1. Cordon `node-0` and the other worker nodes so `node-3` is the only schedulable node with TopoLVM storage (cordon control-plane nodes as well if they are schedulable), then delete `drc-mycluster-2-1`'s PVC and pod together (`--wait=false` avoids blocking on `kubernetes.io/pvc-protection` before the pod exits):

   ```bash
   kubectl cordon node-0 node-1 node-2
   kubectl -n demo delete pvc redis-data-drc-mycluster-2-1 --wait=false
   kubectl -n demo delete pod drc-mycluster-2-1
   ```

2. Wait up to 60 seconds for the scheduler to bind `drc-mycluster-2-1` to `node-3`, then uncordon `node-1` and `node-2` right away while keeping `node-0` cordoned (if the pod stays `Pending`, check `kubectl -n demo describe pod drc-mycluster-2-1` and `DistributedRedisCluster` `.status.reason`, and uncordon `node-1` and `node-2` once resolved):

   ```bash
   for i in $(seq 1 30); do
     [ "$(kubectl -n demo get pod drc-mycluster-2-1 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] && break
     sleep 2
   done
   [ "$(kubectl -n demo get pod drc-mycluster-2-1 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] \
     && kubectl uncordon node-1 node-2 \
     || echo "drc-mycluster-2-1 not yet scheduled on node-3; inspect 'describe pod' and uncordon node-1 node-2"
   ```

3. Wait for `drc-mycluster-2-1` to become `Ready`, poll until `DistributedRedisCluster` returns to `Healthy` / `InService` and `Redis` returns to `Ready` (re-run `kubectl wait` if a large RDB load exceeds 180 seconds), and confirm `master_link_status:up` and `master_sync_in_progress:0` (add the TLS wrapper from [Prerequisites](#native-redis-cli) if TLS is enabled):

   ```bash
   kubectl -n demo wait pod/drc-mycluster-2-1 --for=condition=Ready --timeout=180s
   until [ "$(kubectl -n demo get redis mycluster -o jsonpath='{.status.phase}')" = "Ready" ]; do sleep 5; done
   kubectl -n demo exec drc-mycluster-2-1 -c redis -- \
     env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
     grep -E '^(role|master_host|master_link_status|master_sync_in_progress):'
   ```

4. Re-check `Redis.status.clusterNodes` to confirm `drc-mycluster-0-0` is still `Slave`, then repeat the move for `drc-mycluster-0-0` (uncordoning `node-0` at the end as well only if `node-0` is returning to service rather than being retired):

   ```bash
   kubectl -n demo get redis mycluster \
     -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\n"}{end}'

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
   until [ "$(kubectl -n demo get redis mycluster -o jsonpath='{.status.phase}')" = "Ready" ]; do sleep 5; done
   kubectl -n demo exec drc-mycluster-0-0 -c redis -- \
     env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
     grep -E '^(role|master_host|master_link_status|master_sync_in_progress):'
   ```

### Step 4 — Verify the Cluster instance {#cluster-step-4}

Confirm `Redis` is `Ready`, `DistributedRedisCluster` is `Healthy` / `InService`, `Redis.status.clusterNodes` and all PVCs show zero pods or volumes remaining on `node-0` (`192.168.10.10`), and supplement with `redis-cli --cluster check`:

```bash
kubectl -n demo get redis,distributedrediscluster mycluster
kubectl -n demo get redis mycluster \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.ip}{"\t"}{.nodeName}{"\t"}{.slots}{"\n"}{end}'
kubectl -n demo get pvc -l redis.kun/name=mycluster \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'

# Supplementary protocol check
kubectl -n demo exec drc-mycluster-0-1 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli --cluster check 127.0.0.1:6379
```

## Migrate a Redis Sentinel Instance {#migrate-sentinel}

This walkthrough evacuates `node-0` onto `node-3` for Sentinel instance `mysentinel` (1 primary + 2 replicas, 3 Sentinels). Move only the pods sitting on `node-0`, **one pod at a time**.

### Step 1 — Inspect topology and quorum via `Redis`, `RedisFailover`, and `RedisSentinel` {#sentinel-step-1}

Check the status of all three CRs (`Redis`, `RedisFailover`, `RedisSentinel`), verify the elected primary and ready replica count in `RedisFailover.status`, and list pods with the operator-maintained `redis.middleware.alauda.io/role` label:

```bash
kubectl -n demo get redis,redisfailover,redissentinel mysentinel
kubectl -n demo get redisfailover mysentinel \
  -o jsonpath='phase={.status.phase} ready={.status.instance.redis.ready}/{.status.instance.redis.size} master={.status.master.address} ({.status.master.status}){"\n"}'
kubectl -n demo get pod -l middleware.instance/name=mysentinel -L redis.middleware.alauda.io/role -o wide
kubectl -n demo get pvc -l middleware.instance/name=mysentinel \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n demo get redis mysentinel \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.ip}{"\t"}{.nodeName}{"\n"}{end}'
```

Sample `Redis.status.clusterNodes` output where `node-0` (`192.168.10.10`) hosts data pod `rfr-mysentinel-0` (currently `Master`, carrying label `redis.middleware.alauda.io/role=master`) and `kubectl get pod -o wide` shows Sentinel pod `rfs-mysentinel-2` also on `node-0`:

```text
rfr-mysentinel-0   Master   10.244.2.153   192.168.10.10
rfr-mysentinel-1   Slave    10.244.2.157   192.168.10.12
rfr-mysentinel-2   Slave    10.244.2.158   192.168.10.11
```

Confirm `phase=Ready`, `ready=3/3`, and `master=... (ok)` before proceeding (you can also run supplementary `redis-cli -p 26379 INFO sentinel` inside `rfs-mysentinel-0 -c sentinel` with `REDISCLI_AUTH='<sentinel-password>'` to inspect raw Sentinel counters).

### Step 2 — Hand over primary leadership (if `node-0` hosts the current `master`) {#sentinel-step-2}

If the data pod on `node-0` already shows `ROLE=slave` on the pod label and `Slave` in `Redis.status.clusterNodes`, skip directly to [Step 3](#sentinel-step-3).

:::warning Write-loss behavior across bundle and Redis versions
Check `Redis.status.upgradeStatus.crVersion` from [Prerequisites](#check-anti-affinity). On instance bundle `5.1.1+` with Redis `6.2+`, deleting the primary pod engages an automatic `preStop` write freeze (`CLIENT PAUSE WRITE` lease) until an online replica catches up and takes over, preventing acknowledged write loss. On bundles earlier than `5.1.1` (`4.x`, `5.0.x`, and `5.1.0`), on Redis `6.0`, or when running manual `redis-cli SENTINEL FAILOVER`, the old primary is **not** frozen and keeps accepting client writes for ~10 seconds until Sentinel demotes it; those writes are discarded on resync. In those environments, stop write traffic in client applications beforehand (do **not** run `CLIENT PAUSE WRITE` manually before `SENTINEL FAILOVER`, as command pausing blocks Sentinel from demoting the old primary until the pause expires).
:::

Ensure `node-0` is **not cordoned yet** (if `node-0` is already cordoned, skip `kubectl delete pod` and run the manual `SENTINEL FAILOVER` fallback below so `rfr-mysentinel-0` does not sit `Pending` on its old PVC). Delete **only** the primary pod `rfr-mysentinel-0` (keep its PVC intact):

```bash
kubectl -n demo delete pod rfr-mysentinel-0
until kubectl -n demo get pod rfr-mysentinel-0 >/dev/null 2>&1; do sleep 2; done
kubectl -n demo wait pod/rfr-mysentinel-0 --for=condition=Ready --timeout=180s
```

Its `preStop` hook (`/opt/redis-tools failover shutdown`) sets `replica-priority 0`, coordinates Sentinel promotion, demotes `rfr-mysentinel-0`, and shuts down cleanly (taking roughly 65 seconds within `terminationGracePeriodSeconds: 300`). `rfr-mysentinel-0` then restarts on `node-0` against its intact PVC as a replica, and `redis-operator` updates `redis.middleware.alauda.io/role=master` (and `rfr-mysentinel-read-write` Service endpoints) onto the promoted pod.

Confirm in `RedisFailover.status.master`, `Redis.status.clusterNodes`, and the pod role labels that `rfr-mysentinel-0` is now `Slave`:

```bash
kubectl -n demo get redisfailover mysentinel \
  -o jsonpath='phase={.status.phase} master={.status.master.address} ({.status.master.status}){"\n"}'
kubectl -n demo get pod -l app.kubernetes.io/component=redis,app.kubernetes.io/name=mysentinel -L redis.middleware.alauda.io/role
```

If `rfr-mysentinel-0` still holds `master` (or if `node-0` was already cordoned beforehand), trigger manual failover via Sentinel and wait ~15 seconds until `RedisFailover.status.master` and `Redis.status.clusterNodes` show `rfr-mysentinel-0` as `Slave` (omit `REDISCLI_AUTH` only if `spec.sentinel.passwordSecret` is unset; see [Supplementary redis-cli credentials and TLS](#native-redis-cli) if TLS is enabled):

```bash
kubectl -n demo exec rfs-mysentinel-0 -c sentinel -- \
  env REDISCLI_AUTH='<sentinel-password>' redis-cli -p 26379 SENTINEL FAILOVER mymaster
```

Do not proceed to Step 3 until `rfr-mysentinel-0` reports `Slave`.

### Step 3 — Migrate the replica data pod off `node-0` (`rfr-mysentinel-0`) {#sentinel-step-3}

With `rfr-mysentinel-0` confirmed as a `Slave`, cordon `node-0` and the other worker nodes so only `node-3` can accept the recreated pod and volume (cordon control-plane nodes too if they are schedulable), then delete its PVC and pod:

```bash
kubectl cordon node-0 node-1 node-2
kubectl -n demo delete pvc redis-data-rfr-mysentinel-0 --wait=false
kubectl -n demo delete pod rfr-mysentinel-0
```

Wait up to 60 seconds for the scheduler to bind `rfr-mysentinel-0` to `node-3`, then uncordon `node-1` and `node-2` while leaving `node-0` cordoned (if the pod stays `Pending`, check `kubectl -n demo describe pod rfr-mysentinel-0` and `RedisFailover.status.message`, and uncordon `node-1` and `node-2` once resolved):

```bash
for i in $(seq 1 30); do
  [ "$(kubectl -n demo get pod rfr-mysentinel-0 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] && break
  sleep 2
done
[ "$(kubectl -n demo get pod rfr-mysentinel-0 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] \
  && kubectl uncordon node-1 node-2 \
  || echo "rfr-mysentinel-0 not yet scheduled on node-3; inspect 'describe pod' and uncordon node-1 node-2"
```

Wait for `rfr-mysentinel-0` to reach `Ready`, poll until `RedisFailover` and `Redis` return to `Ready` (`RedisFailover` only enters `Ready` after `master_link_status` is `up` and Sentinel monitors all data pods; re-run `kubectl wait` if large RDB loading exceeds 180 seconds), and confirm `master_link_status:up` and `master_sync_in_progress:0` (add the TLS wrapper from [Prerequisites](#native-redis-cli) if TLS is enabled):

```bash
kubectl -n demo wait pod/rfr-mysentinel-0 --for=condition=Ready --timeout=180s
until [ "$(kubectl -n demo get redisfailover mysentinel -o jsonpath='{.status.phase}')" = "Ready" ]; do sleep 5; done
kubectl -n demo exec rfr-mysentinel-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
  grep -E '^(role|master_host|master_link_status|master_sync_in_progress):'
```

### Step 4 — Migrate the Sentinel pod off `node-0` (`rfs-mysentinel-2`) {#sentinel-step-4}

Sentinel pods carry no PVCs. With `node-0` still cordoned, cordon `node-1` and `node-2` so `rfs-mysentinel-2` lands on `node-3` (under hard anti-affinity, `node-1` and `node-2` already host `rfs-mysentinel-0` and `rfs-mysentinel-1`), delete the pod, wait up to 60 seconds for it to bind to `node-3`, and uncordon `node-1` and `node-2`:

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

Confirm `Redis`, `RedisFailover`, and `RedisSentinel` all report `Ready`, `rfr-mysentinel-read-write` points to the single `master`-labeled pod, and no pods or PVCs remain on `node-0`:

```bash
kubectl -n demo get redis,redisfailover,redissentinel mysentinel
kubectl -n demo get pod -l middleware.instance/name=mysentinel -L redis.middleware.alauda.io/role -o wide
kubectl -n demo get endpoints rfr-mysentinel-read-write rfr-mysentinel-read-only
kubectl -n demo get pvc -l middleware.instance/name=mysentinel \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

As supplementary protocol-level checks, inspect `INFO sentinel` (`status=ok,slaves=2,sentinels=3`) and compare `DBSIZE` across data pods (note that `DBSIZE` matches exactly only when writes are idle and keys are not actively expiring; under live traffic, compare `master_repl_offset` and `slave_repl_offset` in `INFO replication`):

```bash
kubectl -n demo exec rfs-mysentinel-0 -c sentinel -- \
  env REDISCLI_AUTH='<sentinel-password>' redis-cli -p 26379 INFO sentinel

for pod in rfr-mysentinel-0 rfr-mysentinel-1 rfr-mysentinel-2; do
  kubectl -n demo exec "$pod" -c redis -- \
    env REDISCLI_AUTH='<password>' redis-cli DBSIZE
done
```

## Troubleshooting {#troubleshooting}

- **`Redis` stays in `Initializing` or `Error` after moving a pod**: Check `Redis.status.message`, `DistributedRedisCluster.status.reason` (Cluster), or `RedisFailover.status.message` (Sentinel) first: `redis-operator` surfaces specific blockers directly there (such as `pods ... unschedulable`, `replica ... master link is not up`, `slots ... missing`, or `not all nodes monitored`).
- **Recreated pod stays `Pending`**: Inspect `kubectl -n demo describe pod <pod>` for TopoLVM volume-group exhaustion on `node-3`, `spec.nodeSelector` / `spec.tolerations` excluding `node-3`, hard anti-affinity conflicts with an existing pod of the same instance on `node-3` (`spec.affinityPolicy` / `spec.affinity` in Cluster mode; `spec.affinity` / `spec.sentinel.affinity` in Sentinel mode), or leftover cordons. Remember to uncordon `node-1` and `node-2` if you abort the migration.
- **Full resync drops or loops on large datasets**: Heavy concurrent writes during initial RDB transfer can overflow `client-output-buffer-limit` on the primary. Adjust `spec.customConfig` on the `Redis` CR per [Resolve Master-Replica Sync Failure](./How_to_Resolve_Master_Replica_Sync_Failure.md).
- **Cluster mode: Orphaned `fail` entry in `CLUSTER NODES`**: `redis-operator` preserves a deterministic Redis node ID per `<namespace>/<podName>` across PVC deletion (visible in `Redis.status.clusterNodes[].id` and `DistributedRedisCluster.status.nodes[].id`). On CNIs that assign a new pod IP on recreation (such as Calico), check `.status.clusterNodes[].id` (and `CLUSTER MYID` on every running pod) before running `CLUSTER FORGET`, even when the `fail` entry lists an old IP that no current pod owns: a transient `fail` entry carrying a live pod's node ID heals automatically (via startup peer-address rewrite in `redis-operator` 5.1+ or cluster gossip in earlier releases) and must **not** be forgotten. Only follow [Cleanup Invalid Redis Cluster Nodes](./How_to_Cleanup_Invalid_Cluster_Nodes.md) when the `fail` node ID does not match any live pod.
- **Sentinel mode: Manual `SENTINEL FAILOVER` returns `NOGOODSLAVE` or `INPROG`**: `INPROG` means a failover is already underway; wait for `RedisFailover.status.master` to update. `NOGOODSLAVE` means no replica is online and eligible for promotion (for example, `master_link_status` is down or `replica-priority` is `0`); check `RedisFailover.status.message` and `INFO replication` on each replica before retrying.
- **Sentinel mode: `INFO sentinel` reports an extra replica (`slaves=3`) after a pod IP change**: On CNIs that assign a new pod IP on recreation (such as Calico), Sentinel can retain the old replica address in `s_down` state because automatic operator reset ignores `s_down`-only entries. Once `RedisFailover.status.phase` is `Ready`, run `SENTINEL RESET mymaster` on each Sentinel pod so Sentinel rediscovers only the active replicas.

## Limitations and Notes {#limitations-and-notes}

- **What was tested**: Both Cluster mode (3 shards with 1 replica per shard) and Sentinel mode (1 primary + 2 replicas, 3 Sentinels) were exercised end-to-end on ACP `4.5.0` with TopoLVM (`topolvm-operator` `v4.5.13`) and Alauda Data Services Cache E1 (`redis-operator` `v5.2.0-beta` pre-release build with Redis `7.2.17`, cross-checked against GA `v5.1.1`; password authentication, IPv4 Kube-OVN without TLS), covering primary switchover, replica PVC replacement across nodes, stateless Sentinel migration, CRD status convergence, and key verification. TLS-enabled startup behavior, pod-IP-change handling, and `preStop` write-freeze failover mechanics were verified against the operator implementation.
