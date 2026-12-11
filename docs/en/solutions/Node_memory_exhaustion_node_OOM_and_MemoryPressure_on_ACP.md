---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.x
  - 4.x
---

# Node memory exhaustion, node OOM and MemoryPressure on ACP

## Issue

Typical symptoms:

- Several services restart on their own, for example about once a day, although nobody deploys anything.
- A node OOM alert, high memory on a master, or node memory usage around 98%.
- Pods are `Evicted` with `The node was low on resource: memory`.
- The node shows `MemoryPressure`, or goes `NotReady` and its Pods restart elsewhere. The Pod events read `NodeNotReady: Node is not ready`, then `TaintManagerEviction: Marking for deletion Pod <namespace>/<pod>`, and a replacement Pod is `Scheduled` on another node and starts `Pulling` its image, so each "restart" takes a long time.
- Node events such as `NodeOOM: Out of memory: Kill process <pid> (java) score 1040 or sacrifice child` or `Warning SystemOOM ... System OOM encountered, victim process: java, pid: <pid>`.
- Most nodes sit at high memory while some nodes are almost idle.
- With a memory overcommit ratio of 4, a node hits OOM and goes `NotReady`.
- A master shows abnormal after memory reaches 98% together with a disk I/O spike, then recovers by itself.

When a node runs out of memory, the kubelet evicts Pods (`MemoryPressure`), or the kernel's global OOM killer kills processes. If the kubelet, the container runtime or a node agent is starved or killed, the node goes `NotReady` and all its Pods are recreated elsewhere. The causes below differ in **who** is using the memory, so start with *Diagnostic Steps* to attribute it.

This article does not cover a single container that is OOM-killed by its own limit (see `Application_pod_restart_from_OOMKilled_and_liveness_probe_timeout_on_ACP.md`), or a node whose memory figures disagree between monitoring, the kubelet and the host (`Attempting to reclaim memory` with free memory, high host memory that no process accounts for); see `Node_memory_figures_disagree_between_platform_kubelet_and_host_on_ACP.md`.

## Root Cause

### Cause 1: A process outside Kubernetes on the host consumes memory

Signature: node memory is high, but the sum of Pod memory on the node is far lower. `top` on the node shows a large process whose `/proc/<pid>/cgroup` is **not** under `kubepods`.

Typical examples:

- A Java application (`java -jar <app>.jar`) started directly on the host, not in a container. It drives the node load up (load average above 100 on a node with no swap) until the node hits OOM and goes `NotReady`, repeatedly. `crictl ps -a` finds no container for that process. `dmesg -T | grep oom` shows several processes invoking the OOM killer, and the node events show `NodeOOM: Out of memory: Kill process <pid> (java)`.
- Security or IaaS agents that are not platform components, for example `titanagent`.
- `auditd` leaking memory on a Kylin Linux Advanced Server V10 host. The node load and memory grow in `auditd`; restarting the audit service restores the node, and stopping `auditd` drops memory use.

Memory used by these processes counts against the node, but the scheduler does not see it, because it only accounts for Pod requests.

### Cause 2: Memory overcommit and uneven placement

Signature: `kubectl describe node` shows memory **limits far above 100%** of allocatable (for example 174% or 184%), while requests are much lower than the real use, or are themselves close to the node's limit (98%). Several nodes are near 90% usage while others are idle, and evictions or OOM hit the busy nodes.

Example `Allocated resources` on an affected node: memory requests `15386Mi (98%)`, limits `28954Mi (184%)`; CPU requests `6500m (81%)`, limits `13848m (173%)`, followed by `Warning SystemOOM ... victim process: java`, `NodeNotReady`, `NodeHasSufficientMemory` and `NodeReady`.

The scheduler places Pods by **requests**, not by actual use. If requests are far below real consumption, nodes fill up unevenly and run out of memory. On ACP this is amplified when a cluster **overcommit ratio** is configured: with a ratio of 3, the platform sets each Pod's `request` to 1/3 of its `limit`, so scheduling by request does not reflect real memory use. Other contributing factors:

- Undersized nodes (for example 4 cores and 8 GiB, or a 4-core ARM node with about 6.5 GiB) carrying many containers. The node shows `Normal`, but Pods on it keep crashing from OS-level OOM.
- Dozens of JVM Pods on one node with Transparent Huge Pages in `always` mode and a high compaction failure rate, and little memory reserved for system daemons. Memory fragmentation and cache eviction then cause extra disk I/O. Log bursts from monitoring agents at that time are a reaction to the memory pressure, not its cause; the root cause is application memory sizing (Pod limits, JVM heap and off-heap settings, possible leaks).
- A high overcommit ratio (for example 4) with the default hard eviction threshold `memory.available<100Mi`: eviction starts only when the node is almost out of memory, so the node hits OOM and goes `NotReady` first.

