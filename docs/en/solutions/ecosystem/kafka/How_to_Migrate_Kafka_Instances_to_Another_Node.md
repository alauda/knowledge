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
Alauda Container Platform **4.x** with **Alauda Data Services Streaming E1** (formerly **Alauda Streaming Service for Kafka**; `strimzi-kafka-operator` 4.x, Kafka 3.8 / 4.2 in **KRaft mode**, managed through `RdsKafka`, `KafkaNodePool`, and `StrimziPodSet`).
:::

## Issue

A Kafka cluster managed by the Kafka operator uses node-local persistent storage (for example, TopoLVM with `volumeBindingMode: WaitForFirstConsumer`). One or more Kubernetes worker nodes hosting Kafka broker or KRaft controller pods must be decommissioned, replaced, or cleared for maintenance.

Because node-local PersistentVolumes are pinned to a single node, deleting or draining a Kafka pod without recreating its PVC leaves it pinned to the source node (or stuck `Pending` if the source node is cordoned).

## Environment

- **Platform**: Alauda Container Platform (ACP) 4.x.
- **Service**: Alauda Data Services Streaming E1 (`middleware.alauda.io/v1` `RdsKafka` in `KRaft` mode, backed by Strimzi `Kafka`, `KafkaNodePool`, and `StrimziPodSet` resources).
  - Separate-pool deployments create distinct `broker` and `controller` `KafkaNodePool`s (for example, `<instance>-broker-<hash>-<id>` and `<instance>-controller-<hash>-<id>`).
  - Combined-role deployments run `broker` and `controller` roles in a single `KafkaNodePool`.
- **Storage**: Node-local CSI storage such as TopoLVM (`ReadWriteOnce`, `WaitForFirstConsumer`).
- **Replication requirement**:
  - Every topic with partitions on a broker being migrated (including internal topics `__consumer_offsets` and `__transaction_state`) must have **replication factor >= 2** and healthy In-Sync Replicas (ISR).
  - The KRaft metadata quorum must have at least **3 controller voters** (majority quorum) so one controller can be rebuilt while the remaining voters stay online.

> Validated on ACP 4.5.0 (Kubernetes `v1.36.4-acp.3`, `topolvm-operator` v4.5.13, `strimzi-kafka-operator` v4.4.3, Kafka 4.2.2 in KRaft mode): migrated a broker pod, a KRaft controller follower pod, and the active KRaft controller leader pod onto another worker node using `strimzi.io/delete-pod-and-pvc="true"`; KRaft quorum leadership failed over cleanly, all partitions returned to full ISR with zero under-replicated partitions, preferred leaders were restored, and 1,100/1,100 test messages were verified intact.

## How Node Migration Works

In Strimzi on ACP 4.x, Kafka pods are managed by `StrimziPodSet` rather than Kubernetes `StatefulSet`, while PVCs are reconciled by `strimzi-cluster-operator`. Annotating a pod with `strimzi.io/delete-pod-and-pvc="true"` instructs the Strimzi Cluster Operator to:

1. Verify cluster health before rolling the pod.
2. Delete the pod and its bound PVC (this works even when `storage.deleteClaim: false` is configured on the `RdsKafka` / `KafkaNodePool`).
3. Create a fresh PVC and recreate the pod on an eligible schedulable target node.
4. Rejoin the cluster with the existing Kafka `ClusterId` and node ID, automatically re-replicating partition data (for brokers) or the KRaft metadata log (for controllers) from healthy peers.

:::tip Why Use `strimzi.io/delete-pod-and-pvc` Instead of Raw `kubectl delete pvc`
Because `StrimziPodSet` recreates a deleted pod immediately whereas `strimzi-cluster-operator` recreates missing PVCs only on its reconciliation loop, manually deleting a PVC and pod can leave the new pod temporarily `Pending` waiting for the PVC and bypasses Strimzi's rolling-update safety checks. Using the `strimzi.io/delete-pod-and-pvc="true"` pod annotation lets the operator orchestrate deletion, recreation, and readiness checks cleanly.
:::

