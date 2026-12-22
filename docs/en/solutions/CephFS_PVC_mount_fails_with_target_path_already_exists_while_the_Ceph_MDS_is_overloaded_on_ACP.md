---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.2.1"
---

# CephFS PVC mount fails with target path already exists while the Ceph MDS is overloaded on ACP

## Issue

On Alauda Container Platform 4.2.1, a Pod that mounts a CephFS PersistentVolumeClaim fails to start, and its events report:

```text
rpc error: code = Abort target path <target-path>/mount already exist
```

The CSI driver reports the same failure in the form:

```text
rpc error: code = Aborted desc = an operation with the given target path <target-path> already exists
```

The PVC itself is bound and the CephFS data pool is healthy; the Pod stays in init because the volume mount never completes. `ceph -s` on the cluster shows `HEALTH_WARN` with the MDS daemon reporting problems.

## Root Cause

### Cause 1: the CephFS metadata server (MDS) is overloaded, so the mount is aborted and the target path is left behind

CephFS mounts and metadata operations go through the Ceph metadata server. When the MDS is overloaded, its requests stall: `ceph -s` reports `HEALTH_WARN` and `ceph health detail` lists `1 MDSs report slow requests`. The CephFS CSI mount is aborted in the middle of the operation and leaves the target path on the node, so the following mount attempts for the same volume fail with `target path <target-path>/mount already exist` instead of mounting. The monitors, the OSDs, and the data pools can be healthy at the same time; the fault is on the metadata server.

In the same state the cluster can also report `1 MDSs report oversized cache` and `1 clients failing to respond to capability release`. Deleting the overloaded MDS Pod recovered the mounts.

## Resolution

### Cause 1: the CephFS metadata server (MDS) is overloaded, so the mount is aborted and the target path is left behind

1. Confirm the signature: the Pod event carries the `target path ... already exist` error and the MDS reports slow requests:

   ```bash
   kubectl describe pod <pod-name> -n <namespace> | grep -A8 Events:
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph health detail
   kubectl -n rook-ceph get pods -o wide -l app=rook-ceph-mds
   ```

   Expected: `health: HEALTH_WARN` with `1 MDSs report slow requests` in `ceph health detail`, and the MDS Pods are `Running`. The event of the stuck Pod contains `code = Abort` and `mount already exist` (or `code = Aborted` and `an operation with the given target path <target-path> already exists`).

2. Delete the MDS Pod that is active and overloaded, so the MDS restarts and the stalled metadata operations are dropped:

   > **Warning:** Deleting the MDS Pod restarts that CephFS metadata server. Impact: CephFS metadata I/O pauses while the MDS Pod comes back, and mounts that are stuck on the target path only recover after it is running again. Precondition: `ceph health detail` reports MDS slow requests and the Pod event carries the `target path ... already exist` error; the Pod you delete is one of the MDS Pods listed above. Rollback: the MDS Deployment recreates the Pod; no Ceph data is removed by this delete.

   Identify which MDS is active, then delete its Pod:

   ```bash
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph fs status <filesystem>
   kubectl -n rook-ceph get pods -o wide -l app=rook-ceph-mds
   kubectl -n rook-ceph delete pod <rook-ceph-mds-pod>
   ```

   Wait until the MDS Pods are `Running` again and check the health:

   ```bash
   kubectl -n rook-ceph get pods -o wide -l app=rook-ceph-mds
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s
   ```

   After the restart, `1 MDSs report slow requests` clears and the stuck mounts complete. Retry the workload (delete the Pods stuck in init or rerun the rollout).

## Diagnostic Steps

1. Read the Pod event and the Ceph health together:

   ```bash
   kubectl describe pod <pod-name> -n <namespace> | grep -A8 Events:
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s
   kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph health detail
   kubectl -n rook-ceph get pods -o wide -l app=rook-ceph-mds
   ```

2. Match the signature:

   | What you see | Cause |
   | --- | --- |
   | Pod event with `code = Abort` and `target path .../mount already exist`, `ceph -s` `HEALTH_WARN`, and `1 MDSs report slow requests` | Cause 1; restart the MDS Pod |
   | Same event, `ceph -s` shows `no active mgr` or `mgr: no daemons active` and the MDS is healthy | Not this cause; the Ceph manager is down, not the MDS |
   | `ceph -s` is `HEALTH_OK` with no MDS slow requests | Not this cause; check the CSI driver Pod logs and the volume attachment for the failing PVC |

3. `ceph fs status <filesystem>` shows which MDS is active and which is standby, and `ceph health detail` lists the slow requests while the problem is present.
