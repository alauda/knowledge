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
Alauda Data Services Cache E1 4.x and 5.x (formerly Alauda Cache Service for Redis OSS / Alauda Cache Service E1) on ACP 4.x, using dynamically provisioned node-local storage such as TopoLVM.
:::

## Background

A Sentinel-mode `Redis` instance deploys two `StatefulSet`s:

- `rfr-<instance>`: Redis data pods (`redis` container, plus `redis-exporter` when `spec.exporter.enabled` is `true`), each backed by a `redis-data-rfr-<instance>-<ordinal>` PersistentVolumeClaim (PVC).
- `rfs-<instance>`: Sentinel pods (`sentinel` and `agent` containers), which use no PVCs.

When data pods use node-local storage such as TopoLVM, each PVC is bound to the node where it was created. Evicting or deleting a data pod does not move its volume; to relocate the pod onto another node, delete its PVC along with the pod while scheduling is restricted to the target node, and let the new pod resynchronize from the current primary. Sentinel pods carry no PVCs and reschedule directly when deleted.

:::danger Never bypass Sentinel or wipe the active primary
Never delete the PVC of the pod currently acting as `master`, and do not run this procedure on a single-node (`slave: 0`) instance. To move the current primary, trigger switchover through Sentinel (`SENTINEL FAILOVER mymaster`), **not** by running `SLAVEOF NO ONE` or `REPLICAOF NO ONE` on a replica. Bypassing Sentinel leaves Sentinel unaware of the promotion, causing it to demote the node back or split writes.
:::

## Prerequisites {#prerequisites}

The examples below evacuate `node-0` (`192.168.10.10`) onto a replacement node `node-3` for instance `mysentinel` in namespace `demo` (1 primary + 2 replicas, 3 Sentinels, with `node-1` at `192.168.10.11` and `node-2` at `192.168.10.12` remaining in service).

### Capacity and pod anti-affinity

Confirm `node-3` is `Ready` and has enough free TopoLVM capacity (reported in bytes; replace `00default` if your StorageClass uses a non-default `topolvm.cybozu.com/device-class`) for the data PVCs being moved:

```bash
kubectl get nodes -o custom-columns='NODE:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOPOLVM_FREE:.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default'
```

In Sentinel mode, `redis-operator` ignores `spec.affinityPolicy` and applies `spec.affinity` to data pods (`rfr-*`) and `spec.sentinel.affinity` to Sentinel pods (`rfs-*`). Instances created from the web console default both to hard `podAntiAffinity` (`requiredDuringSchedulingIgnoredDuringExecution` on `kubernetes.io/hostname`), so inspect the effective rules directly on the pods:

```bash
kubectl -n demo get pod rfr-mysentinel-0 -o jsonpath='{.spec.affinity.podAntiAffinity}{"\n"}'
kubectl -n demo get pod rfs-mysentinel-0 -o jsonpath='{.spec.affinity.podAntiAffinity}{"\n"}'
```

When `requiredDuringSchedulingIgnoredDuringExecution` is present, `node-3` must not already run another `rfr-mysentinel-*` data pod (or another `rfs-mysentinel-*` Sentinel pod when moving a Sentinel), or the recreated pod will remain `Pending`.

### Roles, placement, and Sentinel quorum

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

If `spec.enableTLS` is `true`, both Redis (`6379`) and Sentinel (`26379`) disable plaintext ports and require mutual TLS, while `/tmp/{ca,tls}.*` (data pods) and `/data/{ca,tls}.*` (Sentinel pods, whose root filesystem is read-only with no `/tmp` mount) store encrypted certificates used by health checks. Do not overwrite or delete those files; write plaintext certificates to distinct `cli-*` filenames inside `sh -c` (under `/tmp` on `rfr-*` pods and under `/data` on `rfs-*` pods) and remove `cli-*` afterwards:

```bash
kubectl -n demo exec rfs-mysentinel-0 -c sentinel -- sh -c '
  for k in ca.crt tls.crt tls.key; do
    /opt/redis-tools helper get-secret --name "$TLS_SECRET_NAME" --key "$k" > "/data/cli-$k"
  done
  REDISCLI_AUTH="<sentinel-password>" redis-cli -p 26379 --tls \
    --cacert /data/cli-ca.crt --cert /data/cli-tls.crt --key /data/cli-tls.key \
    INFO sentinel
  rm -f /data/cli-ca.crt /data/cli-tls.crt /data/cli-tls.key
'
```

