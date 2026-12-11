---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# System and application logs are delayed because the nevermore buffer is full on ACP

## Issue

System and application logs from only some nodes arrive about an hour late. Time synchronization is normal, Kafka shows no backlog, and the log storage component's CPU and memory usage are low. The affected nodes have a rapidly growing `/cpaas/log/data/diskqueue` directory with many `.seg` files. Increasing the `nevermore` CPU allocation can lower its instantaneous CPU percentage but may not remove the delay.

## Root Cause

The affected nodes are receiving more log data than `nevermore` can collect and forward. The collector first queues data locally, so the backlog accumulates in its buffer even when Kafka and the downstream log store have capacity. The delay persists until the collector can process the accumulated input faster than it arrives. There is no confirmed parameter in this case that removes the bottleneck.

## Resolution

1. Confirm the backlog on each affected node:

   ```bash
   du -sh /cpaas/log/data/diskqueue
   find /cpaas/log/data/diskqueue -maxdepth 1 -type f -name '*.seg' -printf '%TY-%Tm-%Td %TH:%TM %s %p\n' | sort | tail
   ```

2. Compare the affected nodes with nodes whose logs are current. A larger queue and faster `.seg` creation on the affected nodes supports a collector-capacity problem.

3. Reduce the incoming log volume where possible. End a high-volume load test or return temporary `debug` logging to its normal level. If a workload must generate high-volume test output, write that output to a persistent volume rather than the platform collection path.

   > **Warning:** Changing an application's logging configuration can stop its current log stream or fill the destination volume. Make the change only after confirming the destination is mounted and has sufficient capacity. Roll back by restoring the previous logging configuration.

4. Platform guidance for this limitation is to move to a platform version that uses `vector` instead of `nevermore`. Plan and validate that change according to the platform upgrade procedure; the source of this article does not confirm that the upgrade has been completed or that it restored the delayed logs.

5. Do not delete the `.seg` files merely to make the directory smaller. They are queued log data; deleting them creates a permanent gap in the log history.

   > **Warning:** Deleting queued segment files discards logs that have not been forwarded. Do so only when losing that interval is explicitly accepted and the queue is being handled by a documented recovery procedure. Rollback is not available for deleted records.

## Diagnostic Steps

1. Check time synchronization on the affected nodes. Normal time does not explain away a large local queue; it helps distinguish this issue from timestamp skew.

2. Check Kafka monitoring for consumer lag. No Kafka backlog together with a growing node-local `diskqueue` points to collection before Kafka rather than Kafka consumption.

3. Check `nevermore` resources and metrics for the affected node. High collector CPU during `.seg` growth supports the cause; low ClickHouse CPU and memory do not rule it out.

4. Check the queue paths:

   ```bash
   du -sh /cpaas/log/data/diskqueue
   ls -lh /cpaas/log/data/diskqueue | tail
   ```

   A large queue with newly generated segment files is the expected signature. If the queue is small and the log store reports errors, investigate the downstream storage path instead.