:::warning Critical Safety Rules
- **Check for `ReplicationFactor: 1` topics before migrating any broker.** Wiping a broker's PVC permanently deletes data for any partition whose only replica lives on that broker. Reassign those partitions or raise their replication factor first.
- **Check `min.insync.replicas`.** If a topic has `ReplicationFactor: 2` and `min.insync.replicas: 2`, taking one broker offline temporarily blocks `acks=all` producers until the broker finishes re-replicating. With `ReplicationFactor: 3` and `min.insync.replicas: 2`, one broker can be migrated without blocking writes.
- **Migrate one pod at a time.** Never annotate multiple broker pods or multiple controller pods simultaneously. Wait until `UnderReplicatedPartitions` returns to zero (for brokers) or KRaft quorum lag returns to zero (for controllers) before starting the next pod.
:::

## Prerequisites

Set shell variables for your cluster:

```bash
export NS="<namespace>"
export INSTANCE="<kafka-instance-name>"
export BOOTSTRAP="${INSTANCE}-kafka-bootstrap:9092"
export TARGET_NODE="<target-worker-node>"
```

:::note Authenticated or TLS Listeners
If your Kafka internal listener uses TLS or SASL authentication, pass `--command-config <client.properties>` to the Kafka CLI commands below (for example, `kafka-topics.sh`, `kafka-metadata-quorum.sh`, and `kafka-leader-election.sh`). See [How to Access Kafka with Username and Password](./How_to_Access_Kafka_with_Username_and_Password.md) for client configuration details.
:::

### 1. Verify Target Node Capacity and Pod Anti-Affinity

Check that `<target-node>` is `Ready`, has enough CPU/memory, and has sufficient free TopoLVM volume-group space (`capacity.topolvm.cybozu.com/...`, in bytes):

```bash
kubectl get nodes -o wide
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.annotations.capacity\.topolvm\.cybozu\.com/00default}{"\n"}{end}'
```

Inspect the `KafkaNodePool` anti-affinity rules:

```bash
kubectl -n "$NS" get kafkanodepool -l "strimzi.io/cluster=${INSTANCE}" -o yaml | grep -A 18 "affinity:"
```

:::warning Default Hard Pod Anti-Affinity Requires a Clean Target Node
By default, `RdsKafka` configures **`requiredDuringSchedulingIgnoredDuringExecution`** `podAntiAffinity` separately for broker pods (`strimzi.io/broker-role: "true"`) and controller pods (`strimzi.io/controller-role: "true"`).

This means a broker pod **cannot** schedule onto a node that already runs another broker pod of the same Kafka cluster, and a controller pod **cannot** schedule onto a node that already runs another controller pod of the same cluster. When decommissioning a node in production, **add a clean replacement worker node first** (with TopoLVM configured) so migrated pods have an eligible target node without sacrificing high availability. If you are migrating in a constrained non-production cluster without a spare node, you would need to relax `spec.kafka.template.pod.affinity` / `spec.controller.template.pod.affinity` on `RdsKafka` to `preferredDuringSchedulingIgnoredDuringExecution` first (which triggers a rolling restart and weakens node-failure tolerance).
:::

### 2. Inspect Current Pod Placement, PVCs, and Cluster Health

List all pods, `KafkaNodePool`s, and TopoLVM PVCs for the instance:

```bash
kubectl -n "$NS" get kafkanodepool,strimzipodset -l "strimzi.io/cluster=${INSTANCE}"
kubectl -n "$NS" get pod -l "strimzi.io/cluster=${INSTANCE}" -o wide
kubectl -n "$NS" get pvc -l "strimzi.io/cluster=${INSTANCE}" \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

Pick any running broker pod (`BROKER_POD`) to run Kafka administrative checks:

```bash
export BROKER_POD="<any-running-broker-pod>"
```

Verify there are **zero** under-replicated partitions and **no** topics with `ReplicationFactor: 1`:

```bash
# Must return empty output before starting
kubectl -n "$NS" exec "$BROKER_POD" -- \
  /opt/kafka/bin/kafka-topics.sh --bootstrap-server "$BOOTSTRAP" \
  --describe --under-replicated-partitions

# Check for single-replica topics (must be empty or reassigned before migrating their broker)
kubectl -n "$NS" exec "$BROKER_POD" -- \
  /opt/kafka/bin/kafka-topics.sh --bootstrap-server "$BOOTSTRAP" \
  --describe | grep 'ReplicationFactor: 1\b' || true
