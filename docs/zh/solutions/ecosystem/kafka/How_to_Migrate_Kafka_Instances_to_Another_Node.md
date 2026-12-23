---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - 4.x
id: KB261200034
sourceSHA: 49478c51003c5d74d76529b05f6f97a1555fd993f09399f078ca22fe2179b665
---

# 如何将 Kafka 实例迁移到另一个节点

:::info 适用版本
Alauda 数据服务流 E1 v4.1–v4.4 (`strimzi-kafka-operator` v4.1–v4.4; Kafka 3.8、4.1 和 4.2 在 KRaft 模式下) 在 ACP 4.1–4.5 上，使用动态配置的节点本地存储 (TopoLVM)。对于静态 `local` 卷，请参见 [在节点本地磁盘上部署 Kafka，使用预绑定的持久卷](./Deploy_Kafka_with_Local_HostPath_Storage.md)。
:::

## 问题 {#background}

节点本地 TopoLVM PVC 将每个 Kafka 代理和 KRaft 控制器 Pod 绑定到其卷创建的节点，当该节点被隔离时，驱逐的 Pod 将处于 `Pending` 状态。

请勿手动删除动态卷上的 PVC 和 Pod。使用 `strimzi.io/delete-pod-and-pvc="true"` 注释目标 Pod，以便 `strimzi-cluster-operator` 在合适的节点上替换 Pod 和 PVC，并从对等体复制分区或 KRaft 元数据，然后通过 `RdsKafka`、`RdsTopic` 和 `kafka-apiserver` 验证收敛。

:::danger 首先检查复制和法定人数
`strimzi.io/delete-pod-and-pvc="true"` 会立即删除 Pod 和 PVC，而不检查 ISR 或 KRaft 法定人数。任何在该代理上具有 `ReplicationFactor: 1` 的主题（包括 `__consumer_offsets` 或 `__transaction_state`）将永久丢失数据。
:::

## 先决条件 {#prerequisites}

以下示例将 `node-0` 的实例迁移到备用节点 `node-3`，以便在命名空间 `demo` 中迁移 `RdsKafka` 实例 `mykafka`（3 个代理，3 个专用控制器，`node-1` 和 `node-2` 保持服务状态）。

1. **检查 `node-3` 的 TopoLVM 容量和 `RdsKafka` 调度规则**：

   ```bash
   kubectl get nodes -o custom-columns='NODE:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOPOLVM_FREE:.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default'
   kubectl -n demo get kafkanodepool -l strimzi.io/cluster=mykafka -o yaml | grep -A 16 'affinity:'
   ```

   - 默认的硬性 `podAntiAffinity` 允许每个主机一个代理和一个控制器，因此需要备用节点 `node-3`（在没有备用节点的非生产集群中，首先在 `RdsKafka` 的 `spec.kafka.template.pod.affinity` 和 `spec.controller.template.pod.affinity` 上设置 `preferredDuringSchedulingIgnoredDuringExecution`，这将滚动集群）。
   - 如果配置了 `nodeAffinity` 或 `tolerations`，请通过 **Web 控制台 > 操作 > 更新调度配置**（或在 `RdsKafka` 上，切勿直接在 `Kafka`/`KafkaNodePool` 上）扩展它们以包括 `node-3`，同时保持 `node-0` 匹配，直到迁移完成。

