---
products:
  - Alauda Application Services
kind:
  - Troubleshooting
ProductsVersion:
  - 4.1,4.2
---

# Kafka ZooKeeper-to-KRaft Migration Stalls Because of Custom Pod Anti-Affinity

:::info Applicable Versions
Alauda Data Services Streaming E1 `v4.1.x` (`strimzi-kafka-operator` `v4.1.x`) with Kafka 3.8 on ACP 4.1 and 4.2. This is the only release line that migrates ZooKeeper instances to KRaft. The commands were verified on operator `v4.1.2`.
:::

## Symptoms {#symptoms}

After `spec.mode` is set to `KRaft`, `RdsKafka` stays in `Migrating` / `KRaftMigrating`, and some or all of the new KRaft controller pods stay `Pending`:

```text
my-kafka-broker-a1b2c3-0        1/1   Running
my-kafka-broker-a1b2c3-1        1/1   Running
my-kafka-broker-a1b2c3-2        1/1   Running
my-kafka-controller-a1b2c3-3    0/1   Pending
my-kafka-controller-a1b2c3-4    0/1   Pending
my-kafka-controller-a1b2c3-5    0/1   Pending
```

`kubectl describe pod` on a controller shows a `FailedScheduling` event with one of these messages:

```text
node(s) didn't satisfy existing pods anti-affinity rules
node(s) didn't match pod anti-affinity rules
```

The instance is affected only if `podAntiAffinity` was customized under `spec.kafka.template` or `spec.zookeeper.template` of the `RdsKafka` resource. The default rules do not cause this problem. Rules that follow the example in [Schedule Kafka on Dedicated Middleware Nodes](./Kafka_Node_Placement_Affinity_Taints_Guide.md) are affected, because their selector does not include a role label.

At this point the brokers still run on ZooKeeper metadata and keep serving clients.

## Cause {#cause}

During the migration, the KRaft controllers run next to the existing brokers and ZooKeeper pods. A custom rule with `requiredDuringSchedulingIgnoredDuringExecution` can then exclude the controllers from every zone or node, in two ways:

| Scheduler message | Blocking rule | Why it matches |
| :--- | :--- | :--- |
| `didn't satisfy existing pods anti-affinity rules` | The rule on the running brokers, from `spec.kafka.template` | Controllers carry the same `app.kubernetes.io/name: kafka` and `strimzi.io/name: <instance>-kafka` labels as brokers. A selector without `strimzi.io/broker-role` also selects controllers, and Kubernetes enforces the required anti-affinity of running pods against new pods. A rule on the ZooKeeper pods has the same effect if it selects more than ZooKeeper pods. |
| `didn't match pod anti-affinity rules` | The controller's own rule, from `spec.zookeeper.template` | The operator copies `spec.zookeeper.template` to the controllers. A rule that spreads ZooKeeper pods therefore keeps controllers away from every ZooKeeper pod. |

With three brokers or three ZooKeeper pods spread over three zones, no zone is left for a controller. Adding nodes in the same zones does not help.

Both causes can exist together. The scheduler reports the controller's own rule first, so the other message may appear only after that rule is fixed.

The migration does not recover by itself, or after `RdsKafka` alone is corrected: while an instance is `Migrating`, the operator does not apply `RdsKafka` changes to the broker node pool, and it does not restart brokers while controllers are `Pending`.

## Resolution {#resolution}

Scope each rule to one role with `strimzi.io/broker-role` or `strimzi.io/controller-role`, then restart the brokers one at a time.

