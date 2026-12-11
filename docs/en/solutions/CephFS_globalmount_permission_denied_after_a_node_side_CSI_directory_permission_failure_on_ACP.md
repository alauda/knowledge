---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.2.x
---

# CephFS mount fails with `globalmount: permission denied` on ACP

## Issue

On ACP 4.2, an application Pod fails to mount a CephFS PVC even though the Ceph cluster is healthy. The event reports an error such as:

```text
MountVolume.SetUp failed: rpc error: code = Internal desc = lstat /var/lib/kubelet/plugins/kubernetes.io/csi/rook-ceph.cephfs.csi.ceph.com/.../globalmount: permission denied
```

The failure occurs on a node whose node-side CephFS CSI mount directory has abnormal permissions. The `csi-cephfsplugin` log reports the same `lstat .../globalmount: permission denied` error.

## Root Cause

### Cause 1: the node-side CephFS CSI directory has abnormal permissions

The CephFS CSI directory on the affected node cannot be accessed normally. The existing `globalmount` entry is unreadable, so the CSI plugin cannot stat it while setting up the volume. Ceph cluster health alone does not validate the permissions of this node-side mount path.

## Resolution

### Cause 1: the node-side CephFS CSI directory has abnormal permissions

1. Confirm that the failure is on the node where the application Pod is scheduled and collect the event and CSI log:

```bash
kubectl -n <namespace> describe pod <pod-name>
kubectl -n rook-ceph logs <csi-cephfsplugin-pod> --all-containers | grep -F 'globalmount'
```

2. On the affected node, check the CephFS CSI directory named in the event:

```bash
ls -ld /var/lib/kubelet/plugins/kubernetes.io/csi/rook-ceph.cephfs.csi.ceph.com
ls -ld /var/lib/kubelet/plugins/kubernetes.io/csi/rook-ceph.cephfs.csi.ceph.com/*/globalmount
```

If the directory or `globalmount` entry returns `Permission denied` or displays unknown ownership and mode fields, continue with this procedure.

3. Move the application Pod to another suitable node using the workload's normal scheduling or maintenance procedure. Wait until the old `globalmount` is fully unmounted.

> **Warning:** Moving the Pod interrupts or relocates the application workload and can affect its availability. Precondition: the `globalmount: permission denied` signature is confirmed on the current node and the workload can run on another suitable node. Rollback: return the workload to its original node only after the old mount has been released.

> **Warning:** Moving the Pod back causes another workload relocation and mount operation. Precondition: the old `globalmount` has fully unmounted and the original node is Ready; otherwise the same mount failure can recur. Rollback: move the workload to the alternate suitable node again if the remount fails.

4. Move the application Pod back to the original node. The CSI mount directory and `globalmount` entry are recreated during the new mount.

5. Verify that the Pod mounts the PVC and that the event and CSI logs no longer report the `globalmount` permission error:

```bash
kubectl -n <namespace> get pod <pod-name> -o wide
kubectl -n <namespace> describe pod <pod-name>
kubectl -n rook-ceph logs <csi-cephfsplugin-pod> --all-containers | grep -F 'globalmount'
```

## Diagnostic Steps

- `ceph -s` reports a healthy cluster, but the application event contains `lstat .../globalmount: permission denied`: inspect the node-side path rather than treating this as a Ceph health failure.
- `ls -ld` on the affected node returns `Permission denied`, or the `globalmount` entry displays `d????????? ? ? ? ?`: the node-side CSI directory is abnormal.
- The `csi-cephfsplugin` log repeats `stat failed: lstat .../globalmount: permission denied` and returns a gRPC `Internal` error: the CSI plugin is failing at the same node-side path.
- If the path is accessible and the CSI log has a different error, do not move the Pod using this procedure; investigate the reported error instead.