```

Check the KRaft metadata quorum status and note which controller node ID is currently `Leader`:

```bash
kubectl -n "$NS" exec "$BROKER_POD" -- \
  /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server "$BOOTSTRAP" describe --status

kubectl -n "$NS" exec "$BROKER_POD" -- \
  /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server "$BOOTSTRAP" describe --replication
```

Confirm all controller voters appear with `Status: Leader` or `Follower` and `Lag: 0`, and all broker observers are caught up.

## Migration Procedure

Migrate pods **one at a time**. Recommended order when evacuating a node:

1. Broker pods on the source node (one by one, waiting for full ISR sync after each).
2. KRaft controller **Follower** pods on the source node, followed by the KRaft controller **Leader** pod if it runs on the source node (waiting for `Lag: 0` on all voters after each).
3. Stateless helper pods (`entity-operator`, `kafka-exporter`), which have no PVCs and reschedule automatically on deletion.

*(In combined-role clusters where every node runs both `broker` and `controller`, migrate Follower nodes first and the active KRaft Leader node last, verifying both zero under-replicated partitions and zero KRaft quorum lag after every pod.)*

### Step 1 — Restrict Scheduling to the Target Node

Cordon all schedulable nodes **except** `$TARGET_NODE` (keep `<source-node>` cordoned until all pods are evacuated):

```bash
kubectl cordon <source-node> <other-node-1> <other-node-2>
kubectl get nodes
```

Confirm `$TARGET_NODE` is `Ready` without `SchedulingDisabled`.

### Step 2 — Migrate a Broker Pod

Set `POD` to the broker pod on `<source-node>` (for example, `<instance>-broker-<hash>-2`), and record its current PV name:

```bash
export POD="<broker-pod-to-migrate>"
export PVC="data-${POD}"

kubectl -n "$NS" get pvc "$PVC" -o jsonpath='{.spec.volumeName}{"\n"}'
```

Annotate the pod with `strimzi.io/delete-pod-and-pvc="true"`:

```bash
kubectl -n "$NS" annotate pod "$POD" strimzi.io/delete-pod-and-pvc="true" --overwrite
```

Strimzi processes the annotation on the next Kafka reconciliation (every 2 minutes by default). If you want the operator to pick it up immediately without waiting for the periodic timer, touch a harmless timestamp annotation on the `Kafka` CR:

```bash
kubectl -n "$NS" annotate kafka "$INSTANCE" strimzi.io/reconcile-ts="$(date +%s)" --overwrite
```

Watch the pod and PVC until the old PVC is replaced by a **new** volume on `$TARGET_NODE` and the pod is `1/1 Running`:

```bash
kubectl -n "$NS" get pod "$POD" -o wide
kubectl -n "$NS" get pvc "$PVC" \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
```

As soon as `$POD` is scheduled on `$TARGET_NODE` with its new PV bound, you may uncordon other healthy cluster nodes (leaving `<source-node>` cordoned) so unrelated workloads are not blocked while Kafka finishes partition replication.

Wait for the pod to become `Ready` and verify that **all partitions have returned to full ISR** (`--under-replicated-partitions` returns empty output):

```bash
kubectl -n "$NS" wait "pod/${POD}" --for=condition=Ready --timeout=300s

kubectl -n "$NS" exec "$BROKER_POD" -- \
  /opt/kafka/bin/kafka-topics.sh --bootstrap-server "$BOOTSTRAP" \
  --describe --under-replicated-partitions
```

Do not proceed to the next pod until `--under-replicated-partitions` returns empty output.

### Step 3 — Migrate a KRaft Controller Pod

Identify whether the controller pod on `<source-node>` is currently a `Follower` or the active `Leader` (`LeaderId` from `kafka-metadata-quorum.sh describe --status`). If migrating multiple controllers, migrate **Followers before the Leader**.

Record the current PV name, cordon non-target nodes so only `$TARGET_NODE` is schedulable, and annotate the controller pod:

```bash
export CTRL_POD="<controller-pod-to-migrate>"
export CTRL_PVC="data-${CTRL_POD}"

