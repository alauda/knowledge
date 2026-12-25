---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - 4.x
---

# How to Migrate a Redis Sentinel Instance Across Kubernetes Clusters With an RDB Snapshot

## Introduction

This guide describes how to move a Sentinel-mode Redis instance to a different Kubernetes cluster while also changing the StorageClass or the underlying storage. The dataset is carried across as a Redis database snapshot (RDB) file, `/data/dump.rdb`: writes are frozen on the source, a final snapshot is taken, the file is copied into a freshly created target instance, and only after the data is verified are replicas restored and the client application switched over.

The target instance is deliberately created with a single Primary and no Replicas (`master: 1`, `slave: 0`) so that the imported snapshot is loaded exactly once and cannot be overwritten by a replication full sync before it has been checked.

:::info Applicable Version
Sentinel-mode instances managed by redis-operator **4.0 and later**, on both the source and the target cluster. The commands were verified on redis-operator 5.1.1 with Redis 7.2.
:::

:::note
This document uses "Primary" and "Replica" to refer to the main Redis node and its replicas. This is the current standard terminology, replacing the previously used "Master"/"Slave". The `master` and `slave` field names still appear in the `Redis` custom resource and in `redis-cli` output, and are kept verbatim where they are part of an API or command output.
:::

### When to Use This Procedure

Use this procedure when:

- The S3 object-storage backup and restore path is not available.
- Writes from the client application can be stopped for the duration of the migration window.
- The Redis version and configuration on the source and the target are compatible.

The procedure needs only access to the Kubernetes API of both clusters. It therefore also works when the two clusters have no network path between them, or when the instances cannot be exposed outside their cluster.

Use a different guide in these cases:

- **The migration must be online.** See [Migrate Redis Data Across Kubernetes Clusters](./How_to_Migrate_Redis_Across_Clusters.md), which uses RedisShake to replicate the data over the network while the source stays in service.
- **The instance stays in the same cluster and only moves to other nodes.** See [How to Migrate Redis Instances to Another Node](./How_to_Migrate_Redis_Instances_to_Another_Node.md).

## Prerequisites

1. **Matching Redis version and configuration.** The source and target instances run the same Redis version with compatible configuration.
2. **Target capacity.** The target PVC is at least as large as the actual source dataset, and uses a StorageClass that exists in the new cluster.
3. **API access to both clusters.** The workstation running the procedure can reach the Kubernetes API of both the old and the new cluster, with a `kubectl` context configured for each.
4. **`tar` in the Redis container.** `kubectl cp` requires `tar` to be present inside the container. Verify this before the migration window starts.

:::warning
Create the target instance with the **RDB parameter template**, not the AOF template. When `appendonly yes` is active, Redis loads the AOF file on startup and ignores `dump.rdb`, so the imported snapshot produces an empty dataset. See [Backup and Restore Compatibility With Parameter Templates](./Backup_Restore_Template_Compatibility.md) for the loading rules and for the procedure to re-enable AOF after the data is verified.
:::

## Migration Procedure

