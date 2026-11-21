---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.12.x
---

# New master node stays in adding state because tke-platform-controller panics on a Cluster without spec.etcd on ACP

## Issue

A master node of a workload (business) cluster is replaced: the old master is deleted in the platform and a new master is added. The new node stays in the adding (`waiting`) state, its Machine resource on the `global` cluster does not progress, and `tke-platform-controller` on the `global` cluster keeps crashing and restarting. Its log shows a panic:

```text
Observed a panic: "invalid memory address or nil pointer dereference" (runtime error: invalid memory address or nil pointer dereference)
[signal SIGSEGV: segmentation violation code=0x1 addr=0x0 ...]
...kubeadm.getClusterConfigurationV1beta2(...)
        .../pkg/platform/provider/baremetal/phases/kubeadm/helper.go:769
...kubeadm.GetKubeadmInitConfig(...)
...baremetal/machine.(*Provider).ensureJoinPhaseControlPlanePrepare(...)
...baremetal/machine.(*Provider).EnsureJoin(...)
...machine.(*Controller).onCreate(...)
```

## Root Cause

### Cause 1: the Cluster resource has no spec.etcd and the master join reads it

When a master joins, `tke-platform-controller` builds the kubeadm configuration for the join from the `clusters.platform.tkestack.io` resource of the workload cluster. On the path for Kubernetes versions below 1.22 (kubeadm configuration `v1beta2`), it reads `spec.etcd.local` of that resource. If `spec.etcd` is not set, the controller dereferences an empty value and panics, restarts, and panics again on the same Machine, so the node never finishes joining.

All of these conditions have to hold at the same time:

- the node being added is a master;
- the `kube-system/kubeadm-certs` Secret does not exist in the workload cluster (kubeadm removes the uploaded certificates about two hours after they are uploaded, so it is normally absent);
- the workload cluster runs Kubernetes below 1.22 (for example 1.21.4);
- `spec.etcd` of its Cluster resource is empty. Clusters that were created, upgraded, or converted in earlier versions can lack this field.

Adding a worker node, or adding a master to a cluster whose Cluster resource has `spec.etcd`, does not reach this code.

## Resolution

### Cause 1: the Cluster resource has no spec.etcd and the master join reads it

Run these commands with the kubeconfig of the `global` cluster. If the Cluster resource is namespaced in your installation, add `-n <namespace>`.

1. Confirm the signature (Diagnostic Steps 1 to 3): the panic stack goes through `getClusterConfigurationV1beta2`, and the Cluster resource of the workload cluster has an empty `spec.etcd`.

2. Back up the Cluster resource:

   ```bash
   kubectl get clusters.platform.tkestack.io <cluster-name> -o yaml > cluster-<cluster-name>-before.yaml
   ```

3. Confirm which etcd the workload cluster uses (Diagnostic Step 4). Local etcd created by kubeadm runs as static Pods `etcd-<node>` on the masters.

4. Fill in `spec.etcd`.

   > **Warning:** The controller uses `spec.etcd` to generate the etcd part of the kubeadm configuration for new masters. Setting `local` on a cluster that uses an external etcd produces a wrong configuration for the join. Do this only when `spec.etcd` is confirmed empty and the etcd type is confirmed. To roll back, remove the field again: `kubectl patch clusters.platform.tkestack.io <cluster-name> --type=json -p '[{"op":"remove","path":"/spec/etcd"}]'`, or compare with the backup from step 2.

   For local etcd created by kubeadm, set the default local configuration:

   ```bash
   kubectl patch clusters.platform.tkestack.io <cluster-name> --type=merge -p '{"spec":{"etcd":{"local":{}}}}'
   ```

   For an external etcd, fill in `spec.etcd.external` with the endpoints and settings of that etcd instead. Do not set `local`.

5. Watch the controller and the node addition:

   ```bash
   kubectl get pods -A | grep tke-platform-controller
   kubectl logs -n <namespace> <tke-platform-controller-pod> -f | grep -E 'panic|nil pointer'
   ```

   Expected: the controller stays `Running`, the same `nil pointer dereference` panic does not appear again, and the new master moves on from the adding state.

If the join then stops at a later step, for example on certificate files that are missing on the new master, troubleshoot that step from the node join log; it is not caused by `spec.etcd`.

## Diagnostic Steps

1. On the `global` cluster, confirm that the controller is crash-looping with this stack:

   ```bash
   kubectl get pods -A | grep tke-platform-controller
   kubectl logs -n <namespace> <tke-platform-controller-pod> --previous | grep -E -A30 'Observed a panic'
   ```

   Expected for this cause: restarts that keep growing, and a stack that contains `getClusterConfigurationV1beta2` and `ensureJoinPhaseControlPlanePrepare`.

2. Find the cluster that is adding a master. The log line printed just before the panic can belong to another worker of the controller and name a different cluster, so check the Cluster resources directly:

   ```bash
   kubectl get clusters.platform.tkestack.io -o custom-columns='NAME:.metadata.name,TYPE:.spec.type,VERSION:.spec.version,ETCD:.spec.etcd'
   kubectl get clusters.platform.tkestack.io <cluster-name> -o jsonpath='{.spec.etcd}{"\n"}'
   ```

   Expected for this cause: the cluster that is adding the master shows `<none>` in the `ETCD` column, and the `jsonpath` command prints an empty line. `TYPE` is `Baremetal` and `VERSION` is below `1.22`.

3. In the workload cluster, check that the uploaded kubeadm certificates are gone:

   ```bash
   kubectl -n kube-system get secret kubeadm-certs
   ```

   Expected for this cause: `Error from server (NotFound): secrets "kubeadm-certs" not found`.

4. In the workload cluster, check the etcd type:

   ```bash
   kubectl -n kube-system get pods -o wide | grep '^etcd-'
   ```

   `etcd-<node>` Pods on the masters mean local etcd (use `local` in Resolution step 4). No etcd Pods in the cluster means etcd runs outside it (use `external`).
