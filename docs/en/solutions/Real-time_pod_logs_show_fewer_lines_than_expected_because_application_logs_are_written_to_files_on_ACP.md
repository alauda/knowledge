---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.2
---

# Real-time pod logs show fewer lines than expected because application logs are written to files on ACP

## Issue

The workload's real-time **Logs** page, and `kubectl logs`, show only a few hundred lines even though the application has retained a much larger log file. Selecting `1k` lines does not make the page show 1,000 lines. The same small number of lines is displayed through the console and the Kubernetes API.

## Root Cause

### Cause 1: the real-time view reads stdout, while the large application log is a file

The workload Logs page and `kubectl logs` read the current container's standard output (`stdout`). The `Lines` selector is a maximum display buffer, not a promise to fill that number of lines. If the current container has only a few hundred lines in `stdout`, selecting `1k` displays only those lines.

A large log file retained by the application is a different data source. It is not included in the real-time `stdout` stream. Platform application-log search can include file logs only when the log collector has been configured with the file path; collection of `stdout` alone does not collect arbitrary files in the container.

## Resolution

### Cause 1: the real-time view reads stdout, while the large application log is a file

1. Compare the API stream with the real-time page:

   ```bash
   kubectl logs -n <namespace> <pod> -c <container> --tail=1000 | wc -l
   ```

   If this returns a few hundred lines and matches the page, the page is showing the available `stdout` stream rather than truncating a 1,000-line stream.

2. Check whether the large log is written to a file inside the container:

   ```bash
   kubectl exec -n <namespace> <pod> -c <container> -- du -sh <log-directory>
   ```

   A large directory here confirms that the application file log is separate from the stream returned by `kubectl logs`.

3. Use the real-time page's `Lines` selector to request more `stdout` when the stream contains more data. The available choices include `1k`, `10k`, and `100k`; the selected value remains an upper limit.

4. To search historical application file logs, open **Operations Center > Logs > Log Query** and search the Pod name over the relevant time range. This works only for files that were collected and are still within the configured retention period. If file logs are required, configure the log collector with the application's log-file path according to the logging-plugin configuration; changing the real-time page cannot make it read that file.

5. If the application should appear in real-time logs, configure it to write the required records to the container's `stdout` in addition to, or instead of, the file. Then verify the stream:

   ```bash
   kubectl logs -n <namespace> <pod> -c <container> --tail=1000
   ```

## Diagnostic Steps

1. Compare the number of lines returned by Kubernetes with the page's number of lines:

   ```bash
   kubectl logs -n <namespace> <pod> -c <container> --tail=1000 | wc -l
   ```

   The expected output for this cause is fewer lines than the selected `1k` limit, with the same result in the page and the command.

2. Check the first available timestamp in the current container stream:

   ```bash
   kubectl logs -n <namespace> <pod> -c <container> --timestamps | head -n 1
   ```

   This identifies how far back the current `stdout` stream goes. A recently restarted container has a new current stream; use its previous-log view while the Pod still exists and has restarted.

3. Check the application's file log separately:

   ```bash
   kubectl exec -n <namespace> <pod> -c <container> -- du -sh <log-directory>
   ```

   A large file log together with a short `kubectl logs` result confirms that the two sources are being compared as though they were one.

4. Compare a normal Pod that uses the same container image or workload configuration:

   ```bash
   kubectl logs -n <namespace> <other-pod> -c <container> --tail=1000 | wc -l
   ```

   Different `stdout` counts can indicate that the affected Pod writes more of its output to files, even when the Pods have otherwise similar configuration.
