---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Elasticsearch log Pod restarts on a vm.max_map_count bootstrap check because a sysctl file sets a lower value on ACP

## Issue

One Pod of the platform log storage (`cpaas-elasticsearch-<n>` in `cpaas-system`, for example on the `global` cluster) keeps restarting, and its restart count keeps growing while the other Elasticsearch Pods are `Running`. The log of the `cpaas-elasticsearch` container before the restart shows:

```text
[1] bootstrap checks failed. You must address the points described in the following [1] lines before starting Elasticsearch.
bootstrap check failure [1] of [1]: max virtual memory areas vm.max_map_count [262114] is too low, increase to at least [262144]
ERROR: Elasticsearch did not exit normally - check the logs at /usr/share/elasticsearch/logs/prod-alauda.log
```

The node does contain a sysctl file that sets `vm.max_map_count=262144`, so the setting looks correct at first glance.

## Root Cause

### Cause 1: a sysctl file applied later sets vm.max_map_count below 262144

Elasticsearch in production mode runs bootstrap checks at startup and exits when `vm.max_map_count` on the node is below `262144`. The platform deployment documentation recommends `vm.max_map_count=262144` on every node that runs Elasticsearch.

A node can carry the same key in several sysctl files. `sysctl --system` (and the boot-time load) applies `/etc/sysctl.d/*.conf` in file-name order and `/etc/sysctl.conf` last, so the value from the last file that sets the key is the one the kernel uses. When `/etc/sysctl.d/99-sysctl.conf` and `/etc/sysctl.conf` set a lower value (for example the mistyped `262114`) while another file such as `/etc/sysctl.d/99-tke.conf` sets `262144`, the lower value wins. The Elasticsearch Pod scheduled on that node fails its bootstrap check and restarts in a loop.

On many distributions `/etc/sysctl.d/99-sysctl.conf` is a symbolic link to `/etc/sysctl.conf`, which is why both files show the same value.

## Resolution

### Cause 1: a sysctl file applied later sets vm.max_map_count below 262144

Run these steps on the node that hosts the restarting Pod (Diagnostic Step 1 shows which node).

1. Find every file that sets the key, and the value currently in effect:

   ```bash
   grep -rn 'vm.max_map_count' /etc/sysctl.conf /etc/sysctl.d/ /run/sysctl.d/ /usr/lib/sysctl.d/ 2>/dev/null
   ls -l /etc/sysctl.d/99-sysctl.conf
   sysctl vm.max_map_count
   ```

2. Set `vm.max_map_count=262144` in every file that sets a lower value. If `/etc/sysctl.d/99-sysctl.conf` is a symbolic link to `/etc/sysctl.conf`, editing either one changes both.

   ```bash
   cp /etc/sysctl.conf /etc/sysctl.conf.bak
   vi /etc/sysctl.d/99-sysctl.conf    # set vm.max_map_count=262144
   ```

3. Load the files again and check the value in effect:

   ```bash
   sysctl --system | grep max_map_count
   sysctl vm.max_map_count
   ```

   Expected: `vm.max_map_count = 262144`.

4. Wait for the next restart attempt of the Pod; it passes the bootstrap check and becomes `Running (1/1)`:

   ```bash
   kubectl -n cpaas-system get pods -o wide | grep cpaas-elasticsearch
   ```

5. Check the other nodes that can run Elasticsearch in the same way (step 1), so that the Pod does not fail again when it is rescheduled.

## Diagnostic Steps

1. Find the restarting Pod, its node, and the log before the last restart:

   ```bash
   kubectl -n cpaas-system get pods -o wide | grep cpaas-elasticsearch
   kubectl -n cpaas-system logs <es-pod> -c cpaas-elasticsearch --previous --tail=50
   ```

   `bootstrap check failure ... max virtual memory areas vm.max_map_count [<value>] is too low, increase to at least [262144]` confirms Cause 1. The value in brackets is the value in effect on the node.

2. On that node, compare the value in effect with the files:

   ```bash
   sysctl vm.max_map_count
   grep -rn 'vm.max_map_count' /etc/sysctl.conf /etc/sysctl.d/
   ```

   A value in effect below `262144` together with at least one file that sets that lower value identifies the file to correct. If every file says `262144` but the value in effect is lower, something changed it at runtime; run `sysctl --system` and check again.

3. Other start failures of the same Pods have different log lines: an out-of-memory kill or a Java heap error points to resources, and `Cannot start this node because it holds metadata for indices of version [7.17.28]` after a move to Elasticsearch 8 is covered in [Elasticsearch log storage does not start on 8 because it holds metadata for indices older than 7 on ACP](Elasticsearch_log_storage_does_not_start_on_8_because_it_holds_metadata_for_indices_older_than_7_on_ACP.md).