2. **检查 `RdsKafka`、Pod/PVC 放置、主题 ISR 和 KRaft 法定人数**：

   ```bash
   kubectl -n demo get rdskafka mykafka \
     -o custom-columns='NAME:.metadata.name,PHASE:.status.phase,CLUSTER_ID:.status.clusterId,REASON:.status.reason'
   kubectl -n demo get kafkanodepool -l strimzi.io/cluster=mykafka \
     -o custom-columns='POOL:.metadata.name,ROLES:.status.roles,NODE_IDS:.status.nodeIds'
   kubectl -n demo get pod -l strimzi.io/cluster=mykafka -o wide
   kubectl -n demo get pvc -l strimzi.io/cluster=mykafka \
     -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
   kubectl -n demo get rdstopic -l middleware.alauda.io/cluster=mykafka \
     -o custom-columns='NAME:.metadata.name,TOPIC:.spec.topicName,PARTITIONS:.spec.partitions,REPLICAS:.spec.replicas,PHASE:.status.phase'
   ```

   需要 `RdsKafka` 的 `PHASE=Active`。假设 `node-0` 托管 `mykafka-broker-c4e8a1-2`（ID `2`）和 `mykafka-controller-c4e8a1-4`（ID `4`）。

   通过 `kafka-apiserver` 验证每个主题的 `RF >= 2` 和 `0` 的未复制/离线分区（**Streaming E1 `v4.4+`**）：

   ```bash
   (
     set -euo pipefail
     TOPICS_JSON=$(kubectl get --raw "/apis/kafka.middleware.alauda.io/v1alpha1/namespaces/demo/rdskafkas/mykafka/topics")
     printf '%s\n' "$TOPICS_JSON" | jq -r '.items[] | "\(.name)\tRF=\(.replicationFactor)\tpartitions=\(.partitions)"'
     BAD=0
     for t in $(printf '%s\n' "$TOPICS_JSON" | jq -r '.items[].name'); do
       OUT=$(kubectl get --raw "/apis/kafka.middleware.alauda.io/v1alpha1/namespaces/demo/rdskafkas/mykafka/topics/$t" | \
         jq -r --arg t "$t" '.partitions[] | select((.inSyncReplicas | length) < (.replicas | length) or ((.offlineReplicas // []) | length) > 0) | "\($t) p\(.partition): replicas=\(.replicas) isr=\(.inSyncReplicas)"')
       if [ -n "$OUT" ]; then printf '%s\n' "$OUT"; BAD=1; fi
     done
     [ "$BAD" -eq 0 ] && echo "ISR 检查通过"
   )
   ```

   *(在 Streaming E1 `v4.1`–`v4.3` 上，在代理 Pod 内运行 `/opt/kafka/bin/kafka-topics.sh --bootstrap-server mykafka-kafka-bootstrap:9092 --describe` 来检查 `ReplicationFactor: 1` 和 `--under-replicated-partitions`；如果 `plain` 被禁用或需要身份验证，请使用 `:9093` 和 `--command-config`。如果任何主题在代理 `2` 上具有 `RF=1`，请通过 **主题管理 > 管理分区** 列出所有分区，移动非内部主题，或在继续之前使用 `kafka-reassign-partitions.sh` 提高 `RF` / 移动内部主题。)*

   确认每个 KRaft 投票者（`Leader` 和 `Follower`）报告 `Lag` 为 `0`，并记录活动的 `Leader` `NodeId`：

   ```bash
   kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
     /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
     describe --replication
   ```

## 操作步骤 {#procedure}

一次迁移 **一个 Pod**。

### 步骤 1 — 隔离 `node-0` {#step-1-cordon}

```bash
kubectl cordon node-0
```

*(如果存在多个备用节点，并且您希望 Pod 严格在 `node-3` 上，请同时隔离其他备用节点。)*

### 步骤 2 — 迁移代理 Pod (`mykafka-broker-c4e8a1-2`) {#step-2-migrate-broker}

记录当前 PVC UID，注释 Pod，触发立即协调，并等待在 `node-3` 上替换的 PVC 和 Pod：

```bash
PVC=data-mykafka-broker-c4e8a1-2
OLD_UID=$(kubectl -n demo get pvc "$PVC" -o jsonpath='{.metadata.uid}')
test -n "$OLD_UID" && \
  kubectl -n demo annotate pod mykafka-broker-c4e8a1-2 strimzi.io/delete-pod-and-pvc="true" --overwrite && \
  kubectl -n demo annotate kafka mykafka strimzi.io/reconcile-ts="$(date +%s)" --overwrite

until NEW_UID=$(kubectl -n demo get pvc "$PVC" -o jsonpath='{.metadata.uid}' 2>/dev/null) \
  && [ -n "$OLD_UID" ] && [ -n "$NEW_UID" ] && [ "$NEW_UID" != "$OLD_UID" ]; do sleep 5; done
until [ "$(kubectl -n demo get pod mykafka-broker-c4e8a1-2 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ]; do sleep 5; done
kubectl -n demo wait pod/mykafka-broker-c4e8a1-2 --for=condition=Ready --timeout=300s
kubectl -n demo get rdskafka mykafka
```