### Cause 3: Control-plane node too small for its workload

Signature: an OOM alert on a master node, often together with alerts for `nevermore`, `vmagent` or `kube-ovn-controller`. `dmesg -T` shows a global OOM (not a memory-cgroup OOM) that killed a large process, for example `vmagent`. Swap is 0.

For example, on a 16 GiB master, `vmagent`, `cluster-enhance`, `kube-apiserver` and other Pods add up to about 14 GiB, plus host and kernel memory. The OOM killer chooses the largest process (here `vmagent`, about 4.7 GiB anonymous RSS); that choice alone does not prove which process caused the OOM. Large requests also crowd the node: a `nevermore` Pod requesting 10529Mi with a 13 Gi limit (81% of the node) while using tens of MiB. A master with only about 7.5 GiB of memory, or with non-platform agents running on it, is too small.

The minimum for a workload-cluster master node is 8 cores and 16 GiB of memory.

### Cause 4: Shared memory between Pods is not bounded by container limits

Signature: every container has a memory limit, yet the node still hits a **system-level** OOM in which random processes are killed. The workloads share a large shared-memory segment across Pods, for example a 50 GiB segment used by 8 containers on a 512 GiB node.

Shared memory used across Pods is not covered by any single container's memory limit. When it grows, it exhausts the node instead of triggering a container OOM.

### Cause 5: Memory nearly exhausted with a disk I/O spike; the kubelet cannot renew its lease

Signature: a node (a master, for example) shows abnormal; disk I/O spikes, then node metrics stop for about half an hour. From that minute the `messages` log shows:

```text
"Housekeeping took longer than expected" err="housekeeping took too long" expected="1s" actual="12.229s"
"Error updating node status, will retry" ... (Client.Timeout exceeded while awaiting headers)
"Failed to update lease" ... context deadline exceeded
```

together with `ExecSync ... DeadlineExceeded` probe failures for `calico-node`. `sar -r` shows memory usage at about 98% at that minute. Later, `dmesg` shows `systemd-journald` killed after a watchdog timeout (`Failed with result 'watchdog'`) and `page allocation failure: order:0, mode:0x800(GFP_NOWAIT)`.

With memory nearly exhausted, the kubelet cannot update the node status or its lease in time, and the node is marked abnormal. The kubelet lines look like a network fault; the memory evidence from `sar -r` is what tells them apart.

### Cause 6: several platform and business processes exhaust a node together

Signature: node events report a system-level OOM and name multiple processes, while the affected Pods show `Last State: Terminated`, `Exit Code: 137`, or `OOMKilled`. The processes can include platform components such as `olm-registry` and `vmstorage`, as well as a Java business process. This is a node-level OOM, not proof that one container alone exceeded its cgroup limit. Review each named Pod's memory limit and the business process separately.

## Resolution

### Cause 1: A process outside Kubernetes on the host consumes memory

1. Identify the process and its owner (*Diagnostic Steps*, step 3). Have the application or agent owner stop, limit or move it. Containerize a business application so it is scheduled and limited like other workloads.
2. For a third-party agent (`titanagent` or similar), escalate to the agent vendor or the IaaS team. These are not platform components.
3. For `auditd` leaking memory, restart the audit service. On Kylin and similar systems, `systemctl restart auditd` is normally refused by the unit, so use `service`:

   ```bash
   service auditd restart
   ps -o pid,rss,cmd -C auditd
   ```

   Report the leak to the OS vendor for a permanent fix.

### Cause 2: Memory overcommit and uneven placement

1. Relieve the node immediately: move Pods off the hottest nodes, or add memory to them. Adding memory to the OOM nodes (for example 8 GiB more) resolves the immediate problem; follow `Node_maintenance_on_ACP_resizing_nodes_and_masters_host_shutdown_and_disk_expansion.md` for the shutdown and resize. On an undersized node, deleting a crashing Pod lets it be rescheduled to a node with enough resources.

   > **Warning:** Deleting the Pod restarts it; a single-replica service is briefly down. Precondition: only when the Pod is controller-managed and its node shows memory overcommit or is undersized (signature above). If the scheduler puts it back on the same node, cordon that node first (`kubectl cordon <node-name>`) and uncordon it afterwards.

   ```bash
   kubectl delete pod <pod-name> -n <namespace>
   kubectl get pod -n <namespace> -o wide | grep <deployment-name>
   ```

