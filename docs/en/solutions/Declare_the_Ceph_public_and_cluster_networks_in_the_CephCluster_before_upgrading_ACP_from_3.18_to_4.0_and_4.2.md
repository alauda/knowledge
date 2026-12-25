---
kind:
  - How To
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.18.x
  - 4.0.x
  - 4.2.x
---

# Declare the Ceph public and cluster networks in the CephCluster before upgrading ACP from 3.18 to 4.0 and 4.2

## Issue

A cluster uses Rook-Ceph distributed storage with a defined Ceph public network and cluster (private) network, for example a cluster whose nodes are virtual machines on a KubeVirt platform. The cluster is about to be upgraded from 3.18 to 4.0 and then to 4.2 (for example 3.18.2 to 4.0.12, then to 4.2.6), and the question is what has to be done about the Ceph public and cluster networks so that they stay correct through the upgrade.

## Root Cause

### Cause 1: the Ceph networks are not declared in the CephCluster resource

On 3.18 the Ceph public and cluster networks are set before the storage cluster is created, through the `public network` and `cluster network` entries of the `rook-config-override` ConfigMap in the `rook-ceph` namespace. These settings are then not part of the `CephCluster` resource itself.

The most stable way to carry the networks through the upgrade is to write them into the `CephCluster` resource before the upgrade starts, under `spec.cephConfig.global`.

## Resolution

### Cause 1: the Ceph networks are not declared in the CephCluster resource

Do this before the first upgrade step, while the storage cluster is healthy.

1. Read the networks that the cluster uses now (see Diagnostic Steps 1 and 2) and note the public network CIDR and the cluster network CIDR. If public and cluster traffic share one network, the two CIDRs are the same.

2. Save the current `CephCluster`:

   ```bash
   kubectl -n rook-ceph get cephcluster
   kubectl -n rook-ceph get cephcluster <cephcluster-name> -o yaml > cephcluster-before.yaml
   ```

3. Add the networks to the `CephCluster`.

   > **Warning:** Ceph daemons use these settings to choose the addresses they listen on. A CIDR that differs from the network the MONs and OSDs use now can leave daemons unreachable after their next restart, and the storage becomes unavailable to every workload that uses it. Do this only when the values match what Diagnostic Steps 1 and 2 show, and `ceph -s` reports a healthy cluster. To roll back, remove the added keys with `kubectl -n rook-ceph edit cephcluster <cephcluster-name>`, comparing with `cephcluster-before.yaml`.

   ```bash
   kubectl -n rook-ceph edit cephcluster <cephcluster-name>
   ```

   Add the keys under `spec`, keeping any existing entries of `spec.cephConfig` and `spec.cephConfig.global`:

   ```yaml
   spec:
     cephConfig:
       global:
         public_network: "<public-network-cidr>"
         cluster_network: "<cluster-network-cidr>"
         public_addr: ""
         cluster_addr: ""
   ```

   For example, with one shared network `198.51.100.0/24`, both `public_network` and `cluster_network` are `"198.51.100.0/24"`.

4. Check that the values are stored and the cluster stays healthy:

   ```bash
   kubectl -n rook-ceph get cephcluster <cephcluster-name> -o jsonpath='{.spec.cephConfig.global}{"\n"}'
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s
   ```

   Expected: the four keys with the values you set, and the same health state as before the change.

5. Start the platform upgrade. After each upgrade step (4.0, then 4.2), repeat step 4 and Diagnostic Step 2.

## Diagnostic Steps

1. Read the network settings in the override ConfigMap:

   ```bash
   kubectl -n rook-ceph get configmap rook-config-override -o yaml
   ```

   Expected on a cluster whose networks were set at creation: `public network` and `cluster network` lines with the CIDRs in use.

2. Read the addresses that the MONs and OSDs actually use:

   ```bash
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph mon dump
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd dump | grep '^osd\.'
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph config dump | grep -E 'public_network|cluster_network'
   ```

   Expected: the MON addresses and the first (public) address of each OSD fall inside the public network CIDR; the second (cluster) address of each OSD falls inside the cluster network CIDR. Use these CIDRs in Resolution step 3.

3. Check whether the networks are already declared in the `CephCluster`:

   ```bash
   kubectl -n rook-ceph get cephcluster <cephcluster-name> -o jsonpath='{.spec.cephConfig}{"\n"}'
   ```

   No `public_network` and `cluster_network` under `global` means the networks are not yet declared there: apply the Resolution before upgrading.

4. If the upgrade later leaves the `CephCluster` in `Progressing` because Rook-Ceph components on the pod network cannot reach the storage network, that is a different problem; see [Rook-Ceph upgrade leaves CephCluster Progressing because the pod network cannot reach the storage network](./Rook_Ceph_upgrade_stuck_because_pod_network_cannot_reach_storage_network_on_ACP.md).
