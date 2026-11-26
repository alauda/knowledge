---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.18.x
  - 4.2.x
  - 4.3.x
---

# Ceph capacity figures look wrong or disagree between console pages on ACP

## Issue

The Ceph distributed storage numbers on Alauda Container Platform do not match each other, or do not match "raw disk capacity divided by the replica count", and the question is how they are calculated. Typical reports:

- Disks were added, and the free space or the storage pool total stays far below the new raw total.
- Object storage shows much less usable capacity than raw capacity divided by 3 (for example about 19.81 Ti usable against about 68 Ti raw at replica 3, where `68/3` is about 22.6 Ti), and the cluster `Total` changes as OSDs go `in` and `out`.
- On ACP 4.2.4, object storage shows a pool as about 90 percent used (for example 8.29 TB of 9.19 TB) on a cluster whose raw capacity is several times larger.
- On ACP 4.2.4, the storage-pool usage bar shows a pool as nearly full while `ceph df` shows it under half used.
- The cluster total, the device-class "used" figure, and the storage-pool "used" figure disagree, for example about 1.8 Ti cluster total, `1.4/1.76 Ti` used on the device class, and `474.85/553 Gi` on the pool.

If an OSD is really `nearfull`, backfill is blocked, or one OSD is far fuller than the others, see [Ceph OSDs nearfull, backfill blocked, or OSD usage uneven on ACP](./Ceph_OSDs_nearfull_backfill_blocked_or_OSD_usage_uneven_on_ACP.md). If a newly added disk never became an OSD (`ceph osd tree` shows no new OSD), see [A raw disk added to a Ceph device class does not become an OSD on ACP](./A_raw_disk_added_to_a_Ceph_device_class_does_not_become_an_OSD_on_ACP.md).

Environment: toolbox `deploy/rook-ceph-tools` and cluster object `CephCluster` in namespace `rook-ceph`. The pool metrics `ceph_pool_stored`, `ceph_pool_stored_raw`, and `ceph_pool_max_avail` come from the Ceph mgr Prometheus endpoint: Service `rook-ceph-mgr`, port `9283`, path `/metrics`.

## Root Cause

The console figures map to `ceph df` columns as follows:

| Console figure | `ceph df` column |
|---|---|
| Cluster total | RAW `SIZE`: BlueStore size of the OSDs that are `in` |
| Device class used | RAW `USED` of the class (physical bytes, replicas included) |
| Storage pool used | pool `STORED` (logical data, replicas not counted) |
| Storage pool total | pool `STORED` + `MAX AVAIL` |

### Cause 1: free space is still moving because rebalancing has not finished

`ceph -s` shows recovery, backfill, or misplaced objects, and the free-space figure was read in the middle of that move. A newly added OSD starts almost empty; until backfill finishes, `MAX AVAIL` and the pool total do not yet reflect the new disk. That mismatch is expected during the rebalance; it is not a capacity fault.

### Cause 2: the cluster total is the BlueStore space of OSDs that are in

`ceph df` `Total` (RAW `SIZE`) sums the BlueStore capacity of the OSDs that are currently `in`, for example `500+500+500+380+500` GiB for five OSDs. It changes when an OSD is marked `out` or comes back (confirmed for Ceph Pacific). It is not the static sum of the physical disks, so raw divided by replica count is not the usable number. The platform cluster resources page is an aggregate as well: some raw block devices, CSI volumes, and device-mapper devices are not counted there.

### Cause 3: ACP 4.2.4 object storage and the pool bar use ceph_pool_max_avail

On ACP 4.2.4 the object-storage total is `ceph_pool_max_avail` for that pool. `MAX AVAIL` is limited by the CRUSH rule, the replica count, the device class, and the fullest OSD the rule can still place data on. It is not "raw cluster bytes divided by 3". It is not a quota either, unless `ceph osd pool ls detail` shows `max_bytes` on the pool.

The ACP 4.2.4 storage-pool usage bar divides logical data stored by the logical data the OSDs can still accept (`ceph_pool_stored` / `ceph_pool_max_avail`). The queries behind the bar are:

```text
sum by()(ceph_pool_stored * on(pool_id,instance) group_left(name) ceph_pool_metadata{vmcluster="<cluster>",name="<pool>"})
sum by()(ceph_pool_max_avail * on(pool_id,instance) group_left(name) ceph_pool_metadata{vmcluster="<cluster>",name="<pool>"})
```