## Procedure

Move only the pods sitting on `node-0`, **one pod at a time**.

### Step 1 — Fail over the primary (if `node-0` hosts the current `master`) {#step-1-fail-over-primary}

Check the live role of the data pod on `node-0` (omit `REDISCLI_AUTH` if no data-node password is set):

```bash
kubectl -n demo exec rfr-mysentinel-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli ROLE
```

If the first line already reads `slave`, skip directly to [Step 2](#step-2-migrate-data-pod).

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

### Step 2 — Migrate the data pod off `node-0` {#step-2-migrate-data-pod}

With the data pod on `node-0` (`rfr-mysentinel-0`) confirmed to be a `slave`, cordon the source node and the other worker nodes so only `node-3` can accept the recreated pod and volume (cordon control-plane nodes as well if they are schedulable), then delete its PVC and pod:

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

Wait for `rfr-mysentinel-0` to become `Ready` (`2/2` when `redis-exporter` is enabled, `1/1` otherwise) and confirm full synchronization has completed. If initial RDB transfer on a large dataset exceeds 180 seconds, re-run `kubectl wait` until it finishes:

```bash
kubectl -n demo wait pod/rfr-mysentinel-0 --for=condition=Ready --timeout=180s
kubectl -n demo exec rfr-mysentinel-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
  grep -E '^(role|master_host|master_link_status|master_sync_in_progress):'
```

Confirm `role:slave`, `master_link_status:up`, and `master_sync_in_progress:0` before moving the Sentinel pod.

### Step 3 — Migrate the Sentinel pod off `node-0` (`rfs-mysentinel-2`) {#step-3-migrate-sentinel-pod}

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

### Step 4 — Verify the instance {#step-4-verify}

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

## Troubleshooting

- **Recreated pod stays `Pending`**: Inspect `kubectl -n demo describe pod <pod>` for TopoLVM volume-group exhaustion on `node-3`, hard `podAntiAffinity` conflicts with an `rfr-` or `rfs-` pod already on `node-3`, or leftover cordons. Remember to uncordon `node-1` and `node-2` if you abort the migration.
- **Replica resync loops on large datasets**: Heavy concurrent writes during RDB transfer can overflow `client-output-buffer-limit` on the primary. See [Resolve Master-Replica Sync Failure](./How_to_Resolve_Master_Replica_Sync_Failure.md).
- **`SENTINEL FAILOVER` returns `NOGOODSLAVE` or `INPROG`**: `INPROG` means a failover is already underway; wait for it to finish and check `INFO sentinel`. `NOGOODSLAVE` means no replica is online and eligible for promotion (for example, `master_link_status` is down or `replica-priority` is `0`); check `INFO replication` on each replica before retrying.
- **`INFO sentinel` reports an extra replica (`slaves=3`) after a pod IP change**: On CNIs that assign a new pod IP on recreation (such as Calico), Sentinel can keep the old replica address in `s_down` state because automatic operator reset ignores `s_down`-only entries. Once all live replicas have finished syncing (`master_sync_in_progress:0`), run `SENTINEL RESET mymaster` on each Sentinel pod so Sentinel rediscovers only the active replicas.

## Limitations and Notes {#limitations-and-notes}

- **What was tested**: Exercised end-to-end on ACP `4.5.0` with TopoLVM (`topolvm-operator` `v4.5.13`) and Alauda Data Services Cache E1 (`redis-operator` `v5.2.0-beta` pre-release build with Redis `7.2.17`, cross-checked against GA `v5.1.1`; 1 primary + 2 replicas, 3 Sentinels, IPv4 Kube-OVN without TLS), covering replica data pod migration, `SENTINEL FAILOVER`, former-primary data pod migration, Sentinel pod migration, and key verification. TLS-enabled startup behavior, pod-IP-change handling, and failover write-loss mechanics were verified against the operator implementation.
