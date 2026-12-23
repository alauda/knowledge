---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - 4.x
id: KB261200034
---

# How to Migrate Kafka Instances to Another Node

:::info Applicable Versions
Alauda Data Services Streaming E1 v4.1–v4.4 (`strimzi-kafka-operator` v4.1–v4.4; Kafka 3.8, 4.1, and 4.2 in KRaft mode) on ACP 4.1–4.5, using dynamically provisioned node-local storage (TopoLVM). For static `local` volumes, see [Deploy Kafka on Node-Local Disks with Pre-Bound PersistentVolumes](./Deploy_Kafka_with_Local_HostPath_Storage.md).
:::

## Issue {#background}

Node-local TopoLVM PVCs bind each Kafka broker and KRaft controller pod to the node where its volume was created, leaving evicted pods `Pending` when that node is cordoned.

Do not delete PVCs and pods manually on dynamic volumes. Annotate the target pod with `strimzi.io/delete-pod-and-pvc="true"` so `strimzi-cluster-operator` replaces the pod and PVC on an eligible node and replicates partitions or KRaft metadata back from peers, then verify convergence through `RdsKafka`, `RdsTopic`, and `kafka-apiserver`.

:::danger Check replication and quorum first
`strimzi.io/delete-pod-and-pvc="true"` deletes the pod and PVC immediately without checking ISR or KRaft quorum. Any topic (including `__consumer_offsets` or `__transaction_state`) with `ReplicationFactor: 1` on that broker loses data permanently.
:::

## Prerequisites {#prerequisites}

Examples below evacuate `node-0` onto a spare node `node-3` for `RdsKafka` instance `mykafka` in namespace `demo` (3 brokers, 3 dedicated controllers, `node-1` and `node-2` remaining in service).

1. **Check `node-3` TopoLVM capacity and `RdsKafka` scheduling rules**:

   ```bash
   kubectl get nodes -o custom-columns='NODE:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOPOLVM_FREE:.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default'
   kubectl -n demo get kafkanodepool -l strimzi.io/cluster=mykafka -o yaml | grep -A 16 'affinity:'
   ```

   - Default hard `podAntiAffinity` allows one broker and one controller per host, so a spare node `node-3` is required (in non-production clusters without a spare node, set `preferredDuringSchedulingIgnoredDuringExecution` on `RdsKafka` `spec.kafka.template.pod.affinity` and `spec.controller.template.pod.affinity` first, which rolls the cluster).
   - If `nodeAffinity` or `tolerations` are configured, widen them via **Web Console > Actions > Update Scheduling Configuration** (or on `RdsKafka`, never directly on `Kafka`/`KafkaNodePool`) to include `node-3` while keeping `node-0` matched until migration finishes.

