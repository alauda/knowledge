---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - 4.x
id: KB261200033
sourceSHA: 53a316cd535ac2691b1136cba2637b96e3d7dc1f71b529119e9d2c13d3ae757f
---

# 如何将 Redis 实例迁移到另一个节点

:::info 适用版本
Alauda 数据服务缓存 E1 4.x 和 5.x 在 ACP 4.x 上，适用于集群模式（`spec.arch: cluster`）和哨兵模式（`spec.arch: sentinel`）实例，使用动态配置的节点本地存储（TopoLVM）。
:::

## 问题 {#background}

节点本地 TopoLVM PVC（在集群模式下为 `redis-data-drc-<instance>-<shard>-<ordinal>`；在哨兵模式下为 `redis-data-rfr-<instance>-<ordinal>`）保持绑定到创建它们的工作节点。排空或封锁该节点会导致被驱逐的数据 Pod 处于 `Pending` 状态。

要将实例从 `node-0` 迁移到 `node-3`，首先需要将主节点的领导权从 `node-0` 切换，然后逐个删除每个从节点的 PVC 和 Pod，同时将调度限制为 `node-3`，以便 `redis-operator` 配置新的卷并重新同步数据。哨兵 Pod（`rfs-<instance>`）没有 PVC，删除后会直接重新调度。

:::danger 数据安全规则
每个迁移的集群分片或哨兵实例必须至少有一个已同步的从节点（`slave >= 1`）。在删除其 PVC 之前，确认 `node-0` 上的每个数据 Pod 在 `Redis.status.clusterNodes` 中报告为 `Slave`，并且绝不要在从节点上运行 `SLAVEOF NO ONE` 或 `REPLICAOF NO ONE`。
:::

## 先决条件 {#prerequisites}

以下示例将 `node-0`（`192.168.10.10`）迁移到 `node-3`，命名空间为 `demo`，`node-1`（`192.168.10.11`）和 `node-2`（`192.168.10.12`）保持在线。

1. **检查 `node-3` 上的可用 TopoLVM 容量**（以字节为单位；如果您的 StorageClass 使用其他 `device-class`，请替换 `00default`）：

   ```bash
   kubectl get nodes -o custom-columns='NODE:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOPOLVM_FREE:.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default'
   ```

2. **检查 `Redis` 包版本和调度约束**：

   ```bash
   kubectl -n demo get redis <instance> \
     -o jsonpath='crVersion={.status.upgradeStatus.crVersion} affinityPolicy={.spec.affinityPolicy} nodeSelector={.spec.nodeSelector} tolerations={.spec.tolerations}{"\n"}'
   kubectl -n demo get pod <any-instance-pod> -o jsonpath='{.spec.affinity.podAntiAffinity}{"\n"}'
   ```

   - 如果设置了 `nodeSelector` 或 `tolerations`，请通过 **Web 控制台 > 操作 > 更新调度配置**（或在 `Redis` CR 上）将其扩展以包含 `node-3`，同时保持 `node-0` 匹配，直到迁移完成。
   - 如果存在 `requiredDuringSchedulingIgnoredDuringExecution`（控制台默认的 `AntiAffinity` 在集群模式下；在哨兵模式下的默认 `spec.affinity` / `spec.sentinel.affinity`），则 `node-3` 不能已经托管同一实例/组件的其他 Pod（`AntiAffinityInSharding` 仅阻止来自同一分片的 Pod）。

3. **TLS 包装器用于补充的 `redis-cli` 命令（仅当 `spec.enableTLS: true` 时）**：

   操作员检查和 `preStop` 移交会自动处理凭据和 mTLS。当在 TLS 实例上手动运行 `redis-cli` 时，将临时证书写入 `cli-*` 路径（切勿触碰现有的 `/tmp/{ca,tls}.*` 或 `/data/{ca,tls}.*` 文件，这些文件由探针使用；哨兵 Pod 具有只读的 rootfs，只有 `/data` 是可写的）：

   ```bash
   # 数据 Pod（端口 6379；在 rfs-* Pod 上使用 /data/cli-* 和 -p 26379 -c sentinel）
   kubectl -n demo exec <data-pod> -c redis -- sh -c '
     for k in ca.crt tls.crt tls.key; do
       /opt/redis-tools helper get-secret --name "$TLS_SECRET_NAME" --key "$k" > "/tmp/cli-$k"
     done
     REDISCLI_AUTH="<password>" redis-cli --tls \
       --cacert /tmp/cli-ca.crt --cert /tmp/cli-tls.crt --key /tmp/cli-tls.key INFO replication
     rm -f /tmp/cli-ca.crt /tmp/cli-tls.crt /tmp/cli-tls.key
   '
   ```

