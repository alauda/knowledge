---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - 4.x
---

# How to Migrate Kafka Pods to Another Node

:::info Applicable Versions
Alauda Data Services Streaming E1 4.x (formerly Alauda Streaming Service for Kafka; `strimzi-kafka-operator` 4.x, Kafka 3.8 / 4.2 in KRaft mode) on ACP 4.x, using dynamically provisioned node-local storage such as TopoLVM.

For static pre-bound `local` volumes (`kubernetes.io/no-provisioner`), see [Deploy Kafka on Node-Local Disks with Pre-Bound PersistentVolumes](./Deploy_Kafka_with_Local_HostPath_Storage.md).
:::

## Background

A TopoLVM volume cannot follow a pod to another node. Draining a worker node evicts any Kafka pod on it, and the replacement pod stays `Pending` behind the cordon because its PersistentVolumeClaim (PVC) is still bound to the volume on the cordoned node.

In `strimzi-kafka-operator` 4.x, Kafka broker and KRaft controller pods are managed by `StrimziPodSet`, while PVCs are managed by `strimzi-cluster-operator`. Do not delete PVCs and pods manually: `StrimziPodSet` recreates a deleted pod immediately, whereas `strimzi-cluster-operator` only creates missing PVCs on its reconciliation loop. Instead, annotate the pod with `strimzi.io/delete-pod-and-pvc="true"`. On reconciliation, the operator checks cluster health, deletes the pod and its PVC (even when `deleteClaim: false` is set), creates a fresh PVC, and starts a new pod on an eligible schedulable node. The broker or controller formats an empty log directory with the existing `ClusterId` and replicates its partitions or KRaft metadata log back from its peers.

:::danger Single-replica topics lose data
Wiping a broker's PVC destroys every replica stored on that disk. If any topic (including `__consumer_offsets` or `__transaction_state`) has `ReplicationFactor: 1` with partitions on that broker, those partitions lose data permanently. Raise their replication factor or reassign them off the broker before migrating it.
:::

## Before You Start

The examples below evacuate `node-0` onto a new worker node `node-3` for `RdsKafka` instance `mykafka` in namespace `demo` (3 brokers in `KafkaNodePool` `broker-c4e8a1`, 3 dedicated controllers in `controller-c4e8a1`, `node-1` and `node-2` remaining in service).

### 1. Why a spare target node is required

By default, `RdsKafka` adds hard pod anti-affinity (`requiredDuringSchedulingIgnoredDuringExecution` on `kubernetes.io/hostname`) within the broker pool (`strimzi.io/broker-role: "true"`) and separately within the controller pool (`strimzi.io/controller-role: "true"`):

```bash
kubectl -n demo get kafkanodepool -l strimzi.io/cluster=mykafka -o yaml | grep -A 16 'affinity:'
```

In a 3-broker, 3-controller cluster running across `node-0`, `node-1`, and `node-2`, no pod from `node-0` can schedule onto `node-1` or `node-2` without violating that rule. Add the replacement worker node `node-3` (with TopoLVM space available) before evacuating `node-0`:

```bash
kubectl get nodes -o custom-columns='NODE:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOPOLVM_FREE:.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default'
```

*(In a non-production cluster with no spare node, you would first have to override `spec.kafka.template.pod.affinity` and `spec.controller.template.pod.affinity` on `RdsKafka` with `preferredDuringSchedulingIgnoredDuringExecution`, which rolls the cluster and removes single-node fault isolation.)*

### 2. Check pod placement, topic replication, and KRaft quorum

List the pods and PVCs to see what sits on `node-0`:

```bash
kubectl -n demo get pod -l strimzi.io/cluster=mykafka -o wide
kubectl -n demo get pvc -l strimzi.io/cluster=mykafka \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

Suppose `node-0` hosts `mykafka-broker-c4e8a1-2` and `mykafka-controller-c4e8a1-4`.

From any running broker pod (pass `--command-config <client.properties>` if your internal listener requires SASL or TLS; see [How to Access Kafka with Username and Password](./How_to_Access_Kafka_with_Username_and_Password.md)), verify that:

1. No topic uses `ReplicationFactor: 1`.
2. Zero partitions are currently under-replicated.
3. Every KRaft controller voter (`Leader` and `Follower`s) reports `Lag` `0`.

```bash
# 1. Must print nothing (or reassign any RF=1 topic first)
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

