---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - 4.x
---

# How to Migrate Kafka Instances to Another Node

:::info Applicable Versions
Alauda Data Services Streaming E1 v4.1–v4.4 (formerly Alauda Streaming Service for Kafka; `strimzi-kafka-operator` v4.1–v4.4, covering Kafka 3.8, 4.1, and 4.2 in KRaft mode) on ACP 4.1–4.5, using dynamically provisioned node-local storage such as TopoLVM. Streaming E1 v4.0 did not support KRaft; see [Limitations and Notes](#limitations-and-notes) for legacy ZooKeeper clusters.

For static pre-bound `local` volumes (`kubernetes.io/no-provisioner`), see [Deploy Kafka on Node-Local Disks with Pre-Bound PersistentVolumes](./Deploy_Kafka_with_Local_HostPath_Storage.md).
:::

## Background {#background}

A TopoLVM volume cannot follow a pod to another node. Draining a worker node evicts any Kafka pod on it, and the replacement pod stays `Pending` behind the cordon because its PersistentVolumeClaim (PVC) is still bound to the volume on the cordoned node.

### CRD Hierarchy and Operator Capabilities {#crd-and-operator-role}

Alauda Data Services Streaming E1 manages KRaft instances through a two-layer control plane inside the `strimzi-cluster-operator` Deployment:

- **`RdsKafka` and `RdsTopic` (`middleware.alauda.io/v1`)**: Reconciled by **`kafka-manager`** into underlying Strimzi `Kafka`, `KafkaNodePool`, and `KafkaTopic` (`kafka.strimzi.io/v1beta2`) resources. `RdsKafka.status` aggregates operational `phase` (`Active`, `Updating`, `Failed`), `reason`, Strimzi `conditions`, KRaft `clusterId`, `pvcMatchLabels`, and broker placement in `nodes[]` (broker pod name, worker node, and IP). Always make persistent spec changes (such as scheduling tolerations or node affinity) on `RdsKafka` rather than editing `Kafka` or `KafkaNodePool` directly, which `kafka-manager` overwrites.
- **`kafka-apiserver` (`kafka.middleware.alauda.io/v1alpha1`, Streaming E1 `v4.4+`)**: Serves broker-connected subresources on `RdsKafka` (`/topics`, `/topics/<topic>`, `/topics/<topic>/reassignments`, `/consumergroups`) over the internal mTLS replication listener (`:9091`). You can audit topic replication factors, verify partition in-sync replicas (ISR), reassign single-replica partitions, and check consumer group lag through `kubectl` or the Web Console without assembling SASL/TLS client property files.
- **Strimzi pod-and-PVC replacement (`strimzi-cluster-operator`)**: Broker and KRaft controller pods are managed by `StrimziPodSet`, while PVCs are reconciled by `strimzi-cluster-operator`. For dynamically provisioned volumes, do not delete PVCs and pods manually (`StrimziPodSet` recreates a deleted pod immediately, whereas `strimzi-cluster-operator` creates missing PVCs only on reconciliation). Instead, annotate the target pod with `strimzi.io/delete-pod-and-pvc="true"`: on reconciliation, `strimzi-cluster-operator` deletes the pod and its PVC (even when `deleteClaim: false` is set on `RdsKafka.spec.storage` or `spec.controller.storage`), creates a fresh PVC on an eligible node, and starts a replacement pod that formats an empty log directory with `RdsKafka.status.clusterId` and replicates partitions or KRaft metadata back from its peers.

:::danger The annotation skips replication and quorum checks
`strimzi-cluster-operator` runs `ManualPodCleaner` **before** rolling-update health checks: it deletes the annotated pod and PVC unconditionally without verifying partition ISR or KRaft quorum. Wiping a broker's PVC also destroys every replica on that disk; any topic (including `__consumer_offsets` or `__transaction_state`) with `ReplicationFactor: 1` on that broker loses data permanently. Complete every check in [Prerequisites](#prerequisites) before annotating a pod.
:::

## Prerequisites {#prerequisites}

The examples below evacuate `node-0` onto a replacement worker node `node-3` for `RdsKafka` instance `mykafka` in namespace `demo` (3 brokers in `KafkaNodePool` `broker-c4e8a1`, 3 dedicated controllers in `controller-c4e8a1`, with `node-1` and `node-2` remaining in service).

### Target node capacity and `RdsKafka` scheduling rules {#check-scheduling}

1. **TopoLVM free capacity**: Confirm `node-3` is `Ready` and has enough free TopoLVM capacity (reported in bytes; replace `00default` if your StorageClass uses a non-default `topolvm.cybozu.com/device-class`) for the broker and controller PVCs being moved:

   ```bash
   kubectl get nodes -o custom-columns='NODE:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOPOLVM_FREE:.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default'
   ```

2. **Pod anti-affinity and node selection on `RdsKafka`**: By default, `kafka-manager` injects hard pod anti-affinity (`requiredDuringSchedulingIgnoredDuringExecution` on `kubernetes.io/hostname`) within the broker pool (`strimzi.io/broker-role: "true"`) and separately within the controller pool (`strimzi.io/controller-role: "true"`):

   ```bash
   kubectl -n demo get kafkanodepool -l strimzi.io/cluster=mykafka -o yaml | grep -A 16 'affinity:'
   ```

   In a 3-broker, 3-controller cluster running across `node-0`, `node-1`, and `node-2`, no pod from `node-0` can schedule onto `node-1` or `node-2` without violating that rule, so `node-3` is required. If `mykafka` also restricts placement with `nodeAffinity` or `tolerations`, widen them via **Web Console > Actions > Update Scheduling Configuration** (or across `spec.kafka.template.pod`, `spec.controller.template.pod`, `spec.entityOperator.template.pod`, and `spec.kafkaExporter.template.pod` on `RdsKafka`) so `node-3` is eligible **while still matching `node-0`, `node-1`, and `node-2`** until `node-0` is evacuated. (If the instance carries a pending manual upgrade annotation `middleware.upgrade.crVersion`, editing `RdsKafka.spec` also applies that bundle upgrade.)

:::note Non-production clusters without a spare node
If no fourth node is available, override `spec.kafka.template.pod.affinity` and `spec.controller.template.pod.affinity` on `RdsKafka` to use `preferredDuringSchedulingIgnoredDuringExecution` first. Doing so triggers a rolling restart of the cluster and removes single-node fault isolation.
:::

### Instance topology, topic replication, and KRaft quorum {#check-topology-and-health}

Verify instance health, pod placement, topic replication, and KRaft quorum before moving any pod:

1. **Check `RdsKafka` status, broker and controller pod placement, `KafkaNodePool` IDs, and PVCs**:

   `RdsKafka.status.nodes` lists broker pod placement; pair it with `kubectl get pod -l strimzi.io/cluster=mykafka -o wide` so dedicated KRaft controller, `entity-operator`, and `kafka-exporter` pods on `node-0` are visible as well:

   ```bash
   kubectl -n demo get rdskafka mykafka \
     -o custom-columns='NAME:.metadata.name,PHASE:.status.phase,CLUSTER_ID:.status.clusterId,REASON:.status.reason'
   kubectl -n demo get rdskafka mykafka \
     -o jsonpath='{range .status.nodes[*]}{.pod}{"\t"}{.nodeName}{"\t"}{.ipAddress}{"\n"}{end}'
   kubectl -n demo get kafkanodepool -l strimzi.io/cluster=mykafka \
     -o custom-columns='POOL:.metadata.name,ROLES:.status.roles,NODE_IDS:.status.nodeIds'
   kubectl -n demo get pod -l strimzi.io/cluster=mykafka -o wide
   kubectl -n demo get pvc -l strimzi.io/cluster=mykafka \
     -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
   ```

   Confirm `PHASE` is `Active`. In the steps below, `node-0` hosts broker `mykafka-broker-c4e8a1-2` (Kafka node ID `2`) and controller `mykafka-controller-c4e8a1-4` (Kafka node ID `4`).

2. **Check topic replication factor (`RF >= 2`) and full ISR via `RdsTopic` and `kafka-apiserver`**:

   Inspect declared `RdsTopic` resources first:

   ```bash
   kubectl -n demo get rdstopic -l middleware.alauda.io/cluster=mykafka \
     -o custom-columns='NAME:.metadata.name,TOPIC:.spec.topicName,PARTITIONS:.spec.partitions,REPLICAS:.spec.replicas,PHASE:.status.phase'
   ```

   On **Streaming E1 `v4.4+`**, query `kafka-apiserver` (or open **Web Console > Topic Management**) to audit **every** topic in Kafka metadata, including internal topics (`__consumer_offsets`, `__transaction_state`) and any unmanaged client-created topics, and confirm zero partitions are under-replicated or offline:

   ```bash
   # 1. Print every topic and verify RF >= 2 across the list
   (
     set -euo pipefail
     TOPICS_JSON=$(kubectl get --raw "/apis/kafka.middleware.alauda.io/v1alpha1/namespaces/demo/rdskafkas/mykafka/topics")
     printf '%s\n' "$TOPICS_JSON" | jq -r '.items[] | "\(.name)\tRF=\(.replicationFactor)\tpartitions=\(.partitions)\tinternal=\(.internal // false)\trdsTopic=\(.managedBy.rdsTopic // "-")"'

     # 2. Check every topic for under-replicated or offline partitions (must end with "ISR check passed")
     BAD=0
     for t in $(printf '%s\n' "$TOPICS_JSON" | jq -r '.items[].name'); do
       OUT=$(kubectl get --raw "/apis/kafka.middleware.alauda.io/v1alpha1/namespaces/demo/rdskafkas/mykafka/topics/$t" | \
         jq -r --arg t "$t" '.partitions[] | select((.inSyncReplicas | length) < (.replicas | length) or ((.offlineReplicas // []) | length) > 0) | "\($t) p\(.partition): replicas=\(.replicas) isr=\(.inSyncReplicas)"')
       if [ -n "$OUT" ]; then printf '%s\n' "$OUT"; BAD=1; fi
     done
     [ "$BAD" -eq 0 ] && echo "ISR check passed: 0 under-replicated or offline partitions"
   )
   ```

   If any topic shows `RF=1` with partitions on broker ID `2`:
   - **Non-internal topics (relocate without changing `RF`)**: Reassign all partitions of that topic onto surviving broker IDs (`0` or `1`) via **Web Console > Topic Management > Manage Partition** or by posting a `PartitionReassignment` to `/apis/kafka.middleware.alauda.io/v1alpha1/namespaces/demo/rdskafkas/mykafka/topics/<topic>/reassignments` (the request body's `spec.partitions` list must include **every** partition of the topic, keeping 1 replica per partition).
   - **Raising `RF` from `1` to `3`, or reassigning internal topics (`__consumer_offsets`, `__transaction_state`)**: `kafka-apiserver` does not modify internal topics or change a topic's replication factor. Run `/opt/kafka/bin/kafka-reassign-partitions.sh --bootstrap-server ... --reassignment-json-file /tmp/reassign.json --execute` (assigning `[0,1,2]` to each partition, then `--verify`) inside a broker pod before migrating; if the topic is managed by an `RdsTopic` or `KafkaTopic`, recreate or align the topic CR so its declared `spec.replicas` matches.

   On **Streaming E1 `v4.1`–`v4.3`** (or without `jq`), run the equivalent supplementary check with `kafka-topics.sh` inside a healthy broker pod (use `<instance>-kafka-bootstrap:9093` and `--command-config <client.properties>` if `spec.kafka.listeners.plain` is not enabled or authentication/authorization is required; see [Access a Kafka Cluster with Username and Password](./How_to_Access_Kafka_with_Username_and_Password.md)):

   ```bash
   kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
     /opt/kafka/bin/kafka-topics.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
     --describe | grep 'ReplicationFactor: 1\b' || true

   kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
     /opt/kafka/bin/kafka-topics.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
     --describe --under-replicated-partitions
   ```

   Also check `min.insync.replicas` in `RdsKafka.spec.config` / `RdsTopic.spec.config`: with `ReplicationFactor: 3` and `min.insync.replicas: 2`, one broker can rebuild without blocking `acks=all` producers; with `ReplicationFactor: 2` and `min.insync.replicas: 2`, `acks=all` writes pause until the migrated broker catches up.

3. **Check KRaft controller voter roles and Raft lag**:

   Confirm active KRaft controller count and Raft replication lag on the **Alauda Data Services Streaming E1 KRaft** monitoring dashboard (`v4.4+`), and run `kafka-metadata-quorum.sh` to identify which controller `NodeId` is the active `Leader` and verify every voter (`Leader` and `Follower`s) reports `Lag` `0`:

   ```bash
   kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
     /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
     describe --replication
   ```

   Sample quorum output (Kafka 4.1+; Kafka 3.8 omits the `DirectoryId` column):

   ```text
   NodeId  DirectoryId             LogEndOffset  Lag  LastFetchTimestamp  LastCaughtUpTimestamp  Status
   3       AAAAAAAAAAAAAAAAAAAAAA  5610          0    1797834318531       1797834318531          Leader
   4       AAAAAAAAAAAAAAAAAAAAAA  5610          0    1797834318315       1797834318315          Follower
   5       AAAAAAAAAAAAAAAAAAAAAA  5610          0    1797834318317       1797834318317          Follower
   0       V5Q6d2nPJsx2pXsobOT3jg  5610          0    1797834318314       1797834318314          Observer
   1       EO-P-ffAmRZDzFBJQvAeng  5610          0    1797834318315       1797834318315          Observer
   2       YjkrKyPO9_HsOn9odCNt8Q  5610          0    1797834318314       1797834318314          Observer
   ```

## Procedure {#procedure}

Migrate **one pod at a time**. Never annotate two brokers or two controllers at once.

### Step 1 — Cordon the source node {#step-1-cordon}

Cordon `node-0` so recreated pods cannot land back on it (if your cluster has multiple spare nodes and you want pods strictly on `node-3`, cordon the other spare nodes as well; `node-1` and `node-2` are already excluded by hard pod anti-affinity):

```bash
kubectl cordon node-0
```

### Step 2 — Migrate the broker pod (`mykafka-broker-c4e8a1-2`) {#step-2-migrate-broker}

Record and verify the current PVC UID before annotating: right after you add the annotation, the old pod is still `Ready`, and during replacement `strimzi-cluster-operator` creates the new PVC several steps before creating the new pod (so calling `kubectl wait` before the new pod exists can fail immediately with `NotFound`). `strimzi-cluster-operator` reconciles on a 2-minute timer by default; updating an annotation on the `Kafka` resource triggers watch reconciliation immediately:

```bash
PVC=data-mykafka-broker-c4e8a1-2
OLD_UID=$(kubectl -n demo get pvc "$PVC" -o jsonpath='{.metadata.uid}')
test -n "$OLD_UID" && \
  kubectl -n demo annotate pod mykafka-broker-c4e8a1-2 strimzi.io/delete-pod-and-pvc="true" --overwrite && \
  kubectl -n demo annotate kafka mykafka strimzi.io/reconcile-ts="$(date +%s)" --overwrite

until NEW_UID=$(kubectl -n demo get pvc "$PVC" -o jsonpath='{.metadata.uid}' 2>/dev/null) \
  && [ -n "$OLD_UID" ] && [ -n "$NEW_UID" ] && [ "$NEW_UID" != "$OLD_UID" ]; do
  sleep 5
done
```

Wait for the recreated broker pod to bind to `node-3` and reach `Ready`, then confirm `RdsKafka` returns to `PHASE=Active` with `mykafka-broker-c4e8a1-2` recorded on `node-3` in `RdsKafka.status.nodes`:

```bash
until [ "$(kubectl -n demo get pod mykafka-broker-c4e8a1-2 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ]; do
  sleep 5
done
kubectl -n demo wait pod/mykafka-broker-c4e8a1-2 --for=condition=Ready --timeout=300s
kubectl -n demo get rdskafka mykafka \
  -o custom-columns='NAME:.metadata.name,PHASE:.status.phase,REASON:.status.reason'
kubectl -n demo get rdskafka mykafka \
  -o jsonpath='{range .status.nodes[*]}{.pod}{"\t"}{.nodeName}{"\t"}{.ipAddress}{"\n"}{end}'
```

Before moving anything else, wait until partition replication onto broker `2` finishes and zero partitions remain under-replicated (via `kafka-apiserver` on `v4.4+`, or `kafka-topics.sh --describe --under-replicated-partitions` on `v4.1`–`v4.3`):

```bash
# Streaming E1 v4.4+ (re-run until it prints "ISR check passed")
(
  set -euo pipefail
  TOPICS_JSON=$(kubectl get --raw "/apis/kafka.middleware.alauda.io/v1alpha1/namespaces/demo/rdskafkas/mykafka/topics")
  BAD=0
  for t in $(printf '%s\n' "$TOPICS_JSON" | jq -r '.items[].name'); do
    OUT=$(kubectl get --raw "/apis/kafka.middleware.alauda.io/v1alpha1/namespaces/demo/rdskafkas/mykafka/topics/$t" | \
      jq -r --arg t "$t" '.partitions[] | select((.inSyncReplicas | length) < (.replicas | length)) | "\($t) p\(.partition): replicas=\(.replicas) isr=\(.inSyncReplicas)"')
    if [ -n "$OUT" ]; then printf '%s\n' "$OUT"; BAD=1; fi
  done
  [ "$BAD" -eq 0 ] && echo "ISR check passed: 0 under-replicated partitions"
)
```

### Step 3 — Migrate the KRaft controller pod (`mykafka-controller-c4e8a1-4`) {#step-3-migrate-controller}

If you are moving multiple controllers across several nodes, move `Follower` controllers before the active `Leader` (`NodeId` `3` in the sample above; in combined `controller+broker` pools, apply the same follower-before-leader order and verify both partition ISR and quorum lag after each pod). When you migrate the active `Leader`, Raft elects one of the two synced followers and the recreated pod rejoins as a `Follower`.

Record and verify the controller PVC's UID, annotate the pod, trigger reconciliation, and wait for the replacement PVC to appear:

```bash
PVC=data-mykafka-controller-c4e8a1-4
OLD_UID=$(kubectl -n demo get pvc "$PVC" -o jsonpath='{.metadata.uid}')
test -n "$OLD_UID" && \
  kubectl -n demo annotate pod mykafka-controller-c4e8a1-4 strimzi.io/delete-pod-and-pvc="true" --overwrite && \
  kubectl -n demo annotate kafka mykafka strimzi.io/reconcile-ts="$(date +%s)" --overwrite

until NEW_UID=$(kubectl -n demo get pvc "$PVC" -o jsonpath='{.metadata.uid}' 2>/dev/null) \
  && [ -n "$OLD_UID" ] && [ -n "$NEW_UID" ] && [ "$NEW_UID" != "$OLD_UID" ]; do
  sleep 5
done
```

Wait for `mykafka-controller-c4e8a1-4` to schedule onto `node-3` and reach `Ready`, confirm `RdsKafka` reports `Active`, and verify via `kafka-metadata-quorum.sh` that all three voters report `Lag` `0`:

```bash
until [ "$(kubectl -n demo get pod mykafka-controller-c4e8a1-4 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ]; do
  sleep 5
done
kubectl -n demo wait pod/mykafka-controller-c4e8a1-4 --for=condition=Ready --timeout=300s
kubectl -n demo get rdskafka mykafka \
  -o custom-columns='NAME:.metadata.name,PHASE:.status.phase,REASON:.status.reason'
kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
  /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
  describe --replication
```

### Step 4 — Move stateless pods, rebalance leaders, and verify CRDs {#step-4-verify}

Check `kubectl -n demo get pod -l strimzi.io/cluster=mykafka -o wide`: if `mykafka-entity-operator-*` or `mykafka-kafka-exporter-*` is still running on `node-0`, delete that pod so its `Deployment` recreates it on an uncordoned node:

```bash
kubectl -n demo delete pod <stateless-pod-on-node-0>
```

Remove the temporary reconciliation annotation (and uncordon any nodes staying in service), then trigger preferred leader election so partition leadership returns to a balanced distribution across all brokers (if your internal listener requires SASL or TLS, pass `--command-config <client.properties>` on Kafka 4.2, or `--admin.config <client.properties>` on Kafka 3.8 and 4.1; `--admin.config` also works on Kafka 4.2 with a deprecation warning):

```bash
kubectl -n demo annotate kafka mykafka strimzi.io/reconcile-ts-
kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
  /opt/kafka/bin/kafka-leader-election.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
  --election-type PREFERRED --all-topic-partitions
```

Verify final convergence through `RdsKafka`, `RdsTopic`, pod and PVC placement, and `kafka-apiserver` consumer group status:

```bash
kubectl -n demo get rdskafka mykafka \
  -o custom-columns='NAME:.metadata.name,PHASE:.status.phase,CLUSTER_ID:.status.clusterId,REASON:.status.reason'
kubectl -n demo get rdskafka mykafka \
  -o jsonpath='{range .status.nodes[*]}{.pod}{"\t"}{.nodeName}{"\t"}{.ipAddress}{"\n"}{end}'
kubectl -n demo get pod -l strimzi.io/cluster=mykafka -o wide
kubectl -n demo get rdstopic -l middleware.alauda.io/cluster=mykafka
kubectl -n demo get pvc -l strimzi.io/cluster=mykafka \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'

# Optional (Streaming E1 v4.4+): check consumer group state after migration
kubectl get --raw "/apis/kafka.middleware.alauda.io/v1alpha1/namespaces/demo/rdskafkas/mykafka/consumergroups"
```

## Troubleshooting {#troubleshooting}

- **`RdsKafka` enters `Updating` or `Failed` during migration**: Inspect `RdsKafka.status.reason`, `RdsKafka.status.conditions`, and Warning Events on `RdsKafka` (`kubectl -n demo get events --field-selector involvedObject.kind=RdsKafka,involvedObject.name=mykafka --sort-by=.lastTimestamp`) first: `kafka-manager` mirrors underlying Strimzi `NotReady` messages (`ErrorKafkaStatus`) and reconciliation failures (`FailedReconcile`) directly onto `RdsKafka`.
- **Recreated pod stays `Pending`**: Check `kubectl -n demo describe pod <pod>` for `didn't match pod anti-affinity rules` (target node already hosts a pod of the same `KafkaNodePool`), `node(s) didn't match Pod's node affinity` / `untolerated taint` (widen `RdsKafka` scheduling rules via **Update Scheduling Configuration**), or TopoLVM volume-group exhaustion on `node-3`.
- **Remaining brokers roll once after a broker moves to a new node**: When `spec.kafka.listeners.external` uses `type: nodeport` with `tls: true` and `autoConfigAlternativeNames: true`, `kafka-manager` synchronizes the broker worker-node addresses into the bootstrap TLS certificate SANs, causing `strimzi-cluster-operator` to roll the brokers once to load the updated certificate. (`LoadBalancer` listeners synchronize the LoadBalancer IPs instead, so moving a pod across nodes normally causes no roll.) Set explicit `overrides.bootstrap.alternativeNames` or `autoConfigAlternativeNames: false` on `RdsKafka` if you want to suppress automatic node-IP SAN updates.

## Limitations and Notes {#limitations-and-notes}

- **What was tested**: Exercised end-to-end on ACP `4.5.0` with TopoLVM (`topolvm-operator` `v4.5.13`) and Alauda Data Services Streaming E1 `v4.4` (`strimzi-kafka-operator` `v4.4.3`, Kafka `4.2.2` in KRaft mode with 3 dedicated brokers and 3 dedicated controllers), covering broker migration, follower controller migration, active leader controller migration, `RdsKafka` / `RdsTopic` status convergence, preferred leader election, and message verification without loss. Compatibility details for Streaming E1 `v4.0`–`v4.3` (Kafka `3.8` and `4.1`) were verified against the operator implementation and release notes.
- **Legacy ZooKeeper clusters (`spec.mode: Zookeeper`)**: Supported only on Streaming E1 `v4.0` and `v4.1` (ACP `4.0`–`4.2`, Kafka `2.8` / `3.8`); `strimzi-cluster-operator` `v4.2` and later no longer reconcile ZooKeeper-mode instances, so the annotation has no effect on `v4.2+`. On `v4.0` and `v4.1`, apply `strimzi.io/delete-pod-and-pvc="true"` to one ZooKeeper follower at a time before the ZooKeeper leader, then to one Kafka broker at a time while waiting for `--under-replicated-partitions` to clear after each broker.
- **Pinning Kafka to dedicated nodes**: To confine Kafka pods permanently to labeled or tainted middleware nodes through `RdsKafka`, see [Schedule Kafka on Dedicated Middleware Nodes with Affinity, Taints, and Tolerations](./Kafka_Node_Placement_Affinity_Taints_Guide.md).
