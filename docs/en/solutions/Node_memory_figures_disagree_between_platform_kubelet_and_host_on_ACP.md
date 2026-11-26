---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.x
  - 4.x
---

# Node memory figures disagree between platform monitoring, kubelet and the host on ACP

## Issue

Typical symptoms:

- Platform monitoring shows a master at about 25% memory, but the server's own monitoring alerts at over 90%.
- Master memory usage is high, but no process uses much.
- Pods cannot start, and the event reports `Attempting to reclaim memory`, although `free` on the node shows plenty of free memory.
- Pods cannot get memory although the node is mostly empty.
- `top` or `free` on a master shows memory as "full", but most of it is `buff/cache`, and the question is what is using it and how to release it.
- System cache (`buff/cache`) uses a lot of memory and there is concern that it will trigger OOM; the question is whether the platform can limit the file cache or tune its reclaim.
- A master keeps reporting memory-pressure evictions. Actual memory utilization is not high, but `buff/cache` is large, and clearing the cache stops the evictions.

In each case one view of node memory (platform monitoring, the kubelet's view, process and Pod accounting, or `free` on the host) disagrees with another. The causes below differ in which figure is misleading and why. If the node really is full and the memory belongs to processes or Pods, see `Node_memory_exhaustion_node_OOM_and_MemoryPressure_on_ACP.md` instead.

## Root Cause

### Cause 1: Kernel slab memory leak (`SUnreclaim`, `kmalloc-32`) on CentOS 7

Signature: `free` on the host shows little available memory and the host raises memory alerts, while the sum of process RSS and Pod memory is far lower, and platform monitoring may show a much lower usage than the host. `/proc/meminfo` shows a huge `SUnreclaim`, and `slabtop -o` shows one cache, `kmalloc-32`, holding almost all of it. The node runs CentOS 7, for example with kernel `3.10.0-1160.95.1.el7.x86_64`.

Example values from a 32 GiB master with no swap and no business containers:

```text
# free -m
total 31993  used 28741  free 510  buff/cache 2741  available 2842
# /proc/meminfo
AnonPages:  6570136 kB
Slab:      22334600 kB
SReclaimable: 360444 kB
SUnreclaim: 21974156 kB
# process RSS sum
RSS sum: 7.12 GiB
# slabtop -o
kmalloc-32  682241792 objects  100% active  cache size 21320056K
```

The largest process is `kube-apiserver` at about 2.8 GB RSS; no container or process accounts for the rest. The platform node view can show about 25% memory usage while the host alerts above 90% with `available` below 6% of total, and `kubectl describe node` can still show `MemoryPressure False`. `lsmod` shows `openvswitch`, `geneve` and `udp_tunnel` loaded, and memory-analysis tools attribute the `SUnreclaim` growth to the `virtio_ring` and `openvswitch` modules (a call chain through the Geneve tunnel to the virtio-net transmit path).

This is the known CentOS 7 `virtio_ring` kernel memory leak. The leaked memory is kernel slab memory, so it is invisible to container and process accounting, and it leaves the node at risk of OOM.

### Cause 2: `Attempting to reclaim memory` with free memory: cgroup accounting mismatch on TencentOS 3.1 arm64

Signature: Pods fail to start with the kubelet eviction message `Attempting to reclaim memory`, but `free` shows ample free memory. Dropping caches and restarting the kubelet recovers the node, but the cache keeps growing back. `/sys/fs/cgroup/memory/memory.usage_in_bytes` disagrees with `/proc/meminfo`, and the memory check in step 4 of *Diagnostic Steps* gives a **negative** available value:

```text
memory.capacity_in_bytes 67984818176
memory.usage_in_bytes 94871224320
memory.total_inactive_file 26753630208
memory.working_set 68117594112
memory.available_in_bytes -132775936
memory.available_in_mb -126
```

The root cgroup reports more usage (about 88 GiB) than the node has memory (about 63 GiB). On TencentOS 3.1 arm64, the root cgroup memory accounting can become inconsistent with the system's real usage. The kubelet computes node memory from the root cgroup, so it sees inflated usage and starts eviction. This is an operating system issue that the OS vendor must fix.

### Cause 3: Allocatable memory is far below capacity

Signature: `kubectl describe node` shows, for example, `Capacity: memory: 4016652Ki` but `Allocatable: memory: 1061388Ki`. Pods whose memory requests exceed what is left stay unschedulable, although the node is mostly empty.

Allocatable is capacity minus the kubelet reservations (`kubeReserved`, `systemReserved`) and the hard eviction threshold. On a small node, reservations sized for larger nodes leave little for Pods.

### Cause 4: Memory looks full, but it is page cache

Signature: `top` shows, for example, `MiB Mem : 30813.2 total, 5092.0 free, 7950.3 used, 18165.6 buff/cache` with `22862.9 avail Mem`. The largest processes are `kube-apiserver` (a few GiB) and `etcd`; every other process is at about 1% of memory or less. There is no OOM and no `MemoryPressure`.

Most of the "used" memory is page cache, which the kernel reclaims automatically when processes need memory. The figure that matters is `avail Mem` (`MemAvailable`), not `used` plus `buff/cache`. High-frequency read and write workloads (log writers, object storage such as MinIO) drive the cache up. Page cache that a container causes is charged to its memory cgroup, so a workload with a memory limit cannot grow its cache beyond that limit.

The platform does not support adjusting the system cache reclaim mechanism or setting an upper limit for the file cache.

### Cause 5: MemoryPressure evictions while buff/cache is high and process use is not

Signature: a node (for example a master) repeatedly reports memory-pressure evictions. Actual utilization is not high, `free` shows a large `buff/cache`, and clearing the cache stops the evictions.

This differs from Cause 4 because the kubelet is actually evicting. It shows neither the negative available value of Cause 2 nor the `SUnreclaim` / `kmalloc-32` leak of Cause 1. If process RSS or Pod memory explains the pressure, see `Node_memory_exhaustion_node_OOM_and_MemoryPressure_on_ACP.md`.

## Resolution

### Cause 1: Kernel slab memory leak (`SUnreclaim`, `kmalloc-32`) on CentOS 7

1. Upgrade the kernel to a release that fixes the leak. Plan it with the OS owner and apply it node by node, draining each node first.
2. Until then, rebooting the host frees the leaked memory and stops the alerts for a while; the leak then grows again. Track `SUnreclaim` so the reboot can be scheduled before the node runs out of memory.

   > **Warning:** Rebooting a master takes its kube-apiserver and etcd member offline until it is back, and all its Pods restart. Precondition: only when `SUnreclaim` holds most of the used memory and `slabtop` shows it in one cache (*Diagnostic Steps*, step 1), the other masters are healthy, and etcd is backed up. Reboot one master at a time. A reboot cannot be undone.

   ```bash
   kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data --timeout=10m
   systemctl reboot
   kubectl uncordon <node-name>    # after the node is Ready
   ```

3. Clearing caches is a temporary mitigation only. It releases page cache and reclaimable slab (`SReclaimable`), not the leaked `SUnreclaim`; compare the values before and after.

   > **Warning:** Dropping caches discards the page cache node-wide, and I/O-heavy workloads slow down while it refills. Precondition: accept that short slowdown. Safe to repeat; no rollback is needed.

   ```bash
   grep -E 'SReclaimable|SUnreclaim' /proc/meminfo
   sync; echo 3 > /proc/sys/vm/drop_caches
   grep -E 'SReclaimable|SUnreclaim' /proc/meminfo
   ```

### Cause 2: `Attempting to reclaim memory` with free memory: cgroup accounting mismatch on TencentOS 3.1 arm64

1. Drop caches to recover temporarily.

   > **Warning:** Dropping caches discards the page cache and dentry/inode caches node-wide. I/O-heavy workloads see a short performance drop while caches refill. Precondition: the cgroup-versus-`/proc/meminfo` mismatch in *Diagnostic Steps*, step 4, is confirmed. Safe to repeat; no rollback is needed.

   ```bash
   sync
   echo 3 > /proc/sys/vm/drop_caches
   ```

2. If Pods still report `Attempting to reclaim memory`, restart the kubelet. Running containers are not stopped.

   ```bash
   systemctl restart kubelet
   ```

3. The permanent fix has to come from the OS vendor (a kernel fix for the cgroup accounting). Until then the mismatch grows back and the workaround has to be repeated.

### Cause 3: Allocatable memory is far below capacity

Lower the memory requests of the affected Pods so they fit within Allocatable, or give the node more memory. If the reservation itself is wrong for the node size, compare the `kubeReserved`, `systemReserved` and `evictionHard` values in `/var/lib/kubelet/config.yaml` with a healthy node of the same size before changing anything.

### Cause 4: Memory looks full, but it is page cache

1. Confirm that `avail Mem` / `MemAvailable` is large and that the node has no `MemoryPressure` and no OOM (*Diagnostic Steps*, steps 1, 2 and 6). Then no action is required: keep observing. The kernel releases the cache when processes need memory.
2. Find out which workloads drive the cache (step 6). Have the owners of heavy writers, such as applications writing large volumes of log files, check whether that write volume is expected.
3. If the cache still has to be released, restart the affected nodes one at a time.

   > **Warning:** Restarting a node restarts all its Pods; on a master, its kube-apiserver and etcd member are offline until it is back. Precondition: the other masters are healthy. For masters, wait until the first restarted node is `Ready` and its platform components are `Running` before restarting the next one. A restart cannot be undone.

   ```bash
   kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data --timeout=10m
   systemctl reboot
   kubectl uncordon <node-name>    # after the node is Ready
   kubectl get pods -A -o wide --field-selector spec.nodeName=<node-name> | grep -v -E 'Running|Completed'
   ```

### Cause 5: MemoryPressure evictions while buff/cache is high and process use is not

Clear the page cache; that stops the memory-pressure evictions. First confirm that this is not Cause 1 or Cause 2 (*Diagnostic Steps*, steps 1 and 4).

> **Warning:** The command drops page cache, dentries and inodes for the whole node, so reads from disk are slower until those caches fill again. Precondition: the node is reporting memory-pressure evictions, `free` shows a large `buff/cache`, process RSS does not explain the pressure, and the available figure from step 4 is not negative. No rollback is needed; the kernel rebuilds the cache as files are read. Safe to repeat.

```bash
free -m
grep -E '^(MemAvailable|Cached|Buffers):' /proc/meminfo
sync
echo 3 > /proc/sys/vm/drop_caches
free -m
kubectl describe node <node-name> | grep -E 'MemoryPressure|Ready'
```

Check `MemoryPressure` again after the drop.

## Diagnostic Steps

1. Compare the host's memory with process accounting, and look at slab memory (Cause 1):

   ```bash
   free -m
   grep -E 'MemTotal|MemFree|MemAvailable|AnonPages|Shmem|Slab|SReclaimable|SUnreclaim' /proc/meminfo
   ps -e -o rss= | awk '{s+=$1} END {printf "RSS sum: %.2f GiB\n", s/1024/1024}'
   slabtop -o | head -n 15
   uname -r; head -n 2 /etc/os-release
   ```

   `SUnreclaim` much larger than `AnonPages`, an RSS sum far below `used`, and one dominant cache in `slabtop` (`kmalloc-32`) point to a kernel slab leak. A large `buff/cache` with a large `available` and a small `SUnreclaim` points to Cause 4.

2. Compare with the platform and kubelet view:

   ```bash
   kubectl top node <node-name>
   kubectl describe node <node-name> | grep -E 'MemoryPressure|Kernel Version|OS Image'
   kubectl top pods -A --sort-by=memory | head -n 10
   ```

3. Look for kernel allocation failures that accompany a leak:

   ```bash
   dmesg -T | grep -E "slab|alloc|memory" | tail -n 20
   ```

4. Check the root cgroup accounting against the system view (Cause 2, cgroup v1 nodes). The kubelet's working set is `memory.usage_in_bytes` minus `total_inactive_file`; this script repeats its calculation:

   ```bash
   cap=$(( $(awk '/MemTotal/ {print $2}' /proc/meminfo) * 1024 ))
   usage=$(cat /sys/fs/cgroup/memory/memory.usage_in_bytes)
   inactive=$(awk '/^total_inactive_file/ {print $2}' /sys/fs/cgroup/memory/memory.stat)
   ws=$(( usage > inactive ? usage - inactive : 0 ))
   avail=$(( cap - ws ))
   echo "memory.capacity_in_bytes $cap"; echo "memory.usage_in_bytes $usage"
   echo "memory.total_inactive_file $inactive"; echo "memory.working_set $ws"
   echo "memory.available_in_bytes $avail"; echo "memory.available_in_mb $(( avail / 1024 / 1024 ))"
   ```

   `memory.usage_in_bytes` larger than the capacity, and a negative `memory.available_in_bytes`, confirm Cause 2.

5. Check Capacity against Allocatable, and the kubelet reservations (Cause 3):

   ```bash
   kubectl describe node <node-name> | grep -E -A7 '^(Capacity|Allocatable):'
   grep -E -A4 'kubeReserved|systemReserved|evictionHard' /var/lib/kubelet/config.yaml
   ```

6. Measure the page cache share and find the heaviest writers (Cause 4):

   ```bash
   grep -E '^(MemTotal|MemAvailable|Cached|Buffers|Dirty|Writeback):' /proc/meminfo
   pidstat -d 1 5
   top -b -o %MEM -n 1 | head -n 20
   ```

   A large `Cached` together with a large `MemAvailable` is cache the kernel can reclaim. Processes with a high `kB_wr/s` are the ones driving it.

7. For memory-pressure evictions with a large `buff/cache` (Cause 5), run steps 1 and 4 first, then:

   ```bash
   kubectl describe node <node-name> | grep -E 'MemoryPressure|Eviction'
   kubectl get events -A --field-selector involvedObject.name=<node-name> --sort-by=.lastTimestamp | grep -iE 'evict|memory' | tail
   ```

   Cause 5 applies only when steps 1 and 4 match neither Cause 1 nor Cause 2, utilization is not high, and `buff/cache` is the large consumer.

## Related Information

- `Node_memory_exhaustion_node_OOM_and_MemoryPressure_on_ACP.md`: memory really used by host processes, Pods or shared memory.
- `Pods_Pending_with_Insufficient_Memory_While_Nodes_Show_Free_Memory.md`
- `How_kubectl_top_calculates_container_memory_as_the_cgroup_working_set_on_ACP.md`
