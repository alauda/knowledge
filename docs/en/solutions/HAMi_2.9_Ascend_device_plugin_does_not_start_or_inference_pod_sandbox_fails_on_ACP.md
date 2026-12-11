---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# HAMi 2.9 Ascend device plugin does not start or inference Pods fail to create a sandbox on ACP

## Issue

During a HAMi 2.9.0 installation, the `hami-ascend-device-plugin` Pod does not start. After the installation is corrected, accelerator resources may still be absent from the platform interface, or an inference Pod may fail with:

```text
FailedCreatePodSandBox: Failed to create pod sandbox: rpc error: code = Unknown desc = failed to get sandbox runtime: no runtime for "ascend" is configured
```

## Root Cause

### Cause 1: HAMi 2.8 instructions or a previously installed device plugin are still being used

Using the HAMi 2.8 installation procedure for HAMi 2.9 can leave an incompatible device-plugin deployment in the cluster. A device plugin installed outside the platform can also remain after an uninstall. The old plugin can leave `hami-ascend-device-plugin` using version `1.2.0`, and installing version `1.4.1` can then fail schema validation when `nodeConfig.nodes[0]` is supplied as a string instead of an object.

### Cause 2: The extended-resource ConfigMap has not been created

HAMi can install successfully while the platform interface has no accelerator resources to offer. The extended-resource definitions must be registered in the ConfigMap described by the ACP accelerator resource-quota documentation before those resources are displayed.

### Cause 3: The Ascend container runtime is not configured

An inference Pod can be scheduled and bound but fail during sandbox creation when containerd has no runtime named `ascend`. The Ascend Docker Runtime must be installed and configured for the container runtime used by the cluster.

## Resolution

### Cause 1: HAMi 2.8 instructions or a previously installed device plugin are still being used

1. Confirm that the cluster is using the HAMi 2.9 installation procedure and identify old device-plugin workloads and Helm releases:

   ```bash
   kubectl get pods -A | grep -iE 'hami|ascend|device-plugin'
   helm list -A | grep -iE 'hami|ascend|device-plugin'
   ```

2. Remove the previously installed, non-platform device plugin using the same package manager and release name that installed it. Do not remove the platform HAMi release. If the old plugin is a Helm release, the command has this form:

   > **Warning:** Removing a device plugin stops the plugin from advertising its accelerator resources, and inference Pods that require those resources can remain Pending. Only remove the non-platform release confirmed to be the leftover plugin. Roll back by reinstalling that release with its original values if it is still required.

   ```bash
   helm uninstall <old-device-plugin-release> -n <namespace>
   ```

3. Redeploy HAMi by following the HAMi 2.9 installation procedure. When installing the Ascend device plugin, use the chart schema's object form for every `nodeConfig.nodes` entry; do not provide a node as a plain string. Confirm that the old `1.2.0` plugin is gone and that the intended plugin starts.

### Cause 2: The extended-resource ConfigMap has not been created

1. Create the extended-resource ConfigMap specified by the ACP accelerator resource-quota documentation. Use the resource definitions for the installed HAMi Ascend device plugin.

   ```bash
   kubectl apply -f <hami-ascend-extended-resource-configmap>.yaml
   ```

2. Confirm that the ConfigMap exists and reopen the accelerator selection page:

   ```bash
   kubectl get configmap -A | grep -iE 'hami|ascend|resource'
   ```

### Cause 3: The Ascend container runtime is not configured

1. Install and configure Ascend Docker Runtime for the cluster's container runtime by following the Ascend manual installation procedure.

2. Verify that the runtime is configured before retrying the inference workload. The exact configuration file depends on the container runtime and the installation procedure used:

   ```bash
   crictl info | grep -i ascend
   ```

3. Retry the inference Pod and confirm that its sandbox is created and the Pod starts.

## Diagnostic Steps

1. Check the device-plugin Pod. `CrashLoopBackOff`, exit code `255`, or image version `1.2.0` points to Cause 1.

   ```bash
   kubectl get pods -A | grep -iE 'hami-ascend-device-plugin|ascend-device-plugin'
   kubectl describe pod -n <namespace> <device-plugin-pod>
   ```

2. If the HAMi installation is successful but accelerator resources cannot be selected in the interface, check for the extended-resource ConfigMap. A missing ConfigMap points to Cause 2.

   ```bash
   kubectl get configmap -A | grep -iE 'hami|ascend|resource'
   ```

3. If the inference Pod is bound but its events contain `no runtime for "ascend" is configured`, the missing Ascend runtime is Cause 3.

   ```bash
   kubectl describe pod -n <namespace> <inference-pod>
   ```

4. If installation reports `values don't meet the specifications of the schema` and `at '/nodeConfig/nodes/0': got string, want object`, correct the node configuration shape rather than retrying the same values.