With `ceph df detail` showing a pool at STORED 13 TiB, USED 40 TiB, `%USED 48.69`, MAX AVAIL 14 TiB (cluster `%RAW USED 40.17`), stored divided by max-avail is about 13/14, so the bar looks full while the pool is under half used. ACP 4.3 changes this presentation.

### Cause 4: pool used is logical data, device-class used is logical data times the replica count

The two "used" figures are both consistent with `ceph df`. Pool used is the business data written, without multiplying by the replica count. Device-class used is the physical usage, which is that logical amount times the replica count. Example with six 300G disks (about 1.7 TB, shown as 1,800 Gi) at replica 3: pool used 475.5 GiB, device-class used 1.4 TiB (475.5 GiB times 3). The matching `ceph df` lines:

```text
RAW STORAGE:  hdd  SIZE 1.8 TiB  AVAIL 361 GiB  USED 1.4 TiB  %RAW USED 79.93
POOLS:        cephfs-data0  STORED 476 GiB  USED 1.4 TiB  %USED 85.97  MAX AVAIL 78 GiB
```

The pool total on the page (about 553.8 GiB) is STORED plus MAX AVAIL (476 GiB + 78 GiB). No setting is wrong.

## Resolution

### Cause 1: free space is still moving because rebalancing has not finished

Do not add another set of disks to "correct" the number. Wait until `ceph -s` no longer reports misplaced, recovering, or backfilling PGs, then read `ceph df` again:

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph df
```

### Cause 2: the cluster total is the BlueStore space of OSDs that are in

Explain the page from `ceph df` and `ceph osd df tree`, not from raw divided by replicas. No configuration change is needed when PGs are `active+clean` and no OSD is `nearfull`. Compare `Total` with the per-OSD `SIZE` and the number of OSDs that are `in`:

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd df tree
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd stat
```

If some physical disks were never prepared as OSDs, add them to the device class instead of rescaling the percentage.

### Cause 3: ACP 4.2.4 object storage and the pool bar use ceph_pool_max_avail

1. Confirm there is no byte quota and read the real pool usage:

   ```bash
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd pool ls detail
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph df detail
   ```

   No `max_bytes` on the pool means the figure is `MAX AVAIL`, not a quota. Quote `%USED` from `ceph df detail` as the pool usage.

2. Compare the fullest OSD in the pool's device class (`ceph osd df tree`) with the replica count; `MAX AVAIL` tracks that OSD. A high bar ratio is the drawing, and adding disks is not the fix for the drawing.
3. To read the raw series, query the mgr endpoint from a Pod or node that can reach the Service:

   ```bash
   kubectl -n rook-ceph get svc rook-ceph-mgr
   curl -s http://<rook-ceph-mgr-cluster-ip>:9283/metrics | grep -E '^ceph_pool_(stored|stored_raw|max_avail)'
   ```

An upgrade to ACP 4.3 changes the display but is not required to interpret the 4.2.4 number.

> **Warning:** An ACP upgrade restarts the platform and business workloads it rolls. Precondition: a change window and a tested upgrade path, not a capacity incident. Rollback: the upgrade's own rollback procedure. Prefer explaining `ceph_pool_max_avail` over upgrading during an incident.

### Cause 4: pool used is logical data, device-class used is logical data times the replica count

Map the page to `ceph df` with the table in Root Cause. No flag, reweight, or disk add is required when device-class used is about pool used times the replica count.

Consistent figures say nothing about headroom. In the example above `%RAW USED` is already `79.93` and pool `%USED` is `85.97`. Compare them with the configured ratios and plan expansion before an OSD reaches `nearfull`:

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd dump | grep ratio
```

## Diagnostic Steps

Take one snapshot before deciding which cause applies:

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph health detail
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph df detail
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd df tree
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd pool ls detail
```

Expected mapping: RAW `SIZE` equals the cluster total, pool `STORED` equals the pool used, and `STORED + MAX AVAIL` equals the pool total.

- Misplaced, recovering, or backfilling PGs after a disk add, or a new OSD with almost no data: Cause 1.
- Healthy PGs, and `Total` not equal to the sum of the physical disks: Cause 2.
- ACP 4.2.4 object-storage figure far below raw capacity, or a pool bar near full while `%USED` in `ceph df detail` is much lower, with no `max_bytes`: Cause 3.
- Pool used and device-class used differ by about the replica count: Cause 4. No change needed.
- `nearfull`, `backfill_toofull`, or one OSD far above the others in `%USE`: the nearfull article linked in the Issue.
