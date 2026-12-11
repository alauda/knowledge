---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Prometheus pod restarts after the cpaas monitoring directory fills on ACP

## Issue

A Prometheus Pod does not stay started or restarts repeatedly, and the host's `/cpaas` directory is full. Prometheus cannot write its monitoring data when the filesystem is out of space, so the Pod can fail to start or enter repeated restarts.

## Root Cause

### Cause 1: the filesystem that contains `/cpaas` is full

Prometheus cannot write its data when the filesystem containing `/cpaas` has no free space. In the affected layout, the WAL is under `/cpaas/monitoring/wal/`; an out-of-space condition prevents normal WAL writes and can leave Prometheus restarting.

## Resolution

### Cause 1: the filesystem that contains `/cpaas` is full

1. Confirm the filesystem condition and identify the largest directories:

   ```bash
   df -h /cpaas
   du -sh /cpaas/*
   ```

2. Prefer expanding the filesystem that contains `/cpaas`. After expansion, confirm that it has free space and that the node no longer reports disk pressure:

   ```bash
   df -h /cpaas
   kubectl get node <node> -o jsonpath='{range .status.conditions[?(@.type=="DiskPressure")]}{.type}={.status} ({.reason}){"\n"}{end}'
   ```

3. If the disk cannot be expanded, first confirm that the WAL is the affected data and that the filesystem is no longer receiving writes that will fill it again. Stop the Prometheus instance by setting its replica count to zero:

   > **Warning:** Scaling Prometheus to zero stops scraping, recording rules, alerting, and Prometheus queries until it is started again. Do this only after the full filesystem has been identified and the Prometheus resource to change is confirmed. Rollback: restore the replica count to `1` after the cleanup.

   ```bash
   kubectl edit prometheus -n cpaas-system <prometheus-name>
   ```

   Set:

   ```yaml
   spec:
     replicas: 0
   ```

4. Wait until the Prometheus Pod has stopped, then remove the WAL files from the corresponding host:

   > **Warning:** Deleting `/cpaas/monitoring/wal/*` permanently discards the unflushed WAL data and creates a recent monitoring-data gap. Do this only when the disk-full condition is confirmed, Prometheus is stopped, and the WAL is confirmed as the data that prevents startup. There is no rollback for deleted WAL files; restore them from a backup only if one exists.

   ```bash
   rm -rf /cpaas/monitoring/wal/*
   ```

5. Set the Prometheus replica count back to one and wait for the Pod to become Ready:

   ```bash
   kubectl edit prometheus -n cpaas-system <prometheus-name>
   ```

   Set:

   ```yaml
   spec:
     replicas: 1
   ```

   ```bash
   kubectl -n cpaas-system get pod | grep prometheus
   ```

6. If the Pod still restarts, inspect its current log and the host's free space before removing any more data. Do not repeat WAL deletion without confirming that the same disk-full and WAL-startup signature remains.

## Diagnostic Steps

1. Check the filesystem and node state:

   ```bash
   df -h /cpaas
   kubectl get node <node> -o wide
   kubectl describe node <node> | grep -A5 -E 'DiskPressure|Allocated resources'
   ```

   Expected for this cause: the filesystem containing `/cpaas` is at or near 100% usage, and the node may report `DiskPressure=True`.

2. Check which part of `/cpaas` consumes the space:

   ```bash
   du -sh /cpaas/*
   ```

   A large `/cpaas/monitoring` directory identifies the monitoring data location; do not delete unrelated directories.

3. Check the Prometheus Pod and its previous container log:

   ```bash
   kubectl -n cpaas-system get pod | grep prometheus
   kubectl -n cpaas-system logs <prometheus-pod> -c prometheus --previous --tail=100
   ```

   Prometheus restart messages together with a full `/cpaas` filesystem support this cause. If the filesystem has free space, use the log's actual startup error instead of deleting the WAL.
