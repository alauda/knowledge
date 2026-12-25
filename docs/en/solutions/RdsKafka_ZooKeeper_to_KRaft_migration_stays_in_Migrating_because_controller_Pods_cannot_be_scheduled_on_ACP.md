---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# RdsKafka ZooKeeper-to-KRaft migration stays in Migrating because controller Pods cannot be scheduled on ACP

## Issue

An `RdsKafka` instance is migrating from ZooKeeper to KRaft mode and stays for days in the `Migrating` phase instead of finishing. Its status shows:

```text
kubectl -n <namespace> get rdskafka <name> -o custom-columns='NAME:.metadata.name,MODE:.spec.mode,PHASE:.status.phase,MIGRATION:.status.migration'
NAME      MODE    PHASE       MIGRATION
<name>    KRaft   Migrating   KRaftMigrating
```

The broker Pods and ZooKeeper Pods are `Running`, and the controller PVCs are `Bound`, but the controller Pods stay `Pending`. Their scheduling events report:

```text
Warning  FailedScheduling  ...  default-scheduler  0/24 nodes are available:
19 node(s) didn't match pod anti-affinity rules,
2 node(s) had untolerated taint {loadbalancer/worker: lbagent},
3 node(s) had untolerated taint {node-role.kubernetes.io/control-plane: }.
preemption: 0/24 nodes are available: 19 No preemption victims found for incoming pod,
5 Preemption is not helpful for scheduling.
```

## Root Cause

### Cause 1: the zone pod anti-affinity selects broker and controller Pods together, so every zone is excluded for the controllers

The Kafka Pods are spread across the cluster's zones with a required pod anti-affinity on `topology.kubernetes.io/zone-name`. The anti-affinity on the broker Pods matches the common Kafka labels:

```json
{"requiredDuringSchedulingIgnoredDuringExecution":[{"labelSelector":{"matchLabels":{"app.kubernetes.io/name":"kafka","strimzi.io/cluster":"<name>","strimzi.io/kind":"Kafka","strimzi.io/name":"<name>-kafka"}},"topologyKey":"topology.kubernetes.io/zone-name"}]}
```

During the KRaft migration the controller Pods are created while the brokers are still running. Controller Pods carry the same `app.kubernetes.io/name=kafka`, `strimzi.io/cluster=<name>`, `strimzi.io/kind=Kafka` and `strimzi.io/name=<name>-kafka` labels as the brokers (they are distinguished by `strimzi.io/broker-role=false` and `strimzi.io/controller-role=true`). The broker anti-affinity therefore also excludes every zone that already holds a broker. With a broker in each zone of a three-zone cluster, all zones are ruled out for the controller Pods, and the remaining nodes carry the `loadbalancer/worker: lbagent` and `node-role.kubernetes.io/control-plane` taints, which the controller Pods do not tolerate. The controller Pods stay `Pending` and the migration stays in `Migrating`.

The same cross-role exclusion applies to the anti-affinity definitions in `RdsKafka` and in the broker `KafkaNodePool`: the selectors need the role labels (`strimzi.io/broker-role: "true"` for the broker rule, `strimzi.io/controller-role: "true"` for the controller rule) so that each rule only spreads Pods of its own role.

## Resolution

### Cause 1: the zone pod anti-affinity selects broker and controller Pods together, so every zone is excluded for the controllers

1. Back up the `RdsKafka` instance and the broker `KafkaNodePool`:

   ```bash
   kubectl -n <namespace> get rdskafka <name> -o yaml > /tmp/<name>-rdskafka.before.yaml
   kubectl -n <namespace> get kafkanodepool -o yaml > /tmp/<name>-kafkanodepool.before.yaml
   ```

2. Save the following patch as `rds-patch.yaml`, which adds the role labels to the broker and controller anti-affinity selectors, and apply it to the `RdsKafka`:

   > **Warning:** This changes the Pod anti-affinity in the `RdsKafka` spec; the controller node pool synchronises the change about 10 seconds later, and the operator reconciles the changed Pod template into the pools. Precondition: the controller Pods are `Pending` with `didn't match pod anti-affinity rules` and the status is `PHASE=Migrating`, `MIGRATION=KRaftMigrating`. Rollback: `kubectl apply -f /tmp/<name>-rdskafka.before.yaml`.

   ```yaml
   spec:
     kafka:
       template:
         pod:
           affinity:
             podAntiAffinity:
               requiredDuringSchedulingIgnoredDuringExecution:
                 - labelSelector:
                     matchLabels:
                       strimzi.io/cluster: <name>
                       strimzi.io/name: <name>-kafka
                       strimzi.io/broker-role: "true"
                   topologyKey: topology.kubernetes.io/zone-name
     zookeeper:
       template:
         pod:
           affinity:
             podAntiAffinity:
               requiredDuringSchedulingIgnoredDuringExecution:
                 - labelSelector:
                     matchLabels:
                       app.kubernetes.io/name: kafka
                       strimzi.io/cluster: <name>
                       strimzi.io/kind: Kafka
                       strimzi.io/name: <name>-kafka
                       strimzi.io/controller-role: "true"
                   topologyKey: topology.kubernetes.io/zone-name
   ```

   ```bash
   kubectl -n <namespace> patch rdskafka <name> --type=merge --patch-file rds-patch.yaml
   ```

