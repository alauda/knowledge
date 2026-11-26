---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.16.x
  - 4.1.x
  - 4.2.x
  - 4.3.x
---

# Ceph storage pool shows no device class, has no expand action, or cannot be shrunk on ACP

## Issue

Questions about Ceph distributed storage on Alauda Container Platform that look like faults but are product behavior or limits. Typical reports:

- A storage pool (for example `cephfs`) shows `-` for its device class, and the device class page draws no association to the pool, although the disks were added to the `hdd` class.
- The console can add a device or a node, but has no button to expand a storage pool. Two pools share a device class and have different sizes; how does a pool grow after disks are added?
- Usage is low; can the storage pool capacity, or the total capacity shown in the console, be reduced? What happens to fault tolerance if one or two OSDs per node are removed from a 3-node, 3-replica cluster?
- Can one device class back file, object, and block pools at the same time, and how is capacity divided?
- Should `pg_autoscaler` stay on, or should the PG count be set by hand?
- What does the region field of an object-storage pool mean, and what is ExternalAccess?
- Can the Ceph version be chosen at install time, can WAL and DB of HDD OSDs go on SSD or NVMe, and who maintains the CRUSH map?
- How is a distributed storage device class deleted so that its disks are released?

Environment: toolbox `deploy/rook-ceph-tools` in namespace `rook-ceph`.

## Root Cause

### Cause 1: the object-storage region field has no Ceph effect, and ExternalAccess is the external endpoint switch

The region value in the object-storage pool settings exists so that the object store can present the S3 notion of a region. It is not a Ceph configuration key, which is why `ceph config dump` does not show it, and it has no effect on the platform. It does not change what an S3 client sends: clients still put the object-storage pool name in their own region field (for example in `aws configure`).

ExternalAccess controls whether callers reach object storage through an external endpoint. It matters when buckets are accessed from outside the cluster. It is not a CRUSH rule and not a device class.

Realm, zonegroup, and zone objects for a multi-site layout can be created after the Ceph cluster exists; they do not have to be decided when the cluster is created. The procedure is the object storage disaster-recovery topic of the product documentation.

### Cause 2: one device class can host file, object, and block pools, and quotas do not isolate them

One Ceph cluster, and one device class, can hold file, object, and block pools at the same time. Within one storage cluster the platform allows at most one file (CephFS) pool, at most one object (RGW) pool, and up to eight block (RBD) pools.

A pool quota on a shared device class only caps how much data is written. It does not reserve a capacity share or a performance share. For capacity and performance isolation, use separate disks, build a device class for each set, and bind each pool to its own class.

### Cause 3: a pool grows when OSDs join its device class; there is no pool expand action

There is no separate expand action on a pool. A pool grows when OSDs are added to the device class it uses. A pool created without a device class shows `-` as its device class: its CRUSH rule has no `take default~<class>` step, and its data is placed on all devices of the storage cluster. The disks are still used; the page just draws no association.

When two pools both have no device class, they share every disk. The combined size of the two pools is the device class total divided by the replica count (3 in a 3-replica layout), and adding OSDs grows that total. If each pool is bound to a device class, each pool's size becomes that class's total divided by the replica count.

Growing the disk under an existing OSD is not the recommended way to expand; add new OSDs. An enlarged disk under an OSD shows the new capacity only after the OSD Pod is restarted or BlueStore is expanded; see Cause 4 of [Ceph device class page rejects a disk, or Ceph does not show the new capacity on ACP](./Ceph_device_class_page_rejects_a_disk_or_Ceph_does_not_show_the_new_capacity_on_ACP.md).

`pg_autoscaler` changes the PG count as data grows or shrinks. Each change moves data and affects client I/O. In a performance-sensitive environment, turn it off and set the PG count manually.

### Cause 4: the displayed capacity cannot be shrunk; a quota caps usage, and removing OSDs frees disks

Ceph reports capacity from the OSDs it has; the total shown in the console cannot be lowered by a setting. Two goals have two answers:

- To limit how much workloads can write, set a quota on the pool. It caps the pool's logical usage and releases no disk space.
- To free local disks, remove OSDs with the product procedure for replacing or removing devices (supported from ACP 3.16 on). This is a production storage change; confirm future capacity needs first.

Removing an OSD lowers two figures by different amounts: the cluster RAW total shrinks by the size of the removed disk, and the storage pool total shrinks by roughly the disk size divided by the replica count, subject to the disk's device class and the failure domain.

Fault tolerance does not depend on the number of disks per node. With 3 nodes, 3 replicas, and failure domain `host`, no two replicas of the same data are on one node. Losing one node leaves the cluster degraded and workloads keep running, but the third replica is not restored until the node returns. Losing a second node makes the data unavailable. That holds with 2 or 3 OSDs per node; fewer disks per node only change how fast recovery runs.

### Cause 5: Ceph version, WAL/DB placement, and the CRUSH map are managed by the platform

As stated for ACP 4.1.3:

- The Ceph version is bundled with the platform version and cannot be chosen at install time. ACP 4.3 ships Ceph v19.2.3.
- Placing WAL and DB of HDD OSDs on SSD or NVMe is possible in Ceph, but ACP 4.1.3 has no validated deployment option for it. Later product documentation includes the topic "Configuring OSD WAL and DB Partitions"; check the documentation of your version.
- The CRUSH map is managed by the operator. Each device class gets its own tree, the operator creates a CRUSH rule for each pool, and the hierarchy follows the Rook OSD topology. Labeling nodes with rack or room topology makes the operator add that level to the CRUSH map.
- Tiering by disk type is done with device classes: for example an SSD class and an HDD class, each bound to its own pools, StorageClasses, and PVCs.

