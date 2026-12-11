---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# High-volume application logs are missing because nevermore cannot keep up on ACP

## Issue

During a load test, application logs are emitted at a high rate, often after the application log level is changed to `debug`. A search for a field in the live or recent application logs returns no results, while older logs are present. The ClickHouse storage CPU and memory remain normal, but the `nevermore` log collector's CPU is saturated.

## Root Cause

`nevermore` cannot process the incoming log volume fast enough. Log uploads can time out or disconnect before a complete request body reaches the next stage. An incomplete body is discarded instead of being written to ClickHouse, so the affected entries never become searchable. Increasing resources may not remove the bottleneck when the input rate remains above the collector's processing capacity.

## Resolution

1. End the load test or return the application to its normal log level. Do not use high-volume `debug` logging for a sustained production workload unless the collection capacity has been validated.

2. For a load test that must generate a large amount of output, write the test logs directly to a persistent volume instead of sending them through the platform log collection path. Mount a PVC backed by the required storage, such as NFS, and configure the application to write its test log files there.

   > **Warning:** Changing an application's log destination can stop the current log stream or fill the mounted volume. Make this change only when the volume is mounted and has enough capacity, and after confirming that the test can read the files from the new location. Roll back by restoring the original application logging configuration.

3. Confirm that the collector queue stops growing and that new application logs become searchable. The metric below can be used to observe the rate of log records emitted by `nevermore`:

   ```promql
   sum by (node) (rate(nevermore_output_record_total{flavor="log"}[5m]))
   ```

## Diagnostic Steps

1. Check the log collection monitoring panel and compare the affected node with a normal node. A collector CPU limit that stays saturated during the missing-log interval supports this cause.

2. Inspect the collector logs for the affected period. Incomplete or timed-out upload bodies, together with high input volume, support this cause. Normal ClickHouse resource usage does not rule it out because the loss occurs before storage.

3. Check the output rate with the PromQL expression above. A high rate coinciding with the missing interval supports a collection-capacity problem; it is not a universal capacity limit and must not be used as a fixed throughput guarantee.

4. If the collector is not saturated and the ClickHouse storage reports errors or resource exhaustion, investigate the storage and downstream pipeline instead.
