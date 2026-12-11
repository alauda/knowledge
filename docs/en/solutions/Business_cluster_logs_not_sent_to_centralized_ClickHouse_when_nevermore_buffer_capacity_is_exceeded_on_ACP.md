---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Business-cluster logs are not sent to centralized ClickHouse when nevermore buffer capacity is exceeded on ACP

## Issue

Logs from a business cluster do not appear in the centralized log query page. The global cluster's ClickHouse contains its own logs, but no rows arrive for the business cluster. The business cluster runs the `nevermore` log collector, and its Vector container reports that its configuration cannot be loaded or reloaded.

## Root Cause

### Cause 1: the nevermore disk-buffer limits are larger than the mounted buffer filesystem

The `razor_audit`, `razor_event`, and `razor_log` disk buffers are configured with a combined `max_size` of about 60 GiB, while the `/var/lib/vector` mount has about 50 GiB. Vector refuses to reload a configuration whose disk buffers cannot fit in that mount. The collector therefore does not forward business-cluster logs to the centralized storage cluster.

## Resolution

### Cause 1: the nevermore disk-buffer limits are larger than the mounted buffer filesystem

1. Confirm that the affected collector is the business cluster's `nevermore` DaemonSet and inspect its configuration and buffer filesystem:

   ```bash
   kubectl -n cpaas-system get pods -l app.kubernetes.io/name=nevermore -o wide
   kubectl -n cpaas-system logs -l app.kubernetes.io/name=nevermore --tail=200 | grep -E 'config_load|max_size|Mountpoint|buffer'
   kubectl -n cpaas-system exec ds/nevermore -c vector -- df -h /var/lib/vector
   ```

   The cause is confirmed when the logs show that the configuration reload was aborted because the combined buffer limits exceed the mounted capacity.

2. Inspect the logging plugin configuration and compare the `max_size` values for `razor_audit`, `razor_event`, and `razor_log` with the free space shown for `/var/lib/vector`:

   ```bash
   kubectl get moduleinfo -l cpaas.io/module-name=logagent -o yaml
   ```

3. Reconfigure the business-cluster logging plugin to reduce the collection scope so that the combined disk-buffer limits fit within `/var/lib/vector`. Apply the change through the supported logging-plugin configuration path, then wait for the collector configuration to reload.

   > **Warning:** Changing the logging scope can restart or reload `nevermore` and temporarily pause log collection on the affected nodes. Precondition: the Vector log shows that the combined `razor_audit`, `razor_event`, and `razor_log` buffer limits exceed `/var/lib/vector`. Rollback: restore the previously saved logging-plugin configuration, only if the restored buffer limits also fit the mounted filesystem.

4. Confirm that the collector is running and that new business-cluster records reach the centralized store:

   ```bash
   kubectl -n cpaas-system get pods -l app.kubernetes.io/name=nevermore
   kubectl -n cpaas-system logs -l app.kubernetes.io/name=nevermore --tail=100 | grep -E 'config_load|error|buffer'
   ```

   `nevermore` Pods should be `Running`, the repeated configuration-load failure should stop, and new business-cluster logs should become searchable after ingestion.

## Diagnostic Steps

1. Confirm the destination and storage type before investigating the collector:

   ```bash
   kubectl get moduleinfo -l cpaas.io/module-name=logagent \
     -o custom-columns=NAME:.metadata.name,LOGSTORAGE:.spec.config.crossClusterDependency.logstorage,TYPE:.spec.config.storage.type,STATUS:.status.phase
   ```

   The destination should be the configured global log-storage cluster, and the module should report its configured storage type.

2. Check every `nevermore` Pod for the same configuration-load failure:

   ```bash
   kubectl -n cpaas-system logs -l app.kubernetes.io/name=nevermore --tail=200 | \
     grep -E 'config_load|max_size|Mountpoint|reload|buffer'
   ```

   A message that the `max_size` total is greater than the `Mountpoint` capacity identifies this cause. A Vector or VRL syntax error, a missing Secret, or a network connection error is a different problem.

3. Check the buffer mount directly:

   ```bash
   kubectl -n cpaas-system exec ds/nevermore -c vector -- df -h /var/lib/vector
   ```

   The expected output is a mounted `/var/lib/vector` filesystem whose capacity is smaller than the combined configured limits when this cause is present.