跳转到您的架构：[集群模式](#migrate-cluster) | [哨兵模式](#migrate-sentinel)

## 迁移 Redis 集群实例 {#migrate-cluster}

### 步骤 1 — 检查 CR 状态和 Pod 放置 {#cluster-step-1}

```bash
kubectl -n demo get redis mycluster
kubectl -n demo get distributedrediscluster mycluster \
  -o custom-columns='NAME:.metadata.name,SHARDS:.status.numberOfMaster,REPLICAS:.spec.clusterReplicas,SERVICE:.status.clusterStatus,STATUS:.status.status,REASON:.status.reason'
kubectl -n demo get redis mycluster \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.id}{"\t"}{.ip}{"\t"}{.nodeName}{"\t"}{.slots}{"\n"}{end}'
kubectl -n demo get pvc -l redis.kun/name=mycluster \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

在继续之前，需要 `SERVICE=InService`，`STATUS=Healthy`，并且 `REPLICAS >= 1`。假设 `node-0`（`192.168.10.10`）托管主节点 `drc-mycluster-0-0`（对等从节点 `drc-mycluster-0-1`）和从节点 `drc-mycluster-2-1`。

### 步骤 2 — 切换主节点领导权到 `node-0` 以外 {#cluster-step-2}

如果 `node-0` 仅托管 `Slave` Pod，则跳到 [步骤 3](#cluster-step-3)。

:::warning 早于 5.1.1 的包版本
在 `crVersion < 5.1.1` 时，`preStop` 发送 `CLUSTER FAILOVER FORCE`，可能会丢失最近的写入；使用 **选项 B** 而不是删除主 Pod。
:::

- **选项 A（`crVersion >= 5.1.1`，`node-0` 仍未封锁）** — 仅删除主 Pod（保留其 PVC），以便 `preStop` 执行协调故障转移并在 `node-0` 上将其重新启动为 `Slave`：

  ```bash
  kubectl -n demo delete pod drc-mycluster-0-0
  until kubectl -n demo get pod drc-mycluster-0-0 >/dev/null 2>&1; do sleep 2; done
  kubectl -n demo wait pod/drc-mycluster-0-0 --for=condition=Ready --timeout=180s
  ```

- **选项 B（`crVersion < 5.1.1`，或 `node-0` 已被封锁）** — 从对等从节点 `drc-mycluster-0-1` 触发协调故障转移（如果启用了 TLS，请使用 [TLS 包装器](#prerequisites)）：

  ```bash
  kubectl -n demo exec drc-mycluster-0-1 -c redis -- \
    env REDISCLI_AUTH='<password>' redis-cli CLUSTER FAILOVER
  ```

确认 `drc-mycluster-0-0` 现在在 `Redis.status.clusterNodes` 中报告为 `Slave`（在 `node-0` 上有任何 Pod 为 `Master` 时不要继续）：

```bash
kubectl -n demo get redis mycluster \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.nodeName}{"\t"}{.slots}{"\n"}{end}'
```

### 步骤 3 — 将从节点 Pod 一次迁移一个离开 `node-0` {#cluster-step-3}

1. 封锁非目标节点（如果可调度，包括控制平面节点）并删除 `drc-mycluster-2-1` 的 PVC 和 Pod：

   ```bash
   kubectl cordon node-0 node-1 node-2
   kubectl -n demo delete pvc redis-data-drc-mycluster-2-1 --wait=false
   kubectl -n demo delete pod drc-mycluster-2-1
   ```

2. 一旦调度到 `node-3`，立即解锁 `node-1` 和 `node-2`（保持 `node-0` 被封锁）：

   ```bash
   for i in $(seq 1 30); do
     [ "$(kubectl -n demo get pod drc-mycluster-2-1 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] && break
     sleep 2
   done
   [ "$(kubectl -n demo get pod drc-mycluster-2-1 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] \
     && kubectl uncordon node-1 node-2 \
     || echo "仍在等待；检查 'kubectl -n demo describe pod drc-mycluster-2-1' 并解锁 node-1 和 node-2"
   ```

3. 等待 Pod 准备就绪，`Redis` `Ready` 状态（如果大 RDB 加载超过 180s，请重新运行 `kubectl wait`），以及复制同步：

   ```bash
   kubectl -n demo wait pod/drc-mycluster-2-1 --for=condition=Ready --timeout=180s
   until [ "$(kubectl -n demo get redis mycluster -o jsonpath='{.status.phase}')" = "Ready" ]; do sleep 5; done
   kubectl -n demo exec drc-mycluster-2-1 -c redis -- \
     env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
     grep -E '^(role|master_link_status|master_sync_in_progress):'
   ```

   需要 `role:slave`，`master_link_status:up`，和 `master_sync_in_progress:0`。

4. 重新检查 `Redis.status.clusterNodes` 以确认 `drc-mycluster-0-0` 仍为 `Slave`，然后对 `drc-mycluster-0-0` 运行子步骤 1–3（仅在 `node-0` 返回服务时才在最后解锁 `node-0`）。

### 步骤 4 — 验证 {#cluster-step-4}

```bash
kubectl -n demo get redis,distributedrediscluster mycluster
kubectl -n demo get redis mycluster \
  -o jsonpath='{range .status.clusterNodes[*]}{.podName}{"\t"}{.role}{"\t"}{.nodeName}{"\t"}{.slots}{"\n"}{end}'
kubectl -n demo get pvc -l redis.kun/name=mycluster \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'

# 可选协议检查
kubectl -n demo exec drc-mycluster-0-1 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli --cluster check 127.0.0.1:6379
```

## 迁移 Redis 哨兵实例 {#migrate-sentinel}

### 步骤 1 — 检查 CR 状态和 Pod 放置 {#sentinel-step-1}

```bash
kubectl -n demo get redis,redisfailover,redissentinel mysentinel
kubectl -n demo get redisfailover mysentinel \
  -o jsonpath='phase={.status.phase} ready={.status.instance.redis.ready}/{.status.instance.redis.size} master={.status.master.address} ({.status.master.status}){"\n"}'
kubectl -n demo get pod -l middleware.instance/name=mysentinel -L redis.middleware.alauda.io/role -o wide
kubectl -n demo get pvc -l middleware.instance/name=mysentinel \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

需要 `phase=Ready` 和 `master=... (ok)`。假设 `node-0` 托管 `rfr-mysentinel-0`（`ROLE=master`）和 `rfs-mysentinel-2`。

### 步骤 2 — 切换主节点领导权到 `node-0` 以外 {#sentinel-step-2}

如果 `node-0` 上的数据 Pod 已显示 `ROLE=slave`，则跳到 [步骤 3](#sentinel-step-3)。

:::warning 旧包或手动故障转移的写入丢失窗口
在 Redis `6.2+` 上的包 `crVersion >= 5.1.1` 会在 `preStop` 移交期间自动冻结写入。在 `crVersion < 5.1.1`、Redis `6.0` 或手动 `SENTINEL FAILOVER` 时，请提前停止应用写入（~10s 的旧主写入丢失窗口；切勿手动运行 `CLIENT PAUSE WRITE`，因为它会阻止哨兵降级）。
:::

- **当 `node-0` 未被封锁时** — 仅删除 `rfr-mysentinel-0`（保留其 PVC；`preStop` 需要 ~65s 来提升一个从节点并将 `rfr-mysentinel-0` 重新启动为 `slave`）：

  ```bash
  kubectl -n demo delete pod rfr-mysentinel-0
  until kubectl -n demo get pod rfr-mysentinel-0 >/dev/null 2>&1; do sleep 2; done
  kubectl -n demo wait pod/rfr-mysentinel-0 --for=condition=Ready --timeout=180s
  ```

- **如果 `node-0` 已被封锁或 `rfr-mysentinel-0` 仍为 `master` 的后备方案**（仅在 `spec.sentinel.passwordSecret` 未设置时省略 `REDISCLI_AUTH`）：

  ```bash
  kubectl -n demo exec rfs-mysentinel-0 -c sentinel -- \
    env REDISCLI_AUTH='<sentinel-password>' redis-cli -p 26379 SENTINEL FAILOVER mymaster
  ```

确认 `rfr-mysentinel-0` 显示为 `ROLE=slave`，并且 `RedisFailover.status.master` 指向新的主节点，然后再继续：

```bash
kubectl -n demo get redisfailover mysentinel -o jsonpath='master={.status.master.address} ({.status.master.status}){"\n"}'
kubectl -n demo get pod rfr-mysentinel-0 -L redis.middleware.alauda.io/role
```

### 步骤 3 — 移动从节点数据 Pod（`rfr-mysentinel-0`） {#sentinel-step-3}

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
  || echo "仍在等待；检查 'kubectl -n demo describe pod rfr-mysentinel-0' 并解锁 node-1 和 node-2"

kubectl -n demo wait pod/rfr-mysentinel-0 --for=condition=Ready --timeout=180s
until [ "$(kubectl -n demo get redisfailover mysentinel -o jsonpath='{.status.phase}')" = "Ready" ]; do sleep 5; done
kubectl -n demo exec rfr-mysentinel-0 -c redis -- \
  env REDISCLI_AUTH='<password>' redis-cli INFO replication | \
  grep -E '^(role|master_link_status|master_sync_in_progress):'
```

需要 `role:slave`，`master_link_status:up`，和 `master_sync_in_progress:0`。

### 步骤 4 — 移动哨兵 Pod（`rfs-mysentinel-2`） {#sentinel-step-4}

```bash
kubectl cordon node-1 node-2
kubectl -n demo delete pod rfs-mysentinel-2
for i in $(seq 1 30); do
  [ "$(kubectl -n demo get pod rfs-mysentinel-2 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] && break
  sleep 2
done
[ "$(kubectl -n demo get pod rfs-mysentinel-2 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ] \
  && kubectl uncordon node-1 node-2 \
  || echo "仍在等待；检查 'kubectl -n demo describe pod rfs-mysentinel-2' 并解锁 node-1 和 node-2"
kubectl -n demo wait pod/rfs-mysentinel-2 --for=condition=Ready --timeout=120s
```

如果 `node-0` 返回服务而不是被退役，则解锁 `node-0`。

### 步骤 5 — 验证 {#sentinel-step-5}

```bash
kubectl -n demo get redis,redisfailover,redissentinel mysentinel
kubectl -n demo get pod -l middleware.instance/name=mysentinel -L redis.middleware.alauda.io/role -o wide
kubectl -n demo get endpoints rfr-mysentinel-read-write rfr-mysentinel-read-only
kubectl -n demo get pvc -l middleware.instance/name=mysentinel \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

## 故障排除 {#troubleshooting}

- **CR 保持 `Initializing` / `Creating` / `Error`**：检查 `Redis.status.message`，`DistributedRedisCluster.status.reason`，或 `RedisFailover.status.message` 以获取确切的阻塞原因（`pods ... unschedulable`，`replica ... master link is not up`，`not all nodes monitored`）。
- **重新创建的 Pod 保持 `Pending`**：检查 `kubectl -n demo describe pod <pod>` 以查看 `node-3` 上的 TopoLVM 容量不足，`nodeSelector`/`tolerations` 不匹配，或硬性反亲和性冲突。如果您中止迁移，请解锁 `node-1` 和 `node-2`。
- **在大型数据集上 RDB 重新同步重复掉线**：在 `Redis.spec.customConfig` 中提高 `client-output-buffer-limit`；请参见 [解决主从同步失败](./How_to_Resolve_Master_Replica_Sync_Failure.md)。
- **集群：在 Pod IP 更改后 `CLUSTER NODES` 中出现 `fail` 条目**：首先将 `fail` ID 与 `Redis.status.clusterNodes[].id`（以及运行中的 Pod 上的 `CLUSTER MYID`）进行比较；绝不要 `CLUSTER FORGET` 由活动 Pod 拥有的 ID。对于真正孤立的 ID，请参见 [清理无效的 Redis 集群节点](./How_to_Cleanup_Invalid_Cluster_Nodes.md)。
- **哨兵：`SENTINEL FAILOVER` 返回 `INPROG` 或 `NOGOODSLAVE`**：等待正在进行的故障转移更新 `RedisFailover.status.master`，或检查每个从节点的 `INFO replication`，如果没有在线/符合条件的从节点。
- **哨兵：在 Pod IP 更改后 `INFO sentinel` 显示 `slaves=3`**：一旦 `RedisFailover` 为 `Ready`，在每个哨兵 Pod 上运行 `SENTINEL RESET mymaster` 以清除过时的 `s_down` 从节点 IP。
