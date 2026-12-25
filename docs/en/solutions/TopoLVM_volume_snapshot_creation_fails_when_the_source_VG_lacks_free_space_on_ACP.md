---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# TopoLVM volume snapshot creation fails when the source VG lacks free space on ACP

## Issue

Creating a `VolumeSnapshot` for a PVC backed by TopoLVM fails with an event such as:

```text
Failed to check and update snapshot content: failed to take snapshot
```

The node may appear to have local storage available, but the TopoLVM CSI driver checks free space in the volume group (VG) that contains the source PVC before creating the snapshot.

## Root Cause

### Cause 1: the source VG has less raw free space than the source PVC capacity

Before creating the snapshot, TopoLVM requires the source VG's raw free space to be at least the total capacity of the source PVC. For example, a `500Gi` PVC cannot pass the pre-check when its VG has only about `490Gi` free. The check is against the VG containing the source volume, not the free space shown on another node or in another storage pool.

### Cause 2: TopoLVM snapshots are node-local and VG-local

A TopoLVM volume is backed by node-local LVM storage. The snapshot must be created on the same storage node and in the same VG as its source PVC. It cannot be placed on another local-storage node to use that node's free space.

## Resolution

### Cause 1: the source VG has less raw free space than the source PVC capacity

1. Find the PV used by the PVC and the node affinity that identifies the storage node:

```bash
kubectl -n <namespace> get pvc <pvc> -o jsonpath='{.spec.volumeName}{"\n"}'
kubectl get pv <pv-name> -o jsonpath='{.spec.csi.driver}{"\n"}{.spec.nodeAffinity}{"\n"}'
```

2. On the node selected by the PV, compare the source PVC capacity with the VG's free space:

```bash
kubectl -n <namespace> get pvc <pvc> -o jsonpath='{.status.capacity.storage}{"\n"}'
pvs
vgs
lvs
```

The VG's raw free space must be at least the source PVC's total capacity. If it is lower, make sufficient free space available in that same VG before retrying the snapshot, using the storage team's approved local-storage expansion or cleanup procedure.

3. Retry the snapshot only after the source VG passes the pre-check:

```bash
kubectl -n <namespace> get volumesnapshot <snapshot>
kubectl -n <namespace> describe volumesnapshot <snapshot>
```

### Cause 2: TopoLVM snapshots are node-local and VG-local

Keep the source PVC and its snapshot on the source node and VG. Do not attempt to satisfy the pre-check with free space on another TopoLVM node. If that node and VG cannot provide the required free space, use an approved data-migration or backup method to move the data to storage that supports the required operation; a TopoLVM snapshot itself cannot be relocated across nodes.

## Diagnostic Steps

- The `VolumeSnapshot` event contains `failed to take snapshot`, and the source PVC is backed by TopoLVM: inspect the source PV's node affinity and the VG on that node.
- The source PVC is `500Gi` while the source VG has about `490Gi` raw free: the TopoLVM pre-check fails because the free-space requirement is based on the PVC capacity.
- Another local-storage node has free space, but the source node's VG does not: the other node cannot satisfy this snapshot's pre-check.
- If the source PV does not use TopoLVM, or the VG on the source node has enough raw free space, investigate the CSI event and snapshot objects for a different failure instead of applying this cause.