重新运行 [先决条件](#prerequisites) 中的 ISR 检查（或在 `v4.1`–`v4.3` 上运行 `kafka-topics.sh --describe --under-replicated-partitions`），并等待 `0` 个分区未复制后再移动下一个 Pod。

### 步骤 3 — 迁移 KRaft 控制器 Pod (`mykafka-controller-c4e8a1-4`) {#step-3-migrate-controller}

如果迁移多个控制器，请在活动 `Leader` 之前移动 `Follower`（在组合的 `controller+broker` 池中，每个 Pod 后检查 ISR 和法定人数延迟）：

```bash
PVC=data-mykafka-controller-c4e8a1-4
OLD_UID=$(kubectl -n demo get pvc "$PVC" -o jsonpath='{.metadata.uid}')
test -n "$OLD_UID" && \
  kubectl -n demo annotate pod mykafka-controller-c4e8a1-4 strimzi.io/delete-pod-and-pvc="true" --overwrite && \
  kubectl -n demo annotate kafka mykafka strimzi.io/reconcile-ts="$(date +%s)" --overwrite

until NEW_UID=$(kubectl -n demo get pvc "$PVC" -o jsonpath='{.metadata.uid}' 2>/dev/null) \
  && [ -n "$OLD_UID" ] && [ -n "$NEW_UID" ] && [ "$NEW_UID" != "$OLD_UID" ]; do sleep 5; done
until [ "$(kubectl -n demo get pod mykafka-controller-c4e8a1-4 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ]; do sleep 5; done
kubectl -n demo wait pod/mykafka-controller-c4e8a1-4 --for=condition=Ready --timeout=300s

kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
  /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
  describe --replication
```

确认所有三个投票者报告 `Lag` 为 `0`。

### 步骤 4 — 移动无状态 Pods、重新平衡领导者并验证 {#step-4-verify}

删除仍在 `node-0` 上的任何无状态 `Deployment` Pods (`mykafka-entity-operator-*`、`mykafka-kafka-exporter-*`)，移除临时注释，并重新平衡首选分区领导者（如果启用了内部身份验证，请在 Kafka 4.2 上传递 `--command-config`，或在 Kafka 3.8/4.1 上传递 `--admin.config`）：

```bash
kubectl -n demo delete pod \
  -l 'strimzi.io/cluster=mykafka,strimzi.io/component-type in (entity-operator,kafka-exporter)' \
  --field-selector spec.nodeName=node-0
kubectl -n demo annotate kafka mykafka strimzi.io/reconcile-ts-
kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
  /opt/kafka/bin/kafka-leader-election.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
  --election-type PREFERRED --all-topic-partitions
```

确认 `RdsKafka` 和 `RdsTopic` 为 `Active`，并且 `node-0` 上没有 Pods 或 PVC：

```bash
kubectl -n demo get rdskafka mykafka
kubectl -n demo get rdskafka mykafka -o jsonpath='{range .status.nodes[*]}{.pod}{"\t"}{.nodeName}{"\t"}{.ipAddress}{"\n"}{end}'
kubectl -n demo get pod -l strimzi.io/cluster=mykafka -o wide
kubectl -n demo get pvc -l strimzi.io/cluster=mykafka \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n demo get rdstopic -l middleware.alauda.io/cluster=mykafka
```

## 故障排除 {#troubleshooting}

- **`RdsKafka` 保持 `Updating` 或 `Failed`**：检查 `RdsKafka.status.reason`、`RdsKafka.status.conditions` 和 `RdsKafka` 警告事件（`kubectl -n demo get events --field-selector involvedObject.kind=RdsKafka,involvedObject.name=mykafka`）。
- **重新创建的 Pod 保持 `Pending`**：检查 `kubectl -n demo describe pod <pod>` 中的 `podAntiAffinity` 冲突、`nodeAffinity`/`tolerations` 不匹配（在 `RdsKafka` 上更新），或 `node-3` 上的 TopoLVM 容量不足。
- **节点移动后代理滚动一次**：当 `spec.kafka.listeners.external` 使用 `type: nodeport` 且 `tls: true` 和 `autoConfigAlternativeNames: true` 时，这是预期的，因为 `kafka-manager` 使用新工作节点 IP 更新代理证书 SAN。
- **遗留 ZooKeeper 实例 (`spec.mode: Zookeeper`)**：仅在 Streaming E1 `v4.0`–`v4.1` 上受支持（ACP `4.0`–`4.2`；在 `v4.2+` 中未协调）。在领导者之前对 ZooKeeper 的跟随者应用 `strimzi.io/delete-pod-and-pvc="true"`，然后一次对代理进行处理。