kubectl -n "$NS" get pvc "$CTRL_PVC" -o jsonpath='{.spec.volumeName}{"\n"}'
kubectl -n "$NS" annotate pod "$CTRL_POD" strimzi.io/delete-pod-and-pvc="true" --overwrite
kubectl -n "$NS" annotate kafka "$INSTANCE" strimzi.io/reconcile-ts="$(date +%s)" --overwrite
```

Wait for `$CTRL_POD` to schedule on `$TARGET_NODE` with a new TopoLVM PV and become `1/1 Running`:

```bash
kubectl -n "$NS" get pod "$CTRL_POD" -o wide
kubectl -n "$NS" get pvc "$CTRL_PVC" \
  -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
kubectl -n "$NS" wait "pod/${CTRL_POD}" --for=condition=Ready --timeout=300s
```

Verify that the KRaft metadata quorum is healthy and that the migrated controller has rejoined with `Lag: 0`:

```bash
kubectl -n "$NS" exec "$BROKER_POD" -- \
  /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server "$BOOTSTRAP" describe --status

kubectl -n "$NS" exec "$BROKER_POD" -- \
  /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server "$BOOTSTRAP" describe --replication
```

When migrating the active controller `Leader`, Raft automatically elects one of the synced Followers as the new `Leader` and the recreated controller rejoins as a `Follower` with `Lag: 0`.

### Step 4 — Move Stateless Operator Pods (Optional)

If `<instance>-entity-operator-*` or `<instance>-kafka-exporter-*` runs on `<source-node>`, delete the pod while `<source-node>` is cordoned so its `Deployment` recreates it elsewhere:

```bash
kubectl -n "$NS" delete pod <stateless-pod-name>
```

## Post-Migration Verification

1. **Restore node scheduling** on all nodes that remain in the cluster, and remove the temporary reconcile trigger annotation if you added one:

   ```bash
   kubectl uncordon <other-node-1> <other-node-2>
   # Also uncordon <source-node> if it is staying in the cluster
   kubectl -n "$NS" annotate kafka "$INSTANCE" strimzi.io/reconcile-ts- 2>/dev/null || true
   kubectl get nodes
   ```

2. **Rebalance preferred partition leaders** (recommended after broker migrations, because leadership shifts off each migrated broker while it rebuilds):

   ```bash
   kubectl -n "$NS" exec "$BROKER_POD" -- \
     /opt/kafka/bin/kafka-leader-election.sh --bootstrap-server "$BOOTSTRAP" \
     --election-type PREFERRED --all-topic-partitions
   ```

3. **Confirm final cluster status, pod placement, and PV bindings**:

   ```bash
   kubectl -n "$NS" get kafka "$INSTANCE"
   kubectl -n "$NS" get pod -l "strimzi.io/cluster=${INSTANCE}" -o wide
   kubectl -n "$NS" get pvc -l "strimzi.io/cluster=${INSTANCE}" \
     -o custom-columns='PVC:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,NODE:.metadata.annotations.volume\.kubernetes\.io/selected-node'
   ```

   Confirm `Kafka` reports `READY: True`, zero pods or PVCs remain on `<source-node>`, `--under-replicated-partitions` is empty, and `kafka-metadata-quorum.sh describe --replication` shows all voters and observers caught up.

## Notes and Related Guides

- **Legacy ZooKeeper mode (Kafka 3.8 / ACP 3.x)**: On clusters still deployed in `Zookeeper` mode (`spec.mode: Zookeeper`), the same `strimzi.io/delete-pod-and-pvc="true"` pod annotation applies — migrate ZooKeeper follower pods first, then the ZooKeeper leader pod (checking `ruok` / `stat` or `srvr` via four-letter words if enabled), and then migrate Kafka broker pods one by one while verifying zero under-replicated partitions after each broker.
- **Static `local` PersistentVolumes**: If your cluster uses pre-bound `local` PVs (`kubernetes.io/no-provisioner`) instead of dynamic TopoLVM provisioning, you must also provision matching pre-bound PVs on the target node; see [Deploy Kafka on Node-Local Disks with Pre-Bound PersistentVolumes](./Deploy_Kafka_with_Local_HostPath_Storage.md).
- **Dedicated middleware nodes**: To permanently confine Kafka pods to a dedicated node pool using labels, taints, and tolerations, see [Schedule Kafka on Dedicated Middleware Nodes with Affinity, Taints, and Tolerations](./Kafka_Node_Placement_Affinity_Taints_Guide.md).
