---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Ceph OSD crashloops with `ENODATA` and a BlueFS assertion after a disk read failure on ACP

## Issue

A `rook-ceph-osd` Pod repeatedly enters `CrashLoopBackOff`. Its log contains a read error such as `read_random direct_aligned_read ... error: (61) No data available`, followed by `BlueFS.cc: ... FAILED ceph_assert(r == 0)` and an abort. The OSD may mount successfully and complete RocksDB manifest or WAL recovery before exiting during a later background compaction.

## Root Cause

### Cause 1: the OSD disk has an unrecoverable media read error

A read from a damaged sector of the disk that backs the OSD returns `ENODATA (61)`. When RocksDB compaction reads an SST file at that location, BlueFS asserts and the OSD exits. A repeated read offset indicates that the same physical area is failing. SMART output can show uncorrected read errors and grown defects even when the overall SMART health summary says `OK`.

## Resolution

### Cause 1: the OSD disk has an unrecoverable media read error

1. Confirm the failing OSD and preserve the relevant logs:

```bash
kubectl -n rook-ceph get pod -o wide | grep rook-ceph-osd-
kubectl -n rook-ceph logs <osd-pod> --previous
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd tree
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s
```

2. Confirm that the physical disk belongs to the failing OSD before replacing it. Use the OSD metadata and the disk's serial number; do not identify the disk by a mutable `/dev/sdX` name alone:

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd metadata <osd-id> | grep -E 'devices|device_ids|hostname'
smartctl --all /dev/<device>
```

> **Warning:** Replacing an OSD disk takes that OSD out of service and starts recovery or backfill. Precondition: the log contains the `ENODATA` read failure and the disk-to-OSD mapping has been confirmed; verify that the remaining copies are available before the replacement. Rollback: do not return a disk with confirmed media errors to service; restore the failed OSD only with a healthy replacement according to the supported procedure.

3. Have the storage administrator replace the failed disk and rebuild the OSD using the platform's supported Ceph OSD replacement procedure. Do not reuse the failing disk merely because its SMART health summary is `OK`.

4. Monitor recovery and confirm that the replacement OSD is healthy:

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd tree
```

## Diagnostic Steps

1. Read the previous container log and check the OSD state:

```bash
kubectl -n rook-ceph logs <osd-pod> --previous
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph crash ls-new
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd tree
```

The combination of a repeated `read_random direct_aligned_read` error with error code `61`, a BlueFS assertion, and repeated OSD crashes points to a read failure on the OSD disk. A normal `mount` or completed RocksDB recovery does not rule out a later read failure.

2. Check the disk's health counters:

```bash
smartctl --all /dev/<device>
dmesg -T | grep -i -E 'medium error|uncorrected|I/O error' | tail -50
```

Uncorrected read errors or grown defects support a media failure. A fixed failing read offset in the OSD log is also consistent with a damaged sector. Confirm the serial number against the OSD metadata before taking any disk action.

3. Distinguish this issue from a network or Ceph placement problem. `ceph -s` may show degraded or undersized PGs because the OSD is down, but the disk-read and BlueFS messages identify the immediate cause; `ceph osd tree` shows the affected OSD as `down`.