3. Save the following patch as `broker-patch.yaml` and apply it to the broker `KafkaNodePool`. The manual change must match the `RdsKafka` configuration, otherwise it is overwritten when the migration finishes.

   > **Warning:** This changes the Pod template of the broker node pool. Precondition: the `RdsKafka` patch above is applied and the broker node pool name is confirmed with `kubectl -n <namespace> get kafkanodepool`. Rollback: `kubectl apply -f /tmp/<name>-kafkanodepool.before.yaml`.

   ```yaml
   spec:
     template:
       pod:
         affinity:
           podAntiAffinity:
             requiredDuringSchedulingIgnoredDuringExecution:
               - labelSelector:
                   matchLabels:
                     app.kubernetes.io/name: kafka
                     strimzi.io/cluster: <name>
                     strimzi.io/kind: Kafka
                     strimzi.io/name: <name>-kafka
                     strimzi.io/broker-role: "true"
                 topologyKey: topology.kubernetes.io/zone-name
   ```

   ```bash
   kubectl -n <namespace> get kafkanodepool
   kubectl -n <namespace> patch kafkanodepool <broker-nodepool> --type=merge --patch-file broker-patch.yaml
   ```

4. Clear the manual rolling-update pause from the broker Pods:

   ```bash
   kubectl -n <namespace> annotate pod -l strimzi.io/pool-name=<broker-nodepool> strimzi.io/manual-rolling-update-
   ```

5. Prepare an under-replicated-partition check for a broker Pod. The helper runs `kafka-topics.sh` against the replication listener on `localhost:9091` with the TLS material from `/tmp/strimzi.properties`:

   ```bash
   isr() { kubectl -n <namespace> exec <name>-<broker-nodepool>-$1 -c kafka -- bash -c '
   f=/tmp/isr.properties; umask 077
   { echo security.protocol=SSL; echo ssl.endpoint.identification.algorithm=
   sed -n "s/^listener\.name\.replication-9091\.\(ssl\.[kt][a-z]*store\.\)/\1/p" /tmp/strimzi.properties; } > $f
   KAFKA_HEAP_OPTS=-Xmx256m /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9091 --command-config $f --describe --under-replicated-partitions
   echo "exit=$?"; rm -f $f'; }

   isr 0
   ```

6. Delete the broker Pods one at a time and wait for each replacement to become `Running` and Ready before deleting the next. During the upgrade the broker Pods restart several times on their own.

   > **Warning:** Deleting a broker Pod restarts that broker and its traffic moves to the other replicas. Precondition: only when the `isr 0` check shows no under-replicated partitions. Impact: the broker is unavailable until its replacement Pod is Ready. Rollback: the Kafka operator recreates the deleted Pod from the StatefulSet; do not delete more than one broker Pod at a time.

   ```bash
   kubectl -n <namespace> delete pod <name>-<broker-nodepool>-0
   kubectl -n <namespace> get pods -l strimzi.io/cluster=<name> -o wide -w
   ```

   Wait until `<name>-<broker-nodepool>-0` is `Running` and Ready before deleting `<name>-<broker-nodepool>-1`, and wait until that replacement is Ready before deleting `<name>-<broker-nodepool>-2`.

7. Confirm that the migration finished:

   ```bash
   kubectl -n <namespace> get rdskafka <name> -o custom-columns='NAME:.metadata.name,MODE:.spec.mode,PHASE:.status.phase,MIGRATION:.status.migration'
   ```

   Expected: `PHASE` returns to `Active` and `MIGRATION` reaches `KRaft`.

## Diagnostic Steps

1. Read the migration stage and the Pod and PVC state:

   ```bash
   kubectl -n <namespace> get rdskafka <name> -o custom-columns='NAME:.metadata.name,MODE:.spec.mode,PHASE:.status.phase,MIGRATION:.status.migration'
   kubectl -n <namespace> get pods -l strimzi.io/cluster=<name> -o wide
   kubectl -n <namespace> get pvc -l strimzi.io/cluster=<name>
   ```

   `PHASE=Migrating`, `MIGRATION=KRaftMigrating`, brokers and ZooKeeper `Running`, controller Pods `Pending` and controller PVCs `Bound` point to a scheduling problem, not a storage problem.

2. Read the scheduling event of a `Pending` controller Pod:

   ```bash
   kubectl -n <namespace> describe pod <controller-pod> | sed -n '/Events/,$p'
   ```

   `didn't match pod anti-affinity rules` together with the untolerated taint messages matches Cause 1.

3. Compare the labels of a controller Pod with the anti-affinity rules on the broker, controller and ZooKeeper Pods, and list the node zones:

   ```bash
   kubectl -n <namespace> get pod <controller-pod> --show-labels
   kubectl -n <namespace> get pod <broker-pod> -o jsonpath='{.spec.affinity.podAntiAffinity}{"\n"}'
   kubectl -n <namespace> get pod <zookeeper-pod> -o jsonpath='{.spec.affinity.podAntiAffinity}{"\n"}'
   kubectl get nodes -L topology.kubernetes.io/zone-name
   ```

   A broker anti-affinity whose `matchLabels` contain `app.kubernetes.io/name=kafka`, `strimzi.io/cluster=<name>` and `strimzi.io/name=<name>-kafka` but no `strimzi.io/broker-role`, with a broker in every zone of the cluster, confirms Cause 1.

4. Tell the causes apart:

   | What you see | Meaning |
   | --- | --- |
   | `PHASE=Migrating`, controller Pods `Pending` with `didn't match pod anti-affinity rules`, PVCs `Bound`, brokers `Running` | Cause 1 |
   | Controller Pods `Pending` with `Insufficient cpu` or `Insufficient memory`, or controller PVCs `Pending` | A capacity or storage problem, not this cause |