2. Bring requests closer to real usage for the large consumers, so the scheduler sees the real load. If a cluster overcommit ratio is configured, review whether it suits the workload: with ratio N, request = limit / N.
3. For JVM workloads, have the application team review Pod memory limits, JVM heap and off-heap sizing, and possible memory leaks.
4. Keep monitoring node memory after the change. Services stop restarting once the node memory pressure is gone.
5. With a high overcommit ratio, raise the kubelet hard eviction threshold so that eviction starts before the node runs out of memory. There is no fixed value; size it to the node. A higher threshold also lowers Allocatable by the same amount.

   > **Warning:** A syntax error in `/var/lib/kubelet/config.yaml` stops the kubelet (node `NotReady`), and a larger threshold evicts Pods earlier. Precondition: back up the file and change one node first. Rollback: restore the copy and restart the kubelet.

   ```bash
   cp -a /var/lib/kubelet/config.yaml /var/lib/kubelet/config.yaml.bak
   grep -n -A4 'evictionHard' /var/lib/kubelet/config.yaml
   vi /var/lib/kubelet/config.yaml      # evictionHard: memory.available: "<new-threshold>"
   systemctl restart kubelet
   kubectl describe node <node-name> | grep -E -A7 '^Allocatable:'
   ```

   Without an `evictionHard` block, the kubelet uses its default (`memory.available<100Mi`). When adding one, also set `nodefs.available`, `imagefs.available` and `nodefs.inodesFree`, because a custom `evictionHard` replaces the whole default map.

### Cause 3: Control-plane node too small for its workload

1. Expand the master to at least 8 cores and 16 GiB. Where the OOM recurs, give it more memory than that, according to the observed usage. Resize masters one at a time, as described in `Node_maintenance_on_ACP_resizing_nodes_and_masters_host_shutdown_and_disk_expansion.md`.
2. Remove non-platform agents from the masters, or limit them.
3. If all `nevermore` replicas stay below 10% of their memory limit for seven days, their limit can be reduced (for example from 13G to 3G) to free requested memory on the master. Expanding node memory remains the primary fix.

### Cause 4: Shared memory between Pods is not bounded by container limits

Back the shared memory with a size-capped `tmpfs` on the node, and mount it into the Pods as `/dev/shm`. The total shared memory then cannot exceed the tmpfs size. Size it from the node's actual free memory, without overcommitting.

```bash
mkdir -p /mnt/shm-shared
mount -t tmpfs -o size=20G tmpfs /mnt/shm-shared
df -h /mnt/shm-shared
```

To keep the mount across reboots, add a line to `/etc/fstab`:

```text
tmpfs  /mnt/shm-shared  tmpfs  size=20G  0 0
```

Mount it into each Pod that shares the segment:

```yaml
spec:
  containers:
    - name: <container-name>
      volumeMounts:
        - name: shared-shm
          mountPath: /dev/shm
  volumes:
    - name: shared-shm
      hostPath:
        path: /mnt/shm-shared
        type: Directory
```

Pin these Pods to the nodes that have the mount (nodeSelector or affinity). Keep the sum of container limits plus the tmpfs size below the node's allocatable memory. Validate the design on one node before rolling it out.

### Cause 5: Memory nearly exhausted with a disk I/O spike; the kubelet cannot renew its lease

The node usually recovers by itself. Confirm it is `Ready`, then find the memory consumer while the sysstat history still covers the window (*Diagnostic Steps*, step 7), and continue with Cause 1 or Cause 3. If the node stays unreachable, follow Cause 4 of `Node_NotReady_caused_by_network_storage_or_host_level_faults_on_ACP.md`.

### Cause 6: several platform and business processes exhaust a node together

1. Use the Diagnostic Steps to confirm a system-level OOM and identify the named processes and their Pods. Check the node's allocatable memory and current usage before changing limits.
2. For a platform component named by the OOM event, raise its memory limit in the configuration that owns the component. In the confirmed pattern, doubling the `olm-registry` limit from `1Gi` to `2Gi` and the `vmstorage` limit from `1000Mi` to `2000Mi` restored the component status. Apply values that fit the node; increasing a limit without enough node memory can worsen a node-level OOM.

   > **Warning:** Changing a component's memory limit recreates or restarts its Pod and temporarily interrupts that component. Do this only after the OOM event identifies the component and the node has capacity for the new limit. Back up the owning configuration first. Rollback: restore the previous limit in that configuration.

3. A Java process identified as a business process requires review by the business application owner; do not change its resources as though it were an ACP component. Confirm that the named components remain Running and that no new system-level OOM events occur.

## Diagnostic Steps

