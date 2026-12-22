---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.3.2
  - 4.5.1
---

# Upgrade guide steps Set the Rollout Settings and Kubelet Patch File do not apply to Non-Alauda OS clusters on ACP

## Issue

During an upgrade of a cluster whose nodes run a Non-Alauda OS, for example from ACP 4.3.2 to 4.5.1, the upgrade guide steps **Set the Rollout Settings** and **Kubelet Patch File** cannot be completed as written:

- The resources named in the **Set the Rollout Settings** step are not found. `kubectl get kubeadmcontrolplane` returns `error: the server doesn't have a resource type "kubeadmcontrolplane"`, and `kubectl get machinedeployment` returns `No resources found`.
- The **Kubelet Patch File** step asks which Secret has to be modified to add the kubelet patch.

## Root Cause

### Cause 1: KubeadmControlPlane and MachineDeployment exist only on clusters whose nodes run Alauda OS

`KubeadmControlPlane` and `MachineDeployment` are Cluster API resources of clusters whose nodes run Alauda OS, where Kubernetes is rolled out by replacing nodes. A Non-Alauda OS cluster has mutable nodes, and its Distribution Version upgrade upgrades Kubernetes in place on the existing nodes. Such a cluster has no `KubeadmControlPlane` or `MachineDeployment` objects, so the **Set the Rollout Settings** step and the **Kubelet Patch File** step of the Alauda OS Kubernetes upgrade procedure do not apply to it. The Kubelet Patch File is only read for verification on a Non-Alauda OS cluster; no Secret has to be edited by hand for it.

## Resolution

### Cause 1: KubeadmControlPlane and MachineDeployment exist only on clusters whose nodes run Alauda OS

1. Confirm that the cluster is a Non-Alauda OS cluster without immutable nodes:

   ```bash
   kubectl api-resources | grep -E 'kubeadmcontrolplane|machinedeployment'
   ```

   For this cause the command prints no `kubeadmcontrolplane` or `machinedeployment` resource.

2. Skip the **Set the Rollout Settings** and **Kubelet Patch File** steps. Do not create `KubeadmControlPlane` or `MachineDeployment` objects, and do not edit a Secret for the kubelet patch.

3. Follow the Non-Alauda OS tab of the upgrade guide and check the two node prerequisites: the kernel version and cgroup v2.

   ```bash
   uname -r
   stat -fc %T /sys/fs/cgroup/
   ```

   Expected: a kernel version of `5.8` or later that is also within the supported operating system and kernel matrix for the target release, and `cgroup2fs` from the `stat` command.

4. Continue the upgrade with the Non-Alauda OS procedure of the upgrade guide.

## Diagnostic Steps

1. Check which cluster API resources the cluster has:

   ```bash
   kubectl api-resources | grep -E 'kubeadmcontrolplane|machinedeployment'
   ```

   - No `kubeadmcontrolplane` or `machinedeployment` line: Non-Alauda OS cluster with mutable nodes, and the two steps do not apply. Continue with Cause 1.
   - Both resources are listed: Alauda OS cluster; follow the Alauda OS Kubernetes upgrade procedure instead.

2. Check the Non-Alauda OS node prerequisites on the nodes to be upgraded:

   ```bash
   uname -r
   stat -fc %T /sys/fs/cgroup/
   ```

   Expected: kernel `5.8` or later and `cgroup2fs`. A kernel earlier than `5.8` or a different cgroup filesystem type has to be corrected on the nodes before the upgrade.
