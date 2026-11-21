---
kind:
  - Troubleshooting
products:
  - Alauda Application Services
ProductsVersion: []
---

# Kafka instance has no Data Synchronization tab, or data sync is needed on a Kafka 2.8 instance on ACP

## Issue

The Kafka documentation (version 4.1) describes **Data Synchronization**, which replicates data into a Kafka instance with MirrorMaker2, but the feature cannot be found on an instance:

- The detail page of a Kafka 3.8 instance has no **Data Synchronization** tab. This is seen on an instance in ZooKeeper mode and raises the question whether only KRaft mode supports the feature.
- It is not clear whether the feature works only with Kafka 3.8 or also with Kafka 2.x versions such as 2.8.

## Root Cause

### Cause 1: the data sync switch of the instance is not enabled

The **Data Synchronization** tab is shown only when the data sync switch is turned on in the advanced configuration of the instance. While the switch is off, the tab is hidden, whatever the mode of the instance.

Data sync is supported on Kafka 3.8 in both ZooKeeper mode and KRaft mode. It has been tested mainly in KRaft mode; ZooKeeper mode has not been fully verified, so KRaft mode is the recommended mode for instances that use data sync.

### Cause 2: the instance runs Kafka 2.8

Data sync is not supported on Kafka 2.8 instances. Enabling a switch does not add the feature to such an instance.

## Resolution

### Cause 1: the data sync switch of the instance is not enabled

1. Open the Kafka instance in the console and edit its advanced configuration.
2. Turn on the data sync switch and save.

   > **Warning:** Saving a changed instance configuration can trigger a rolling restart of the broker Pods, during which clients reconnect. Make the change only on the instance that needs data sync, and in a window in which a broker restart is acceptable. To roll back, turn the switch off again and save.

3. Refresh the instance detail page. The **Data Synchronization** tab is shown.
4. For a production instance that uses data sync, prefer an instance in KRaft mode, because ZooKeeper mode has not been fully verified with this feature.

### Cause 2: the instance runs Kafka 2.8

Data sync cannot be used on a Kafka 2.8 instance. To use it, the instance that takes part in the synchronization has to run Kafka 3.8; KRaft mode is recommended (see Cause 1).

## Diagnostic Steps

1. Read the version and mode of the instance:

   ```bash
   kubectl -n <namespace> get rdskafka <instance> -o jsonpath='{.spec.version}{" "}{.spec.mode}{"\n"}'
   ```

   - A `2.8` version (for example `2.8.2`): Cause 2.
   - A `3.8` version: go on with step 2. `KRaft` in the second field means the instance runs in KRaft mode.

2. In the console, open the advanced configuration of the instance and check the data sync switch.

   - Switch off and no **Data Synchronization** tab: Cause 1.
   - Switch on and the tab still missing after a page refresh: this article does not cover it.
