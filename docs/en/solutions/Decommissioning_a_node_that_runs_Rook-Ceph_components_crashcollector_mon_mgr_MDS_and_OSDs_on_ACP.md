---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.14.1"
---

# Decommissioning a node that runs Rook-Ceph components such as rook-ceph-crashcollector, mon, mgr, MDS, or OSDs on ACP

## Issue

A node of an Alauda Container Platform cluster with Rook-Ceph distributed storage is going to be decommissioned, and it still runs Pods of the `rook-ceph` namespace, such as `rook-ceph-crashcollector-<node>`, `rook-ceph-mds-<filesystem>-<letter>`, `rook-ceph-mgr-<id>`, `rook-ceph-mon-<id>`, or `rook-ceph-osd-<id>`. The questions are what `rook-ceph-crashcollector` is for, whether it can be deleted, and whether taking the node out affects the Ceph cluster.

## Root Cause

### Cause 1: rook-ceph-crashcollector collects information and does not affect decommissioning

`rook-ceph-crashcollector-<node>` is used to collect information for the Ceph components on the node. Decommissioning the node is not affected by it, and it does not have to be deleted. Whether the crash collector is enabled is a cluster-wide setting on the `CephCluster` (`spec.crashCollector.disable`); the Pod is created and removed by the Rook operator per node.

### Cause 2: mgr and MDS are not affected by decommissioning the node

The Ceph manager (`rook-ceph-mgr-<id>`) and the CephFS metadata servers (`rook-ceph-mds-<filesystem>-<letter>`) are not affected by taking the node out of the cluster.

### Cause 3: a monitor has to go through its own failover, one at a time

A Ceph monitor (`rook-ceph-mon-<id>`) cannot leave with the node as it is: it has to go through its own failover, which creates a new monitor. Replace one monitor at a time until all of them have been replaced.

### Cause 4: OSDs cannot be migrated

An OSD (`rook-ceph-osd-<id>`) cannot be migrated to another node. A node that runs OSDs must not be powered off as an ordinary node; its removal follows the storage node removal procedure in the product documentation page "Replacing or Removing Storage Nodes" for the platform versions that have that page.

## Resolution

### Cause 1: rook-ceph-crashcollector collects information and does not affect decommissioning

Check the Pods on the node and the crash collector setting, then leave the crash collector alone; no action is needed for it:

```bash
kubectl -n rook-ceph get ds,pod -o wide | grep crashcollector
kubectl -n rook-ceph get pod -o wide --field-selector spec.nodeName=<node>
kubectl -n rook-ceph get cephcluster -o yaml | grep -A2 crashCollector
```

### Cause 2: mgr and MDS are not affected by decommissioning the node

No special action is needed for the Ceph manager and MDS Pods on the node.

### Cause 3: a monitor has to go through its own failover, one at a time

Replace the monitor on one node and wait for its failover to create a new monitor, then continue with the next one, until all monitors have been replaced.

### Cause 4: OSDs cannot be migrated

Check whether the node runs OSDs, and do not power off a node that runs OSDs as an ordinary node. Follow the "Replacing or Removing Storage Nodes" page in the product documentation for the platform versions that have that page.

## Diagnostic Steps

```bash
kubectl -n rook-ceph get ds,pod -o wide | grep crashcollector
kubectl -n rook-ceph get pod -o wide --field-selector spec.nodeName=<node>
kubectl -n rook-ceph get cephcluster -o yaml | grep -A2 crashCollector
```

- `rook-ceph-crashcollector-<node>` listed: it collects information for the node; decommissioning the node is not affected (Cause 1).
- `crashCollector: {}` or `disable: false` in the CephCluster output: the crash collector is enabled; `disable: true`: it is disabled cluster-wide.
- `rook-ceph-mgr-*` or `rook-ceph-mds-*` on the node: not affected by taking the node out (Cause 2).
- `rook-ceph-mon-*` on the node: its own failover creates a new monitor; replace one at a time (Cause 3).
- `rook-ceph-osd-*` on the node: OSDs cannot be migrated; do not power off the node as an ordinary node and follow the "Replacing or Removing Storage Nodes" product documentation page (Cause 4).
