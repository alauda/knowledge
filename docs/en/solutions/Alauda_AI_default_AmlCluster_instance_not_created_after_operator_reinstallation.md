---
kind:
  - Troubleshooting
products:
  - Alauda AI
ProductsVersion: []
---

# Alauda AI default AmlCluster instance is not created after operator reinstallation

## Issue

After the Alauda AI operator is reinstalled, the operator is present but the `default` `AmlCluster` instance and its related components are not created automatically. The subscription and CSV can be present while `kubectl get amlcluster -A` returns no resources.

## Root Cause

When the `default` instance is manually deleted, the operator creates the `amlcluster-uninstalled` ConfigMap as a marker. The marker prevents the operator from automatically recreating the `default` instance. Reinstalling the operator does not remove this marker, so only the operator is deployed.

## Resolution

1. Confirm that the subscription is present and that no `AmlCluster` instance exists:

   ```bash
   kubectl get csv,subscription -A
   kubectl get amlcluster -A
   ```

   `No resources found` for `amlcluster` with a normally created subscription indicates that the instance is missing.

2. Find the uninstall marker:

   ```bash
   kubectl get configmap -A | grep amlcluster-uninstalled
   ```

3. Confirm that the ConfigMap is the marker left by deleting the previous default instance, then remove it:

   > **Warning:** Deleting this ConfigMap allows the operator to create the `default` `AmlCluster` instance and its related components. Only delete it when the `default` instance was intentionally removed and should be recreated. To roll back, recreate the marker ConfigMap with the same name and namespace to suppress automatic recreation again.

   ```bash
   kubectl delete configmap amlcluster-uninstalled -n <namespace>
   ```

4. Wait for the operator to create the instance and verify it:

   ```bash
   kubectl get amlcluster -A
   kubectl get pods -A | grep -i aml
   ```

## Diagnostic Steps

- `kubectl get csv,subscription -A` shows the subscription and CSV, but `kubectl get amlcluster -A` shows no resources: the operator installation itself is present but the instance is missing.
- `kubectl get configmap -A | grep amlcluster-uninstalled` returns the marker ConfigMap: the marker is preventing automatic creation.
- After the marker is removed, an `AmlCluster` named `default` should appear. If it does not, inspect the operator logs and the CSV status instead of deleting unrelated ConfigMaps:

  ```bash
  kubectl get pods -A | grep -i operator
  kubectl logs -n <operator-namespace> <operator-pod>
  ```
