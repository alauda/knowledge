---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Pod stays Pending or keeps being recreated because its nodeSelector pins it to a node with the disk-pressure taint on ACP

## Issue

The Pods of a workload look as if they restart repeatedly, or new Pods stay `Pending`. The Pod events show a scheduling failure caused by a taint, for example:

```text
Warning  FailedScheduling  default-scheduler  0/<n> nodes are available: 1 node(s) had untolerated taint {node.kubernetes.io/disk-pressure: }, <n-1> node(s) didn't match Pod's node affinity/selector.
```

Other workloads schedule normally. The workload has a `nodeSelector` (or a required node affinity) that matches only one node, and the root filesystem or `/var/lib/containerd` of that node is nearly full.

## Root Cause

### Cause 1: the only node the Pod may use is under DiskPressure

When the free space or inodes of the node filesystem (`nodefs`, the kubelet and root filesystem) or the image filesystem (`imagefs`, the containerd storage under `/var/lib/containerd`) fall below the kubelet hard eviction thresholds (`evictionHard`), the kubelet reports the node condition `DiskPressure=True`. Kubernetes then adds the `NoSchedule` taint `node.kubernetes.io/disk-pressure` to the node, and the kubelet starts evicting Pods from it to reclaim space.

A Pod whose `nodeSelector` matches only that node cannot go anywhere else: the taint keeps it out of its own node, and the selector keeps it off every other node. Evicted Pods are replaced by new ones that stay `Pending`, which looks like a Pod that keeps restarting. Raising the Pod's resources or restarting the workload does not help; the node needs free disk space, or the Pod needs another eligible node.

The threshold that sets the taint is the kubelet's `evictionHard` value on that node, not a disk usage alert threshold. Read it from the node instead of assuming a percentage (see Diagnostic Steps).

## Resolution

### Cause 1

1. Find the filesystems that are full on the node:

   ```bash
   df -h / /var/lib/containerd /var/lib/kubelet
   df -i / /var/lib/containerd
   sudo du -xh --max-depth=1 /var/lib/containerd 2>/dev/null | sort -h | tail
   sudo du -xh --max-depth=1 / 2>/dev/null | sort -h | tail
   ```

2. Free space on that node. Remove data that does not belong on it (backups, archives or dumps left on the root filesystem, oversized logs), and remove container images that no Pod uses.

   > **Warning:** `crictl rmi --prune` deletes every image that no container on the node uses. Pods that later start on this node pull those images again, which takes time and fails if the registry is not reachable. Only run it when `/var/lib/containerd` is among the full filesystems and the registry is reachable. There is no undo; the images are pulled again when needed.

   ```bash
   sudo crictl images
   sudo crictl rmi --prune
   ```

   For what fills node disks and how the kubelet reclaims image space, see [Container image garbage collection on ACP nodes](Container_image_garbage_collection_on_ACP_nodes.md).

3. Wait until the kubelet clears the condition and the taint is removed, then check that the Pod is scheduled:

   ```bash
   kubectl get node <node-name> -o jsonpath='{range .status.conditions[?(@.type=="DiskPressure")]}{.status}{" "}{.message}{"\n"}{end}'
   kubectl describe node <node-name> | grep -A3 Taints
   kubectl -n <namespace> get pod -o wide | grep <workload-name>
   ```

   Expected: `DiskPressure` is `False`, the `node.kubernetes.io/disk-pressure` taint is gone, and the Pod is `Running` on the node.

4. If the workload does not have to run on that one node, widen its `nodeSelector` so that more than one node matches, so a single full disk does not stop it again.

   > **Warning:** Changing the `nodeSelector` rolls out new Pods and can move the workload to other nodes. Only when the workload does not depend on that node (for example on its local volumes). Rollback: `kubectl -n <namespace> rollout undo deployment/<workload-name>`.

Do not remove the `node.kubernetes.io/disk-pressure` taint by hand or add a toleration for it: the kubelet sets the taint again while the condition lasts, and Pods placed on a node under DiskPressure are the ones it evicts.

## Diagnostic Steps

1. Read the scheduling events of the Pod:

   ```bash
   kubectl -n <namespace> describe pod <pod-name> | sed -n '/Events/,$p'
   ```

   Expected for this cause: `FailedScheduling` with `untolerated taint {node.kubernetes.io/disk-pressure: }` (older Kubernetes versions print `had taint {node.kubernetes.io/disk-pressure: }, that the pod didn't tolerate`).

2. Show which nodes the Pod is allowed on:

   ```bash
   kubectl -n <namespace> get deploy <workload-name> -o jsonpath='{.spec.template.spec.nodeSelector}{"\n"}'
   kubectl get nodes --show-labels | grep '<label-key>=<label-value>'
   ```

   Expected: only one node matches, and it is the node with the taint.

3. Confirm the condition and the kubelet thresholds on that node:

   ```bash
   kubectl get node <node-name> -o jsonpath='{range .status.conditions[*]}{.type}{" "}{.status}{" "}{.message}{"\n"}{end}'
   kubectl get --raw "/api/v1/nodes/<node-name>/proxy/configz" | jq '.kubeletconfig.evictionHard'
   ```

   Expected: `DiskPressure True`, and the free space that `df` reports for the root filesystem or for `/var/lib/containerd` is below the `nodefs.available` or `imagefs.available` threshold of `evictionHard`.

4. If the event names a different taint (for example `node.kubernetes.io/unreachable` or a custom taint), or the selector matches several nodes, this cause does not apply.
