---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Two containerd paths show the same container log on ACP

## Issue

A log file written by a container appears under both a containerd overlay snapshot path such as

```text
/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/<snapshot-id>/fs/<path-to-log>
```

and a running-task root filesystem path such as

```text
/run/containerd/io.containerd.runtime.v2.task/k8s.io/<task-id>/rootfs/<path-to-log>
```

The files can have the same content, but editing one path does not make the other path change. The concern is that the host is storing two independent copies and that one of them should be deleted.

## Root Cause

These paths represent different views in containerd's overlay filesystem layout:

- The path under `/var/lib/containerd/.../snapshots/.../fs` is a container filesystem snapshot layer.
- The path under `/run/containerd/.../rootfs` is the filesystem view mounted for the running container after its overlay layers are assembled.

The `/run` path is a runtime mount view, not an additional log copy that should be removed manually. The two paths must not be treated as interchangeable files. Directly editing the snapshot-layer path is not a valid synchronization test for the filesystem visible inside the running container.

## Resolution

1. Confirm that the paths belong to the same running container. Replace the placeholders with the values from the Pod and container runtime inspection:

   ```bash
   stat "/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/<snapshot-id>/fs/<path-to-log>"
   stat "/run/containerd/io.containerd.runtime.v2.task/k8s.io/<task-id>/rootfs/<path-to-log>"
   ```

2. Do not delete the `/run/containerd/.../rootfs` path or modify the containerd snapshot backend to remove the apparent duplicate. Containerd manages both paths, and manual changes can corrupt the container filesystem or be lost when the task changes.

   > **Warning:** Deleting files under containerd's snapshot or running-task directories can stop or corrupt the container. Do so only as part of a documented container-runtime recovery procedure with the workload stopped and its data backed up. Rollback is not available for an untracked deletion.

3. If an independently deployed Filebeat must collect the business log, configure it to use the source under `/var/lib/containerd/` identified for the workload. Do not configure it to collect both the snapshot path and the running-task rootfs path, or the same log may be collected twice.

## Diagnostic Steps

1. Inspect the Pod and Deployment YAML to identify the container and the path where the application writes the log.

2. Compare metadata without editing either file:

   ```bash
   stat <snapshot-log-path>
   stat <running-rootfs-log-path>
   ```

   Matching content or metadata together with the two containerd path forms supports this cause. Different files do not imply that either path can be removed independently.

3. Check the running container's root filesystem view. A file visible through the task's `rootfs` path is part of the container's mounted runtime view. The snapshot path is containerd's backing layer, not the supported interface for changing application data.
