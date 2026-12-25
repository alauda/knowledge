---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.12.x
  - 4.0.x
  - 4.1.x
  - 4.2.x
  - 4.3.x
---

# Multus plugin stuck Deleting or many Error and Evicted Pods left after a node disk filled on ACP

## Issue

A node filesystem on Alauda Container Platform filled up, kubelet evicted Pods, and after the disk was freed something still looks wrong:

- The Multus cluster plugin moved to `Uninstalling` or `Deleting` although nobody requested an uninstall. Its `ModuleInfo` stays `Deleting` even when the Multus Pods are Running again.
- `kubectl get pod -A -o wide` shows many Pods in `Error`, `Evicted`, `ContainerStatusUnknown`, or `Completed` with a non-zero exit code (often `137`) on one node, and `crictl ps -a` on the node lists many `Exited` containers. An inspection report or a "the node has a lot of Error containers" report lists them.
- One Pod on the node can be neither restarted nor stopped from the console.

Related article: [Node disk alert or DiskPressure eviction: finding what filled the node on ACP](./Node_disk_alert_or_DiskPressure_eviction_finding_what_filled_the_node_on_ACP.md) (finding and freeing the full filesystem, which comes first).

## Root Cause

### Cause 1: the Multus AppRelease is stuck Deleting with health timed out waiting for the condition

After the node disk filled and the Multus Pod was evicted, the Multus cluster plugin moved to `Uninstalling` / `Deleting`. `kubectl describe ars -n cpaas-system multus` shows `auto-recycle: true`, the finalizer `finalizers.apprelease`, and a health condition `timed out waiting for the condition`. The Multus Pods can already be Running again while the `ModuleInfo` stays `Deleting`. Why the plugin moved to deletion is not established; the recovery below restores it.

### Cause 2: Error, Evicted, and ContainerStatusUnknown Pods are records left from the full-disk period

The failed Pods are records from the time the filesystem was full (for example `/var` filled by historical `atop` data). Their controllers have already created replacements, so they are not a current fault, and deleting them has no business impact. Kubelet does not delete failed Pod objects; they stay until someone deletes them or the cluster-wide terminated-Pod garbage collection threshold is reached. The same leftovers appear as inspection findings, for example many `Evicted` ALB Pods on the masters while one ALB Pod per node is Running, or `Evicted` Pods of applications that have since been stopped.

## Resolution

Free the node disk first; see the related article.

### Cause 1: the Multus AppRelease is stuck Deleting with health timed out waiting for the condition

1. Inspect the AppRelease and the module:

   ```bash
   kubectl get ars -A | grep multus
   kubectl describe ars -n cpaas-system multus
   kubectl get moduleinfo | grep -i multus
   ```

2. Save the AppRelease, then edit it. The order matters: set `auto-recycle` to `"false"` before removing the finalizer.

   > **Warning:** Editing `auto-recycle` and `finalizers.apprelease` and then reinstalling Multus drops the extra network attachments of Pods that use Multus until the plugin is installed again. Precondition: the node disk is already free, the AppRelease YAML is saved, and you have a window for Pods that use Multus. Do not remove the finalizer while `auto-recycle` is still `"true"`. Rollback: install the plugin again.

   ```bash
   kubectl get ars -n cpaas-system multus -o yaml > /tmp/multus-ars.before.yaml
   kubectl edit ars -n cpaas-system multus
   ```

   In the editor, change `auto-recycle` from `"true"` to `"false"`, save, then edit again and remove `finalizers.apprelease`.

3. Uninstall the Multus plugin and install it again through the same cluster-plugin path that was used for the original install.
4. Confirm the new Pods are Running and the `ModuleInfo` is no longer `Deleting`:

   ```bash
   kubectl get pod -A | grep -i multus
   kubectl get moduleinfo | grep -i multus
   ```

### Cause 2: Error, Evicted, and ContainerStatusUnknown Pods are records left from the full-disk period

1. List the failed Pods on the node and confirm that their owners have created replacements:

   ```bash
   kubectl get pod -A -o wide --field-selector spec.nodeName=<node>,status.phase=Failed
   kubectl get pod -A --field-selector status.phase=Failed --no-headers | wc -l
   ```

2. Delete them per namespace.

   > **Warning:** Deleting a failed Pod removes its status, exit code, and any logs still available for it. Running workloads are not affected. Precondition: the list contains only Pods in phase `Failed`, logs you still need are saved, and no Job you still have to inspect is in the list. Rollback: none for the deleted records.

   ```bash
   kubectl delete pod -n <namespace> --field-selector status.phase=Failed
   ```

3. Exited containers that remain on the node after the Pod objects are gone can be listed with `crictl ps -a --state exited` and removed with `crictl rm <container-id>` once you no longer need their logs.

For one Pod that cannot be restarted or stopped from the console:

> **Warning:** `kubectl delete pod --force` removes the API object without waiting for the container to stop; the container can keep running on the node until kubelet catches up. Precondition: the Pod belongs to a controller that creates a replacement, `df -hT` on its node shows the disk is no longer full, and you do not need the stuck Pod's final logs. Rollback: none for the deleted record.

```bash
kubectl delete pod -n <namespace> <pod> --force --grace-period=0
kubectl get pod -n <namespace> -o wide | grep <deployment-name>
```

## Diagnostic Steps

1. Confirm the disk is free on the node before acting on leftovers:

   ```bash
   df -hT / /var /var/lib
   kubectl get node <node> -o jsonpath='{range .status.conditions[?(@.type=="DiskPressure")]}{.status}{"\n"}{end}'
   ```

   Expected: usage below the eviction thresholds and `DiskPressure` `False`.

2. Multus `Uninstalling`, or its `ModuleInfo` `Deleting`, on a cluster whose node just ran out of disk: collect `kubectl describe ars -n cpaas-system multus`. `auto-recycle: true`, `finalizers.apprelease`, and `timed out waiting for the condition` match Cause 1.
3. Count Pods in phase `Failed` on the node. Many `Evicted`, `Error`, or `ContainerStatusUnknown` Pods whose controllers already run replacements match Cause 2. A node condition that is unrelated to disk (for example `CIDRNotAvailable`) is not explained by the full disk.