1. Confirm the node condition and recent evictions or OOM events:

   ```bash
   kubectl describe node <node-name> | grep -E 'MemoryPressure|Ready'
   kubectl describe node <node-name> | sed -n '/Allocated resources:/,/Events:/p'
   kubectl get events -A --field-selector reason=Evicted --sort-by=.lastTimestamp | tail -n 20
   kubectl get events -A --sort-by=.lastTimestamp | grep -iE 'oom|SystemOOM|reclaim memory' | tail -n 20
   kubectl get events -A --sort-by=.lastTimestamp | grep -E 'TaintManagerEviction|NodeNotReady' | tail -n 20
   ```

   `TaintManagerEviction` events for an application's Pods right after `NodeNotReady` explain "restarts with nobody deploying": the Pods were evicted from the `NotReady` node and recreated elsewhere. In `Allocated resources`, limits well above 100% indicate overcommit (Cause 2).

2. Compare Pod usage with node usage. A large gap means memory is used outside Pods (Cause 1):

   ```bash
   kubectl top node <node-name>
   kubectl top pod -A --sort-by=memory | head -n 20
   kubectl get pods -A -o wide --field-selector spec.nodeName=<node-name>
   ```

3. On the node, list the largest processes and check whether each one belongs to a Pod:

   ```bash
   free -m
   ps -eo pid,ppid,rss,etime,cmd --sort=-rss | head -n 15
   cat /proc/<pid>/cgroup     # a path containing "kubepods" is a Pod container; anything else is a host process
   systemctl status <pid> --no-pager | head -n 5   # the owning systemd unit of a host process
   crictl ps -a | grep <process-or-app-name>       # no match supports a host process (Docker nodes: docker ps -a)
   ```

4. Read the kernel OOM records. `Memory cgroup out of memory` is normally a container limit. If the `oom-kill:` line shows `oom_memcg=/kubepods.slice` (or `/kubepods`), the cgroup of all Pods ran out. `Out of memory: Killed process` without a cgroup prefix is a node-level global OOM (Cause 2, 3 or 4):

   ```bash
   dmesg -T | grep -iE 'out of memory|oom-kill|Killed process' | tail -n 30
   dmesg -T | grep -oE 'oom_memcg=[^,]+' | sort | uniq -c
   grep -iE 'oom|Killed process' /var/log/messages | tail -n 30
   ```

5. Map a container ID from those messages to its Pod:

   ```bash
   crictl inspect <container-id> | grep -E '"io.kubernetes.pod.(name|namespace)"'
   ```

6. Check the THP mode and compaction failures on JVM-heavy nodes (Cause 2):

   ```bash
   cat /sys/kernel/mm/transparent_hugepage/enabled
   grep -E 'compact_(stall|fail|success)' /proc/vmstat
   ```

7. Reconstruct memory and I/O history for a window that has passed (Cause 5). `<DD>` is the day of the month:

   ```bash
   sar -r -f /var/log/sa/sa<DD> | grep "<HH>:"
   sar -d -f /var/log/sa/sa<DD> | grep "<HH>:"
   dmesg -T | grep -E 'page allocation failure|watchdog' | tail -n 20
   ```

   `%memused` near 98% at the minute the node went abnormal confirms Cause 5 rather than a network fault.

8. When the OOM event names several processes, map each process to its Pod and read its memory limit (Cause 6):

   ```bash
   kubectl get pods -A --field-selector spec.nodeName=<node-name> -o jsonpath='{range .items[*]}{.metadata.namespace}/{.metadata.name}{"\t"}{range .spec.containers[*]}{.name}={.resources.limits.memory} {end}{"\n"}{end}'
   journalctl -k --since "<start-time>" --until "<end-time>" | grep -E 'Out of memory|Killed process|oom-kill'
   ```

   Expected: the kernel output names the processes, and the Pod list shows the corresponding component limits. `Memory cgroup out of memory` identifies a container-level limit; a system-level `Killed process` line identifies node-wide exhaustion.

## Related Information

- `Node_memory_figures_disagree_between_platform_kubelet_and_host_on_ACP.md`: `Attempting to reclaim memory` with free memory, Allocatable far below Capacity, kernel slab leaks, page cache.
- `Node_NotReady_caused_by_network_storage_or_host_level_faults_on_ACP.md`: memory pressure turning into storage I/O storms and cascading `NotReady`.
- `Node_maintenance_on_ACP_resizing_nodes_and_masters_host_shutdown_and_disk_expansion.md`: adding memory to a node.
- `Distinguishing_JVM_heap_growth_from_page_cache_in_container_memory_metrics.md`