Replace the cluster context, namespace, pod names, and `<password>` in the commands below to match your environment. The examples pass the password to `redis-cli` in the `REDISCLI_AUTH` environment variable; leave out `env REDISCLI_AUTH='<password>'` if the instance has no password. If TLS is enabled on the instance, `redis-cli` also needs the TLS options shown in the [prerequisites of the node migration guide](./How_to_Migrate_Redis_Instances_to_Another_Node.md#prerequisites).

### 1. Stop Writes From the Client Application

Stop every component that can write to Redis. For a GitLab deployment this includes Puma, Sidekiq, and any other worker that holds a Redis connection. Confirm that all of them are stopped **before** generating the final snapshot — a write that lands after `BGSAVE` will not be part of the migrated dataset.

### 2. Record the Source Keyspace

Use `INFO keyspace` to record the number of keys and the number of keys with an expiration for each logical database. This is the baseline you compare against after the import.

Use the Primary of the source instance as `<source-pod>` in this step and in steps 3 and 4. It is the pod whose `ROLE` is `master`:

```bash
kubectl --context <source-context> -n <namespace> get pod \
  -l middleware.instance/name=<source-instance-name> -L redis.middleware.alauda.io/role
```

```bash
kubectl --context <source-context> -n <namespace> exec <source-pod> -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli INFO keyspace
```

### 3. Generate the Final RDB Snapshot

```bash
kubectl --context <source-context> -n <namespace> exec <source-pod> -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli BGSAVE

kubectl --context <source-context> -n <namespace> exec <source-pod> -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli INFO persistence
```

Do not continue until `INFO persistence` reports both of the following:

```text
rdb_bgsave_in_progress:0
rdb_last_bgsave_status:ok
```

### 4. Export the RDB File

```bash
kubectl --context <source-context> -n <namespace> cp \
  -c redis "<source-pod>:/data/dump.rdb" ./dump.rdb

sha256sum ./dump.rdb
```

Record the file size and the SHA-256 checksum.

### 5. Create the Target Instance

Install redis-operator 4.0 or later in the new cluster, then create a Sentinel-mode Redis instance using the RDB parameter template and the new StorageClass. The replica counts must be set as follows:

```yaml
spec:
  replicas:
    sentinel:
      master: 1
      slave: 0
```

Wait until `rfr-<instance-name>-0` is Ready. The target instance must not receive any application traffic at this point.

### 6. Import the RDB File

```bash
kubectl --context <target-context> -n <namespace> cp \
  -c redis ./dump.rdb "rfr-<instance-name>-0:/data/dump.rdb"

kubectl --context <target-context> -n <namespace> exec "rfr-<instance-name>-0" -c redis -- \
  sha256sum /data/dump.rdb
```

The checksum inside the pod must match the one recorded in step 4. If it does not, copy the file again — do not proceed with a mismatched snapshot.

### 7. Restart Redis in Place {#restart-redis}

Redis only reads `dump.rdb` at startup, so the Redis process must be restarted to load the imported file. Stop it with `SHUTDOWN NOSAVE`, which does not write the empty in-memory dataset over the file you just copied:

```bash
kubectl --context <target-context> -n <namespace> exec "rfr-<instance-name>-0" -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli SHUTDOWN NOSAVE
```

Kubernetes restarts the `redis` container in the same pod, with the same IP address and the same PVC. Wait until the `RESTARTS` count of the pod has increased and the instance is `Ready` again, which normally takes about one minute. If you repeat this step, the pod can show `CrashLoopBackOff` for a short time, because Kubernetes delays repeated restarts:

```bash
kubectl --context <target-context> -n <namespace> get pod "rfr-<instance-name>-0"
kubectl --context <target-context> -n <namespace> get redis.middleware.alauda.io "<instance-name>"
```

:::danger Do not delete the pod
Restart Redis in place instead of deleting the pod. If the recreated pod gets a new IP address, deleting it breaks the import:

- **A forced deletion (`--grace-period=0 --force`) loses the imported data.** The old Redis process keeps running for a short time, and Sentinel still reports it as the Primary. The recreated pod joins it as a Replica, and the full sync replaces the imported data with the empty dataset. The instance still becomes `Ready`.
- **A normal deletion leaves the instance in `Initializing`.** The pod takes about five minutes to stop, and the recreated pod then tries to replicate from the old address.

Some network plugins, such as Kube-OVN, keep the IP address of a StatefulSet pod by default. Do not rely on this: after a forced deletion, the old and the new Redis process can still use the same PVC at the same time.
:::

### 8. Verify the Imported Data

```bash
kubectl --context <target-context> -n <namespace> logs "rfr-<instance-name>-0" -c redis

kubectl --context <target-context> -n <namespace> exec "rfr-<instance-name>-0" -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli INFO keyspace
```

Check that:

- The Redis log contains `Done loading RDB, keys loaded: <count>` with the expected count, and no RDB format, checksum, or load-failure errors. `ERROR Failover` lines before Redis starts are expected: they come from a startup check that runs while Sentinel still marks the restarted Primary as down.
- `INFO keyspace` matches the baseline recorded in step 2.
- Key expirations keep advancing during the migration, so the target may report slightly fewer keys than the source. A small shortfall accounted for by expired keys is expected; an unexplained gap is not.
- The application's critical Redis keys can be read back.

If the target is empty, the imported file was not loaded or was overwritten. The source is unchanged, so repeat steps 6 and 7.

### 9. Restore Replicas and Switch the Application Over

Restore the replica count by editing the Redis custom resource. The example below returns the instance to two nodes:

```bash
kubectl --context <target-context> -n <namespace> patch \
  redis.middleware.alauda.io "<instance-name>" --type=merge \
  -p '{"spec":{"replicas":{"sentinel":{"master":1,"slave":1}}}}'
```

The operator scales the Redis StatefulSet to `master + slave` pods. The new `rfr-<instance-name>-1` pod is created with its own new PVC and performs a full sync from the current Primary. Wait for all pods to become Ready, then confirm the topology:

```text
# On the Primary — INFO replication
role:master
connected_slaves:<expected replica count>

# On each Replica — INFO replication
master_link_status:up
```

Finally, update the client application's Redis/Sentinel address, credentials, and logical database number, start the application, and run basic validation such as login, project access, and background job execution.

## Rollback

- Keep the source instance and its PVCs until the migration has been formally accepted.
- As long as the target has not accepted any writes, roll back by stopping the target instance and pointing the application back at the source Redis.
- Once the target has accepted new writes, the two datasets have diverged and a direct switch back is no longer safe. Stop writes first and handle the reverse migration as a separate exercise.

## Important Considerations

- **Freeze writes before `BGSAVE`, not after.** The snapshot is a point-in-time copy; anything written after it is lost on cutover.
- **Verify the checksum on both sides.** A truncated `kubectl cp` produces a file that Redis may partially load without an obvious error.
- **Restart Redis with `SHUTDOWN NOSAVE`, and do not delete the pod.** A plain `SHUTDOWN` saves the empty in-memory dataset over the imported `dump.rdb`, and deleting the pod can lose the imported data as described in [step 7](#restart-redis).
- **Keep the target at zero replicas until the data is verified.** Scaling out before verification propagates a bad dataset to the new Replicas through a full sync.
- **Use the RDB parameter template.** With the AOF template the imported snapshot is ignored on startup.
- **The Replica PVCs are new.** Restoring the replica count provisions fresh PVCs from the new StorageClass and populates them by full sync; the old cluster's volumes are never reused.