### Cause 6: deleting a device class releases its disks and removes their OSDs

A device class is managed on the **Device Classes** tab of distributed storage. Deleting a class releases the disks associated with it, so the OSDs on those disks leave the cluster. When the last disk of a class is removed with the product procedure for replacing or removing devices, the class also ceases to exist, and any pool whose CRUSH rule selects it has nowhere to place data.

## Resolution

### Cause 1: the object-storage region field has no Ceph effect, and ExternalAccess is the external endpoint switch

Leave the region field as the product set it. Put the object-storage pool name in the S3 client's region field. Enable ExternalAccess when callers must use an external endpoint. For multi-site, create the realm, zonegroup, and zone after the cluster exists, following the object storage disaster-recovery documentation. To list the pools:

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd pool ls
```

### Cause 2: one device class can host file, object, and block pools, and quotas do not isolate them

Create the file pool, the object pool, and up to eight block pools on one device class when shared capacity and performance are acceptable. When they are not, add separate disks, create a device class for each set, and bind each pool to one class.

### Cause 3: a pool grows when OSDs join its device class; there is no pool expand action

1. Check which device class each pool uses. A rule whose `take` step names `default~<device-class>` selects that class; a rule without `~<class>` explains the `-` on the page:

   ```bash
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd pool ls detail
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd crush rule dump
   ```

2. To grow a pool, add disks to the device class its rule selects (or to any class, for a pool without a device class) from the **Device Classes** tab.
3. To stop autoscaler PG changes in a performance-sensitive cluster, first read the current state:

   ```bash
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd pool autoscale-status
   ```

   > **Warning:** With the autoscaler off, the pool keeps its current PG count, even a count that is too low or too high, until someone sets `pg_num`. Precondition: the cluster is performance-sensitive, or an autoscaler PG change already caused a rebalance. Rollback: `ceph osd pool set <pool> pg_autoscale_mode on`, which can start another rebalance.

   ```bash
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd pool set <pool> pg_autoscale_mode off
   ```

   Turning the autoscaler off does not move PGs; setting `pg_num` does.

### Cause 4: the displayed capacity cannot be shrunk; a quota caps usage, and removing OSDs frees disks

To cap usage, read and set the pool quota:

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd pool get-quota <pool>
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph df
```

> **Warning:** Writes to the pool fail once it reaches the quota, and Ceph raises `POOL_FULL`. Precondition: the current `STORED` in `ceph df` is well below the value you set. Rollback: `ceph osd pool set-quota <pool> max_bytes 0` removes the byte quota.

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd pool set-quota <pool> max_bytes <bytes>
```

Where the storage pool form has a quota field, setting it there is the same control.

To free disks, first check that the remaining OSDs can hold the data: in `ceph osd df`, the sum of `AVAIL` of the remaining OSDs of that class must exceed the `USE` of the OSD to remove, and every remaining OSD must stay well under the `nearfull` ratio afterwards:

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd df tree
```

Then remove one OSD at a time with the product procedure "Replacing or Removing Devices", and wait for `active+clean` before the next one.

### Cause 5: Ceph version, WAL/DB placement, and the CRUSH map are managed by the platform

To see the Ceph version, the CRUSH tree the operator built, and the topology labels it used:

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph --version
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd crush tree --show-shadow
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd crush rule ls
kubectl get nodes -L topology.kubernetes.io/zone,topology.rook.io/rack,topology.rook.io/room
```

### Cause 6: deleting a device class releases its disks and removes their OSDs

1. Before deleting, list the OSDs in the class and the pools whose CRUSH rule selects it:

   ```bash
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd crush class ls
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd crush class ls-osd <device-class>
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd crush rule dump
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd pool ls detail
   ```

   `ceph osd pool ls detail` shows the `crush_rule` of each pool; match it to the rules whose `take` step names `default~<device-class>`.

   > **Warning:** Deleting the device class removes its OSDs from the cluster and the data on them. A pool whose rule still selects the class has no OSDs left to place data on. Precondition: only when every disk of the class is to be retired, no pool still needs data on this class (or that data is backed up or moved), and `ceph -s` shows `HEALTH_OK` or only warnings you understand. Rollback: none; to use the disks for Ceph again, add them back as new, empty OSDs.

2. In the console, open **Storage Management** > **Distributed Storage** > the cluster > **Device Classes**, select the class, and delete it, following the product procedure for replacing or removing devices. Then confirm that its OSDs are gone and the remaining PGs are `active+clean`:

   ```bash
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd tree
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s
   ```

To release only some disks while keeping the class, remove those OSDs one at a time instead (Cause 4).

## Diagnostic Steps

```bash
kubectl -n rook-ceph get cephcluster
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd tree
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd pool ls detail
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd crush rule dump
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph --version
```

- The region field or ExternalAccess of object storage: Cause 1.
- File, object, and block pools on one class: Cause 2.
- A pool showing `-` for its device class (its rule's `take` step has no `~<class>`), or how to grow a pool: Cause 3.
- How to shrink a pool or the console total, or what removing OSDs does to fault tolerance: Cause 4.
- Choosing the Ceph version, WAL/DB on SSD, or who builds the CRUSH map: Cause 5.
- Deleting a device class and releasing its disks: Cause 6. Check which pools use the class first.
