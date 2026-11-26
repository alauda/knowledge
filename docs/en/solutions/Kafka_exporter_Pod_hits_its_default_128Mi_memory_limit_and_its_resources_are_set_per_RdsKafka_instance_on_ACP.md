---
kind:
  - Troubleshooting
products:
  - Alauda Application Services
ProductsVersion:
  - 4.1.x
---

# Kafka exporter Pod hits its default 128Mi memory limit and its resources are set per RdsKafka instance on ACP

## Issue

A Kafka instance created in Data Services runs a Kafka exporter Pod next to its brokers (`<instance>-kafka-exporter-<suffix>`, label `app.kubernetes.io/name: kafka-exporter`). The exporter's default resources are low: requests and limits are both `256m` CPU and `128Mi` memory. Under load the exporter easily reaches its limit, and its restart count keeps growing while the Pod shows `Running`.

Administrators then ask how to raise the exporter's CPU and memory, and whether there is one place to change the default exporter memory for every Kafka instance.

## Root Cause

### Cause 1: the exporter resources come from each instance's kafkaExporter.resources

The Kafka exporter is a Deployment that the Kafka operator stack (the `RdsKafka` operator and Strimzi) creates and reconciles for each instance. Its CPU and memory come from the `kafkaExporter.resources` block of that instance's `RdsKafka` resource, which defaults to:

```yaml
kafkaExporter:
  resources:
    limits:
      cpu: 256m
      memory: 128Mi
    requests:
      cpu: 256m
      memory: 128Mi
```

There is currently no global setting that changes the exporter resources of all Kafka instances at once. Each instance has to be changed on its own `RdsKafka` resource. A change made directly on the exporter Deployment is overwritten when the operator reconciles it.

## Resolution

### Cause 1: the exporter resources come from each instance's kafkaExporter.resources

Repeat these steps for every Kafka instance whose exporter needs more resources.

1. On the cluster that runs the Kafka instance, list the instances:

   ```bash
   kubectl get rdskafka -A
   ```

2. Show the current exporter block of the instance:

   ```bash
   kubectl -n <namespace> get rdskafka <instance> -o yaml | grep -n -A12 'kafkaExporter:'
   ```

   Expected: a `kafkaExporter` block with `resources.limits` and `resources.requests` of `256m` / `128Mi` on an instance that still uses the defaults. Note where the block sits in the spec; edit it in that place.

3. Edit the instance and raise only the values under `kafkaExporter.resources`. Choose the new values from the exporter's real usage (Diagnostic Steps, step 2) with headroom:

   ```bash
   kubectl -n <namespace> edit rdskafka <instance>
   ```

   ```yaml
   kafkaExporter:
     resources:
       limits:
         cpu: <cpu>
         memory: <memory>
       requests:
         cpu: <cpu>
         memory: <memory>
   ```

   > **Warning:** Saving the change recreates the exporter Pod, so Kafka exporter metrics (for example consumer group lag) have a short gap. Make the change only on the exporter block. Before saving, keep a copy with `kubectl -n <namespace> get rdskafka <instance> -o yaml > rdskafka-<instance>.backup.yaml`; to roll back, set the previous values in the same block again. After saving, confirm that the broker Pods kept their age (step 4).

4. Wait for the operator to reconcile, then confirm the new resources on the exporter Pod and that the brokers did not restart:

   ```bash
   kubectl -n <namespace> get pod -l app.kubernetes.io/name=kafka-exporter \
     -o custom-columns='POD:.metadata.name,REQ:.spec.containers[*].resources.requests,LIM:.spec.containers[*].resources.limits,RESTARTS:.status.containerStatuses[*].restartCount'
   kubectl -n <namespace> get pod | grep <instance>
   ```

   Expected: the exporter Pod is new, shows the values you set, and its restart count starts again from `0`.

5. Do not edit the `<instance>-kafka-exporter` Deployment or the generated Strimzi `Kafka` resource to change these values; the operator puts the `RdsKafka` values back.

## Diagnostic Steps

1. Read the exporter Pod's resources, restart count and last termination reason:

   ```bash
   kubectl -n <namespace> get pod -l app.kubernetes.io/name=kafka-exporter \
     -o jsonpath='{range .items[*]}{.metadata.name}{" req="}{.spec.containers[*].resources.requests}{" lim="}{.spec.containers[*].resources.limits}{" restarts="}{.status.containerStatuses[*].restartCount}{" last="}{.status.containerStatuses[*].lastState.terminated.reason}{"\n"}{end}'
   ```

   Requests and limits of `256m` / `128Mi`, a growing restart count, and `last=OOMKilled` show that the exporter is restarted at its memory limit.

2. Compare the exporter's real usage with its limit (needs the metrics API):

   ```bash
   kubectl -n <namespace> top pod -l app.kubernetes.io/name=kafka-exporter
   ```

   Memory close to `128Mi` or CPU close to `256m` confirms that the limit is too low for this instance.

3. Confirm that the exporter is owned by the operator, so the change belongs on the `RdsKafka` resource and not on the Deployment:

   ```bash
   kubectl -n <namespace> get deploy -l app.kubernetes.io/name=kafka-exporter \
     -o custom-columns='NAME:.metadata.name,OWNER:.metadata.ownerReferences[*].kind'
   ```

   Expected: an owner of kind `Kafka`, the Strimzi resource generated from the `RdsKafka` instance.