Sample quorum output:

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

### Step 1: Cordon the source node

Cordon `node-0` so recreated pods cannot land back on it (if your cluster has multiple spare nodes and you want pods strictly on `node-3`, cordon the other spare nodes as well; `node-1` and `node-2` are already excluded by hard pod anti-affinity):

```bash
kubectl cordon node-0
```

### Step 2: Migrate the broker pod (`mykafka-broker-c4e8a1-2`)

Annotate the broker pod for pod-and-PVC replacement. Strimzi acts on its periodic 2-minute timer by default; touching an annotation on the `Kafka` resource triggers watch reconciliation immediately:

```bash
kubectl -n demo annotate pod mykafka-broker-c4e8a1-2 strimzi.io/delete-pod-and-pvc="true" --overwrite
kubectl -n demo annotate kafka mykafka strimzi.io/reconcile-ts="$(date +%s)" --overwrite
```

Wait for Strimzi to replace `data-mykafka-broker-c4e8a1-2` with a new volume on `node-3` and bring `mykafka-broker-c4e8a1-2` back to `1/1 Running`:

```bash
kubectl -n demo get pod mykafka-broker-c4e8a1-2 -o wide
kubectl -n demo get pvc data-mykafka-broker-c4e8a1-2 \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n demo wait pod/mykafka-broker-c4e8a1-2 --for=condition=Ready --timeout=300s
```

Before moving anything else, wait until partition replication finishes and `--under-replicated-partitions` returns empty output:

```bash
kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
  /opt/kafka/bin/kafka-topics.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
  --describe --under-replicated-partitions
```

### Step 3: Migrate the KRaft controller pod (`mykafka-controller-c4e8a1-4`)

If you are moving multiple controllers across several nodes, move `Follower` controllers before the active `Leader` (`NodeId` `3` in the sample above; in combined broker+controller pools, apply the same follower-before-leader order and check both `--under-replicated-partitions` and quorum lag after each pod). When you do migrate the active `Leader`, Raft elects one of the two synced followers and the recreated pod rejoins as a `Follower`.

Annotate the controller pod and trigger reconciliation:

```bash
kubectl -n demo annotate pod mykafka-controller-c4e8a1-4 strimzi.io/delete-pod-and-pvc="true" --overwrite
kubectl -n demo annotate kafka mykafka strimzi.io/reconcile-ts="$(date +%s)" --overwrite
```

Wait for `mykafka-controller-c4e8a1-4` to start on `node-3` with a new bound PVC and confirm all three voters report `Lag` `0`:

```bash
kubectl -n demo wait pod/mykafka-controller-c4e8a1-4 --for=condition=Ready --timeout=300s
kubectl -n demo get pvc data-mykafka-controller-c4e8a1-4 \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n demo exec mykafka-broker-c4e8a1-0 -- \
  /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server mykafka-kafka-bootstrap:9092 \
  describe --replication
```

### Step 4: Move stateless pods and rebalance partition leaders

If `mykafka-entity-operator-*` or `mykafka-kafka-exporter-*` is still running on `node-0`, delete that pod so its `Deployment` recreates it on an uncordoned node:

```bash
kubectl -n demo delete pod <stateless-pod-on-node-0>
```

Clean up the temporary annotation (and uncordon any nodes that are staying in service), then trigger preferred leader election so partition leadership returns to a balanced distribution across all brokers:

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
```

## Notes

- **Legacy ZooKeeper clusters (`spec.mode: Zookeeper`)**: Clusters still running ZooKeeper on Kafka 3.8 / ACP 3.x use the same `strimzi.io/delete-pod-and-pvc="true"` pod annotation. Move ZooKeeper followers before the ZooKeeper leader (one pod at a time), then move Kafka brokers one at a time while waiting for `--under-replicated-partitions` to clear after each broker.
- **Pinning Kafka to dedicated nodes**: To confine Kafka pods permanently to labeled/tainted middleware nodes, see [Schedule Kafka on Dedicated Middleware Nodes with Affinity, Taints, and Tolerations](./Kafka_Node_Placement_Affinity_Taints_Guide.md).
