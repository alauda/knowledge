---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Velero application backup fails because the restic process in node-agent is OOMKilled on ACP

## Issue

A backup of a namespace created with the platform backup and restore (Velero) fails. The backup log shows an item error from the Pod volume backup:

```text
level=error msg="Error backing up item" error="pod volume backup failed: running backup, stderr=error running restic backup command restic backup --repo=s3:https://<s3-endpoint>/<bucket>/<prefix> --tag=pod=<pod-name> --tag=pvc-uid=<pvc-uid> --tag=volume=<volume-name> ... with error: signal: killed stderr:"
```

The backup of the namespace fails because the file-level backup of a Pod volume did not finish; the Kubernetes resources of the simple items may be backed up, but the item with the volume keeps failing on every run. No restic error text is printed before `signal: killed`.

## Root Cause

### Cause 1: the memory limit of the node-agent container is too small for the restic process

Velero's restic uploader runs inside the node-agent Pods (`node-agent` DaemonSet in `cpaas-system`, image `velero-node-agent`), one Pod per node. For a Pod volume backup, restic inside the node-agent Pod reads the Pod's volume and uploads it to the backup repository. When the node-agent container's memory limit is too small for the volume being backed up, the kernel's memory cgroup OOM killer kills the `restic` process; restic exits with `signal: killed`, the PodVolumeBackup fails, and the Backup item fails.

A Kubernetes event of type `Warning` with reason `PodOOM` confirms the kill:

```text
Memory cgroup out of memory: Kill process <pid> (restic) score <score> or sacrifice child
```

Only the `restic` process is killed; the node-agent Pod itself stays up and serves the next backup attempt with the same limit, so the same backup fails again. Raising the memory of `velero-node-agent` fixes the backup.

## Resolution

### Cause 1: the memory limit of the node-agent container is too small for the restic process

1. Confirm that restic was OOM-killed, and find the node-agent Pod and its current limit:

   ```bash
   kubectl -n cpaas-system get pods -o wide | grep node-agent
   kubectl -n cpaas-system logs <node-agent-pod> --tail=200 | grep -E 'restic|signal: killed|pod volume backup failed'
   kubectl get events -A --field-selector reason=PodOOM --sort-by=.lastTimestamp | tail -20
   kubectl -n cpaas-system get ds node-agent -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{" "}{.resources}{"\n"}{end}'
   ```

   Expected: the backup log line with `with error: signal: killed stderr:`, and a `Warning` event with reason `PodOOM` whose message names `(restic)` on the node that runs the workload's Pod. The node-agent Pod is `Running`; only the restic process was killed.

2. Save the DaemonSet and raise the memory limit of the container that runs `velero-node-agent`:

   > **Warning:** Changing the Pod template of the node-agent DaemonSet rolls the node-agent Pods node by node. Impact: a volume backup running on a node is interrupted while that node's node-agent Pod restarts, and it has to run again. Precondition: the failing backup log and the `PodOOM` event confirm that restic was killed by the memory cgroup, and no backup is in progress that cannot be retried. Rollback: `kubectl -n cpaas-system apply -f /tmp/node-agent-ds-before.yaml`.

   ```bash
   kubectl -n cpaas-system get ds node-agent -o yaml > /tmp/node-agent-ds-before.yaml
   kubectl -n cpaas-system edit ds node-agent
   ```

   Increase `resources.limits.memory` (and `resources.requests.memory` if it is set) of the node-agent container to a value large enough for the volumes being backed up. The required size grows with the volume size; there is no fixed value that suits every cluster.

3. Wait for the DaemonSet rollout and run the backup again:

   ```bash
   kubectl -n cpaas-system rollout status ds/node-agent
   ```

   Then start the backup of the namespace again (or let the schedule trigger it) and confirm that it finishes without the `signal: killed` item error.

## Diagnostic Steps

```bash
kubectl -n cpaas-system get pods -o wide | grep node-agent
kubectl -n cpaas-system logs <node-agent-pod> --tail=200 | grep -E 'signal: killed|pod volume backup failed'
kubectl get events -A --field-selector reason=PodOOM --sort-by=.lastTimestamp | tail -20
kubectl -n cpaas-system get ds node-agent -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{" "}{.resources}{"\n"}{end}'
```

- Backup item error ends in `with error: signal: killed stderr:` and a `PodOOM` event names `(restic)`: Cause 1. Raise the node-agent memory limit.
- The node-agent log shows a restic fatal about a missing repository, for example `unable to open config file` and `Is there a repository at the following location?`: not this cause; see [Velero restic backup fails after the S3 bucket was emptied](./Velero_restic_backup_fails_after_S3_bucket_emptied_on_ACP_delete_stale_BackupRepository.md).
- A restic error about connecting to the object storage endpoint means the backup storage is unreachable, not an OOM kill.
