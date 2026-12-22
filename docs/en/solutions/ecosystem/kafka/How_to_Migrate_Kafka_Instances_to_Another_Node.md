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

## Background

A TopoLVM volume cannot follow a pod to another node. Draining a worker node evicts any Kafka pod on it, and the replacement pod stays `Pending` behind the cordon because its PersistentVolumeClaim (PVC) is still bound to the volume on the cordoned node.

In `strimzi-kafka-operator` v4.1+, Kafka broker and KRaft controller pods are managed by `StrimziPodSet`, while PVCs are managed by `strimzi-cluster-operator`. For dynamically provisioned volumes, do not delete PVCs and pods manually: `StrimziPodSet` recreates a deleted pod immediately, whereas `strimzi-cluster-operator` creates missing PVCs only during reconciliation.

Instead, annotate the pod with `strimzi.io/delete-pod-and-pvc="true"`. On the next reconciliation, `strimzi-cluster-operator` deletes the pod and its PVC (even when `deleteClaim: false` is set), creates a fresh PVC, and starts a new pod on a schedulable node. The recreated broker or controller formats an empty log directory with the existing `ClusterId` and replicates its partitions or KRaft metadata log back from its peers.

:::danger The annotation skips replication and quorum checks
`strimzi-cluster-operator` runs `ManualPodCleaner` **before** rolling-update health checks: it deletes the annotated pod and PVC unconditionally without verifying partition ISR or KRaft quorum. Wiping a broker's PVC also destroys every replica on that disk; any topic (including `__consumer_offsets` or `__transaction_state`) with `ReplicationFactor: 1` on that broker loses data permanently. The checks in [Prerequisites](#prerequisites) are your only safeguard.
:::

## Prerequisites {#prerequisites}

The examples below evacuate `node-0` onto a replacement worker node `node-3` for `RdsKafka` instance `mykafka` in namespace `demo` (3 brokers in `KafkaNodePool` `broker-c4e8a1`, 3 dedicated controllers in `controller-c4e8a1`, with `node-1` and `node-2` remaining in service).

### Spare target node and pod anti-affinity

By default, `RdsKafka` adds hard pod anti-affinity (`requiredDuringSchedulingIgnoredDuringExecution` on `kubernetes.io/hostname`) within the broker pool (`strimzi.io/broker-role: "true"`) and separately within the controller pool (`strimzi.io/controller-role: "true"`):

```bash
kubectl -n demo get kafkanodepool -l strimzi.io/cluster=mykafka -o yaml | grep -A 16 'affinity:'
```

In a 3-broker, 3-controller cluster running across `node-0`, `node-1`, and `node-2`, no pod from `node-0` can schedule onto `node-1` or `node-2` without violating that rule. Confirm the replacement node `node-3` is `Ready` and has enough free TopoLVM capacity (reported in bytes; replace `00default` if your StorageClass uses a non-default `topolvm.cybozu.com/device-class`) before evacuating `node-0`:

```bash
kubectl get nodes -o custom-columns='NODE:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOPOLVM_FREE:.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default'
```

:::note Non-production clusters without a spare node
If no fourth node is available, you must first override `spec.kafka.template.pod.affinity` and `spec.controller.template.pod.affinity` on `RdsKafka` to use `preferredDuringSchedulingIgnoredDuringExecution`. Doing so triggers a rolling restart of the cluster and removes single-node fault isolation.
:::

### Pod placement, topic replication, and KRaft quorum

List the pods and PVCs to see what sits on `node-0`:

```bash
kubectl -n demo get pod -l strimzi.io/cluster=mykafka -o wide
kubectl -n demo get pvc -l strimzi.io/cluster=mykafka \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

In the commands below, `node-0` hosts `mykafka-broker-c4e8a1-2` and `mykafka-controller-c4e8a1-4`.

Before migrating anything, confirm three conditions from a running broker pod:

1. No topic uses `ReplicationFactor: 1` (raise the replication factor or reassign any `RF=1` topic first).
2. Zero partitions are currently under-replicated.
3. Every KRaft controller voter (`Leader` and `Follower`s) reports `Lag` `0`.

If your internal listener requires SASL or TLS, pass `--command-config <client.properties>` to `kafka-topics.sh` and `kafka-metadata-quorum.sh` (see [Access a Kafka Cluster with Username and Password](./How_to_Access_Kafka_with_Username_and_Password.md)):

```bash
# 1. Must print nothing
kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
  /opt/kafka/bin/kafka-topics.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
  --describe | grep 'ReplicationFactor: 1\b' || true

# 2. Must print nothing
kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
  /opt/kafka/bin/kafka-topics.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
  --describe --under-replicated-partitions

# 3. Check active KRaft LeaderId and voter lag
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

Also check `min.insync.replicas`: with `ReplicationFactor: 3` and `min.insync.replicas: 2`, one broker can rebuild without blocking `acks=all` producers; with `ReplicationFactor: 2` and `min.insync.replicas: 2`, `acks=all` writes pause until the migrated broker catches up.

## Procedure

Migrate **one pod at a time**. Never annotate two brokers or two controllers at once.

### Step 1 — Cordon the source node

Cordon `node-0` so recreated pods cannot land back on it (if your cluster has multiple spare nodes and you want pods strictly on `node-3`, cordon the other spare nodes as well; `node-1` and `node-2` are already excluded by hard pod anti-affinity):