:::warning
The [migration guide](https://docs.alauda.io/kafka/4.4/how_to/50-migrate-to-kraft.html) forbids editing `RdsKafka` and deleting pods during a migration. This procedure is an exception for the state checked in step 1 only.

Each broker restarts once. Topics whose `min.insync.replicas` equals their replication factor reject `acks=all` writes during each restart.
:::

### Step 1: Check the state {#step-1}

Set the variables. `KEY` is the `topologyKey` that your current rules use. If the broker and ZooKeeper rules use different keys, set `KEY` again before you patch each one.

```bash
NS=<namespace>
NAME=<instance>
KEY=topology.kubernetes.io/zone

BROKER_POOL=$(kubectl -n "$NS" get kafkanodepool -l strimzi.io/cluster="$NAME" -o name | sed -n 's#.*/\(broker-.*\)#\1#p')
CONTROLLER_POOL="controller-${BROKER_POOL#broker-}"
echo "$BROKER_POOL $CONTROLLER_POOL"
```

```bash
kubectl -n "$NS" get kafkas.kafka.strimzi.io "$NAME" \
  -o jsonpath='{.metadata.annotations.strimzi\.io/kraft}{" "}{.status.kafkaMetadataState}{"\n"}'
kubectl get nodes -L "$KEY"
```

Continue only if:

- The first command prints `migration ZooKeeper`. In any other state, stop and contact support.
- The schedulable nodes cover at least as many `KEY` values as there are controllers.

Show the custom rules. A line needs correction only if it contains `requiredDuringSchedulingIgnoredDuringExecution`. An empty line means that the default rule applies:

```bash
kubectl -n "$NS" get rdskafka "$NAME" \
  -o jsonpath='kafka: {.spec.kafka.template.pod.affinity.podAntiAffinity}{"\n"}zookeeper: {.spec.zookeeper.template.pod.affinity.podAntiAffinity}{"\n"}'
```

Define a check for under-replicated partitions. It uses the broker's own certificate, so it works with any listener or authentication setting:

```bash
under_replicated() {
  kubectl -n "$NS" exec "$1" -c kafka -- bash -c '
    f=/tmp/check.properties; umask 077
    { echo security.protocol=SSL; echo ssl.endpoint.identification.algorithm=
      sed -n "s/^listener\.name\.replication-9091\.\(ssl\.[kt][a-z]*store\.\)/\1/p" /tmp/strimzi.properties; } > $f
    KAFKA_HEAP_OPTS=-Xmx256m /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9091 \
      --command-config $f --describe --under-replicated-partitions
    echo "exit=$?"; rm -f $f'
}

under_replicated "$NAME-$BROKER_POOL-0"
```

The result must be `exit=0` with no `Topic:` lines.

### Step 2: Correct the rules {#step-2}

Define the corrected rules once, so that the same content is used everywhere. `zookeeper_rule` is needed only in the special cases described later:

```bash
rule() {   # $1: broker or controller
  cat <<EOF
{"pod":{"affinity":{"podAntiAffinity":{"requiredDuringSchedulingIgnoredDuringExecution":[
  {"topologyKey":"$KEY","labelSelector":{"matchLabels":{
    "app.kubernetes.io/name":"kafka",
    "strimzi.io/cluster":"$NAME",
    "strimzi.io/kind":"Kafka",
    "strimzi.io/name":"$NAME-kafka",
    "strimzi.io/$1-role":"true"}}}]}}}}
EOF
}

zookeeper_rule() {
  cat <<EOF
{"pod":{"affinity":{"podAntiAffinity":{"requiredDuringSchedulingIgnoredDuringExecution":[
  {"topologyKey":"$KEY","labelSelector":{"matchLabels":{
    "app.kubernetes.io/name":"zookeeper",
    "strimzi.io/cluster":"$NAME",
    "strimzi.io/kind":"Kafka",
    "strimzi.io/name":"$NAME-zookeeper"}}}]}}}}
EOF
}
```

The patches below replace the whole `requiredDuringSchedulingIgnoredDuringExecution` list. If your current list has other terms that you need, add them to the functions.

**Broker rule.** Skip this part and step 3 if the `kafka` line in step 1 needs no correction, or if its selector already contains `strimzi.io/broker-role`.

1. Patch the broker node pool before you change `RdsKafka`:

   ```bash
   kubectl -n "$NS" patch kafkanodepool "$BROKER_POOL" --type=merge \
     -p "{\"spec\":{\"template\":$(rule broker)}}"
   ```

2. Wait until the rule with `strimzi.io/broker-role` appears for every broker:

   ```bash
   kubectl -n "$NS" get strimzipodset "$NAME-$BROKER_POOL" \
     -o jsonpath='{range .spec.pods[*]}{.metadata.name}{" "}{.spec.affinity.podAntiAffinity}{"\n"}{end}'
   ```

   This normally takes a few seconds. If the controllers became `Pending` only recently, the operator can still be waiting for them, and the rule appears after up to about 10 minutes. Do not restart brokers before the rule appears, or they come back with the old rule.

3. Make the same change in `RdsKafka`. Otherwise the operator restores the old rule after the migration:

   ```bash
   kubectl -n "$NS" patch rdskafka "$NAME" --type=merge \
     -p "{\"spec\":{\"kafka\":{\"template\":$(rule broker)}}}"
   ```

**Controller rule.** Skip this part if the `zookeeper` line in step 1 needs no correction.

1. Patch `RdsKafka`. The operator applies this part to the controller node pool automatically:

   ```bash
   kubectl -n "$NS" patch rdskafka "$NAME" --type=merge \
     -p "{\"spec\":{\"zookeeper\":{\"template\":$(rule controller)}}}"
   ```

2. Wait until the rule with `strimzi.io/controller-role` appears for every controller. The same waiting time applies:

   ```bash
   kubectl -n "$NS" get strimzipodset "$NAME-$CONTROLLER_POOL" \
     -o jsonpath='{range .spec.pods[*]}{.metadata.name}{" "}{.spec.affinity.podAntiAffinity}{"\n"}{end}'
   ```

### Step 3: Restart the brokers one at a time {#step-3}

Run this for broker `0`, then repeat it for each remaining broker:

```bash
POD="$NAME-$BROKER_POOL-0"
kubectl -n "$NS" delete pod "$POD"
sleep 5
kubectl -n "$NS" wait pod/"$POD" --for=condition=Ready --timeout=300s
under_replicated "$POD"
```

Move on only when the pod is `Ready` and `under_replicated` returns `exit=0` with no `Topic:` lines. Repeat the check if partitions are still catching up.

### Step 4: Recreate the Pending controllers {#step-4}

```bash
kubectl -n "$NS" delete pod -l strimzi.io/pool-name="$CONTROLLER_POOL" \
  --field-selector=status.phase=Pending
kubectl -n "$NS" get pod -l strimzi.io/pool-name="$CONTROLLER_POOL" -o wide
```

Repeat the second command until all controllers are `Running`, which normally takes less than a minute.

The deleted pods have never started and hold no data. Recreating them gives them the corrected rule and makes the scheduler retry at once instead of after about 5 minutes.

### Step 5: Verify {#step-5}

The migration continues automatically:

```bash
kubectl -n "$NS" get rdskafka "$NAME" -w \
  -o custom-columns='NAME:.metadata.name,MODE:.spec.mode,PHASE:.status.phase,MIGRATION:.status.migration'
```

Wait for `PHASE=Active` and `MIGRATION=KRaft`, then check that brokers and controllers are each spread as intended:

```bash
kubectl -n "$NS" get pod -l strimzi.io/name="$NAME-kafka" -o wide -L strimzi.io/controller-role
under_replicated "$NAME-$BROKER_POOL-0"
```

Finish with [Verification and Cleanup](https://docs.alauda.io/kafka/4.4/how_to/50-migrate-to-kraft.html#verification-and-cleanup) in the migration guide.

### If the migration still does not continue {#still-stalled}

- **The `Kafka` status shows `An error while trying to determine the quorum leader id`.** A controller started with an outdated pod definition, and the operator cannot restart it in this state. This happens when step 4 is skipped, or when some controllers were already running before the rule was corrected. Delete the controller pods one at a time, and wait for each to become `Ready`.
- **Controllers are still `Pending` with `didn't satisfy existing pods anti-affinity rules`, although all brokers have the new rule.** Check the rule on the running ZooKeeper pods:

  ```bash
  kubectl -n "$NS" get pod -l strimzi.io/name="$NAME-zookeeper" \
    -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.spec.affinity.podAntiAffinity}{"\n"}{end}'
  ```

  The rule rejects controllers if its selector contains `strimzi.io/controller-role`, or if it is not limited to ZooKeeper pods by `app.kubernetes.io/name: zookeeper` or `strimzi.io/name: <instance>-zookeeper`. Correct it on the `Kafka` resource, wait until all ZooKeeper pods have restarted with the new rule, and repeat step 4:

  ```bash
  kubectl -n "$NS" patch kafkas.kafka.strimzi.io "$NAME" --type=merge \
    -p "{\"spec\":{\"zookeeper\":{\"template\":$(zookeeper_rule)}}}"
  ```

## Prevention {#prevention}

Correct custom rules before or together with the start of the migration:

1. Set `NS`, `NAME`, and `KEY`, and show the custom rules of the instance as in [step 1](#step-1). If neither line needs correction, migrate as described in the migration guide.

2. Define `rule` and `zookeeper_rule` as in [step 2](#step-2).

3. If the selector in the `zookeeper` line is not limited to ZooKeeper pods by `app.kubernetes.io/name: zookeeper` or `strimzi.io/name: <instance>-zookeeper`, correct it first:

   ```bash
   kubectl -n "$NS" patch rdskafka "$NAME" --type=merge \
     -p "{\"spec\":{\"zookeeper\":{\"template\":$(zookeeper_rule)}}}"
   ```

4. Make sure that the operator has finished all earlier changes to the instance:

   ```bash
   kubectl -n "$NS" get rdskafka "$NAME" -o jsonpath='{.status.phase}{"\n"}'
   kubectl -n "$NS" get kafkas.kafka.strimzi.io "$NAME" \
     -o jsonpath='{.metadata.generation}{" "}{.status.observedGeneration}{"\n"}'
   ```

   Continue only when the phase is `Active` **and** the two numbers are equal. `Active` alone is not enough: after several changes in a row, it can appear while pods are still being restarted. If the migration starts at that moment, the operator recreates the old broker pods, which cannot start, and all brokers stay down for several minutes.

5. Start the migration with one patch that also sets the role-scoped rules. Leave out the `kafka` or `zookeeper` part if its line needs no correction:

   ```bash
   kubectl -n "$NS" patch rdskafka "$NAME" --type=merge \
     -p "{\"spec\":{\"mode\":\"KRaft\",\"kafka\":{\"template\":$(rule broker)},\"zookeeper\":{\"template\":$(rule controller)}}}"
   ```

:::warning
Do not set the controller rule on `spec.zookeeper.template` in a separate patch before the migration. The running ZooKeeper pods would restart with it and block the controllers themselves. In a single patch, the ZooKeeper pods keep their old rule until they are removed.
:::

## Related Information {#related-information}

- [Migrate Legacy Clusters to KRaft and Kafka 4.2](https://docs.alauda.io/kafka/4.4/how_to/50-migrate-to-kraft.html)
- [Kubernetes: Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