2. **Check `RdsKafka`, pod/PVC placement, topic ISR, and KRaft quorum**:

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

   Require `RdsKafka` `PHASE=Active`. Suppose `node-0` hosts `mykafka-broker-c4e8a1-2` (ID `2`) and `mykafka-controller-c4e8a1-4` (ID `4`).

   Verify every topic has `RF >= 2` and `0` under-replicated/offline partitions via `kafka-apiserver` (**Streaming E1 `v4.4+`**):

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
     [ "$BAD" -eq 0 ] && echo "ISR check passed"
   )
   ```

   *(On Streaming E1 `v4.1`–`v4.3`, run `/opt/kafka/bin/kafka-topics.sh --bootstrap-server mykafka-kafka-bootstrap:9092 --describe` inside a broker pod to check for `ReplicationFactor: 1` and `--under-replicated-partitions`; use `:9093` and `--command-config` if `plain` is disabled or authenticated. If any topic has `RF=1` on broker `2`, move non-internal topics via **Topic Management > Manage Partition** listing all partitions, or raise `RF` / move internal topics with `kafka-reassign-partitions.sh` before continuing.)*

   Confirm every KRaft voter (`Leader` and `Follower`s) reports `Lag` `0` and note the active `Leader` `NodeId`:

   ```bash
   kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
     /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
     describe --replication
   ```

## Procedure {#procedure}

Migrate **one pod at a time**.

### Step 1 — Cordon `node-0` {#step-1-cordon}

```bash
kubectl cordon node-0
```

*(If multiple spare nodes exist and you want pods strictly on `node-3`, cordon the other spare nodes as well.)*

### Step 2 — Migrate the broker pod (`mykafka-broker-c4e8a1-2`) {#step-2-migrate-broker}

Record the current PVC UID, annotate the pod, trigger immediate reconciliation, and wait for the replacement PVC and pod on `node-3`:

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

Re-run the ISR check from [Prerequisites](#prerequisites) (or `kafka-topics.sh --describe --under-replicated-partitions` on `v4.1`–`v4.3`) and wait until `0` partitions are under-replicated before moving the next pod.

### Step 3 — Migrate the KRaft controller pod (`mykafka-controller-c4e8a1-4`) {#step-3-migrate-controller}

If migrating multiple controllers, move `Follower`s before the active `Leader` (in combined `controller+broker` pools, check both ISR and quorum lag after each pod):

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

Confirm all three voters report `Lag` `0`.

### Step 4 — Move stateless pods, rebalance leaders, and verify {#step-4-verify}

Delete any stateless `Deployment` pods (`mykafka-entity-operator-*`, `mykafka-kafka-exporter-*`) still on `node-0`, remove the temporary annotation, and rebalance preferred partition leaders (pass `--command-config` on Kafka 4.2 or `--admin.config` on Kafka 3.8/4.1 if internal auth is enabled):

```bash
kubectl -n demo delete pod \
  -l 'strimzi.io/cluster=mykafka,strimzi.io/component-type in (entity-operator,kafka-exporter)' \
  --field-selector spec.nodeName=node-0
kubectl -n demo annotate kafka mykafka strimzi.io/reconcile-ts-
kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
  /opt/kafka/bin/kafka-leader-election.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
  --election-type PREFERRED --all-topic-partitions
```

Confirm `RdsKafka` and `RdsTopic` are `Active` and no pods or PVCs remain on `node-0`:

```bash
kubectl -n demo get rdskafka mykafka
kubectl -n demo get rdskafka mykafka -o jsonpath='{range .status.nodes[*]}{.pod}{"\t"}{.nodeName}{"\t"}{.ipAddress}{"\n"}{end}'
kubectl -n demo get pod -l strimzi.io/cluster=mykafka -o wide
kubectl -n demo get pvc -l strimzi.io/cluster=mykafka \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n demo get rdstopic -l middleware.alauda.io/cluster=mykafka
```

## Troubleshooting {#troubleshooting}

- **`RdsKafka` stays `Updating` or `Failed`**: Check `RdsKafka.status.reason`, `RdsKafka.status.conditions`, and `RdsKafka` Warning Events (`kubectl -n demo get events --field-selector involvedObject.kind=RdsKafka,involvedObject.name=mykafka`).
- **Recreated pod stays `Pending`**: Check `kubectl -n demo describe pod <pod>` for `podAntiAffinity` conflicts, `nodeAffinity`/`tolerations` mismatch (update on `RdsKafka`), or insufficient TopoLVM capacity on `node-3`.
- **Brokers roll once after a node move**: Expected when `spec.kafka.listeners.external` uses `type: nodeport` with `tls: true` and `autoConfigAlternativeNames: true`, as `kafka-manager` updates broker certificate SANs with the new worker node IP.
- **Legacy ZooKeeper instances (`spec.mode: Zookeeper`)**: Supported only on Streaming E1 `v4.0`–`v4.1` (ACP `4.0`–`4.2`; not reconciled in `v4.2+`). Apply `strimzi.io/delete-pod-and-pvc="true"` to ZooKeeper followers before the leader, then to brokers one at a time.