```bash
kubectl cordon node-0
```

### Step 2 — Migrate the broker pod (`mykafka-broker-c4e8a1-2`)

Record and verify the current PVC UID before annotating: right after you add the annotation, the old pod is still `Ready`, and during replacement `strimzi-cluster-operator` creates the new PVC several steps before creating the new pod (so calling `kubectl wait` before the new pod exists can fail immediately with `NotFound`). `strimzi-cluster-operator` reconciles on a 2-minute timer by default; updating an annotation on the `Kafka` resource triggers a watch reconciliation immediately:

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

Wait for the recreated pod object to appear and bind to `node-3`, then wait for it to reach `1/1 Running`:

```bash
until [ "$(kubectl -n demo get pod mykafka-broker-c4e8a1-2 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ]; do
  sleep 5
done
kubectl -n demo wait pod/mykafka-broker-c4e8a1-2 --for=condition=Ready --timeout=300s
kubectl -n demo get pod mykafka-broker-c4e8a1-2 -o wide
kubectl -n demo get pvc data-mykafka-broker-c4e8a1-2 \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

Before moving anything else, wait until partition replication finishes and `--under-replicated-partitions` prints nothing:

```bash
kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
  /opt/kafka/bin/kafka-topics.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
  --describe --under-replicated-partitions
```

### Step 3 — Migrate the KRaft controller pod (`mykafka-controller-c4e8a1-4`)

If you are moving multiple controllers across several nodes, move `Follower` controllers before the active `Leader` (`NodeId` `3` in the sample above; in combined broker+controller pools, apply the same follower-before-leader order and check both `--under-replicated-partitions` and quorum lag after each pod). When you migrate the active `Leader`, Raft elects one of the two synced followers and the recreated pod rejoins as a `Follower`.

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

Wait for `mykafka-controller-c4e8a1-4` to be created and scheduled onto `node-3`, wait for `Ready`, and confirm all three voters report `Lag` `0`:

```bash
until [ "$(kubectl -n demo get pod mykafka-controller-c4e8a1-4 -o jsonpath='{.spec.nodeName}' 2>/dev/null)" = "node-3" ]; do
  sleep 5
done
kubectl -n demo wait pod/mykafka-controller-c4e8a1-4 --for=condition=Ready --timeout=300s
kubectl -n demo get pvc data-mykafka-controller-c4e8a1-4 \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
  /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
  describe --replication
```

### Step 4 — Move stateless pods and rebalance partition leaders

If `mykafka-entity-operator-*` or `mykafka-kafka-exporter-*` is still running on `node-0`, delete that pod so its `Deployment` recreates it on an uncordoned node:

```bash
kubectl -n demo delete pod <stateless-pod-on-node-0>
```

Remove the temporary reconciliation annotation (and uncordon any nodes that are staying in service), then run preferred leader election so partition leadership returns to a balanced distribution across all brokers (if your internal listener requires SASL or TLS, pass `--command-config <client.properties>` on Kafka 4.2, or `--admin.config <client.properties>` on Kafka 3.8 and 4.1; `--admin.config` also works on Kafka 4.2 with a deprecation warning):

```bash
kubectl -n demo annotate kafka mykafka strimzi.io/reconcile-ts-
kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
  /opt/kafka/bin/kafka-leader-election.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
  --election-type PREFERRED --all-topic-partitions
```

Confirm `Kafka` reports `READY` `True` and no pods or PVCs remain on `node-0`:

```bash
kubectl -n demo get kafka mykafka
kubectl -n demo get pod -l strimzi.io/cluster=mykafka -o wide
kubectl -n demo get pvc -l strimzi.io/cluster=mykafka \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

## Limitations and Notes {#limitations-and-notes}

- **What was tested**: Exercised end-to-end on ACP `4.5.0` with TopoLVM (`topolvm-operator` `v4.5.13`) and Alauda Data Services Streaming E1 `v4.4` (`strimzi-kafka-operator` `v4.4.3`, Kafka `4.2.2` in KRaft mode with 3 dedicated brokers and 3 dedicated controllers), covering broker migration, follower controller migration, active leader controller migration, preferred leader election, and message verification without loss. Compatibility details for Streaming E1 `v4.0`–`v4.3` (Kafka `3.8` and `4.1`) were verified against the operator implementation and release notes.
- **Legacy ZooKeeper clusters (`spec.mode: Zookeeper`)**: Supported only on Streaming E1 `v4.0` and `v4.1` (ACP `4.0`–`4.2`, Kafka `2.8` / `3.8`); `strimzi-cluster-operator` `v4.2` and later no longer reconcile ZooKeeper-mode instances, so the annotation has no effect on `v4.2+`. On `v4.0` and `v4.1`, apply `strimzi.io/delete-pod-and-pvc="true"` to one ZooKeeper follower at a time before the ZooKeeper leader, then to one Kafka broker at a time while waiting for `--under-replicated-partitions` to clear after each broker.
- **Pinning Kafka to dedicated nodes**: To confine Kafka pods permanently to labeled or tainted middleware nodes, see [Schedule Kafka on Dedicated Middleware Nodes with Affinity, Taints, and Tolerations](./Kafka_Node_Placement_Affinity_Taints_Guide.md).
