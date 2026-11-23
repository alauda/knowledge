---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Node NotReady with neighbor table overflow because gc_thresh is too low for the Pods on a Kube-OVN node on ACP

## Issue

A node of a Kube-OVN cluster becomes abnormal or `NotReady`, Pod networking on it fails, and the kernel log fills with:

```text
kernel: neighbour: arp_cache: neighbor table overflow!
```

The message can repeat hundreds of thousands of times within a few hours. The `cni-server` container of the Kube-OVN CNI Pod on that node can be created again and again during the same period. Its log then ends with the node gateway check failing, and its probes on port `10665` fail:

```text
failed to init ovn0 check: write ip 0.0.0.0-><join-gateway>: sendmsg: invalid argument
"failed to initialize node gateway" err="write ip 0.0.0.0-><join-gateway>: sendmsg: invalid argument"
``` Raising the kernel parameters `net.ipv4.neigh.default.gc_thresh1/2/3` returns the node to `Ready`.

A common reading is that a Kube-OVN fault floods ARP requests to every Pod interface and that raising `gc_thresh3` only hides it. Check the evidence below before you accept that reading: on a node with many Pods, the usual cause is that the thresholds are too low for the number of neighbor entries the Pods need.

## Root Cause

### Cause 1: gc_thresh3 is smaller than the total neighbor entries of all Pod network namespaces on the node

The kernel IPv4 neighbor (ARP) table holds the entries of every network namespace on the node, the host and each Pod. Its size is bounded by the node-level settings:

- `net.ipv4.neigh.default.gc_thresh1`: below this number, entries are not garbage-collected.
- `net.ipv4.neigh.default.gc_thresh2`: above this number, the kernel collects entries more aggressively.
- `net.ipv4.neigh.default.gc_thresh3`: the hard limit. When the table is full and no entry can be freed, a new entry cannot be created, the packet that needed it cannot be sent, and the kernel logs `neighbor table overflow!`.

The number logged is a count of messages, not of entries.

For example, with thresholds of `128 / 512 / 1024`, a node with 62 network namespaces can hold only 14 IPv4 neighbor entries in the host namespace but 1,935 in total, with 197 in the largest single namespace. The namespaces with the most entries typically belong to ordinary workloads (gateways, Redis, application services) and CoreDNS, not to Kube-OVN components. Every Pod keeps its own neighbor entries for the gateway and the peers it talks to, so the demand grows with the number of Pods and their peers. A hard limit of `1024` is too small for that, and new neighbor resolution fails as soon as the table is full.

Two observations argue against a Kube-OVN flood as the trigger on such a node: no `cni-server` or other Kube-OVN start or restart is logged before the first overflow message, and the high-count namespaces are spread across workloads. In that case the repeated `cni-server` creation attempts that follow are logged after the overflow began and do not explain its start.

## Resolution

### Cause 1: gc_thresh3 is smaller than the total neighbor entries of all Pod network namespaces on the node

1. Record the current values on the affected node and on the other nodes of similar size:

   ```bash
   sysctl net.ipv4.neigh.default.gc_thresh1 net.ipv4.neigh.default.gc_thresh2 net.ipv4.neigh.default.gc_thresh3
   ```

2. Raise the thresholds, keeping `gc_thresh1 < gc_thresh2 < gc_thresh3`. A starting point for a node of the size described above is:

   ```bash
   sysctl -w net.ipv4.neigh.default.gc_thresh1=2048
   sysctl -w net.ipv4.neigh.default.gc_thresh2=4096
   sysctl -w net.ipv4.neigh.default.gc_thresh3=8192
   ```

   The change applies immediately and does not restart anything. Size the values from the total measured in Diagnostic Step 2, with headroom for the business peak, not from the host table alone. To return to the previous values, run the same commands with the values recorded in step 1.

3. Persist the values with the mechanism that manages node configuration in your environment, so that a reboot or a configuration push does not revert them. Where the node reads `/etc/sysctl.d/`, for example:

   ```bash
   cat <<'EOF' > /etc/sysctl.d/90-neigh-gc-thresh.conf
   net.ipv4.neigh.default.gc_thresh1 = 2048
   net.ipv4.neigh.default.gc_thresh2 = 4096
   net.ipv4.neigh.default.gc_thresh3 = 8192
   EOF
   sysctl --system | grep gc_thresh
   ```

   Check whether another file under `/etc/sysctl.d/` or `/etc/sysctl.conf` sets the same keys to lower values; the file read last wins.

4. Apply the same values to the other nodes of similar scale that still use the low defaults.

5. Watch through at least one business peak: no new `neighbor table overflow` messages, no unexpected `cni-server` restarts, the node stays `Ready`, and business traffic is normal. If the total entry count keeps growing or approaches the new `gc_thresh3` again, find what is creating the entries (Diagnostic Step 3) instead of raising the limits again.

## Diagnostic Steps

1. Confirm the overflow and when it started:

   ```bash
   journalctl -k --since "<start-time>" | grep -c 'neighbor table overflow'
   journalctl -k --since "<start-time>" | grep 'neighbor table overflow' | head -1
   ```

   If the kernel messages go to a syslog file instead, run the same `grep` on `/var/log/messages`.

   Expected for this cause: a large count, and a first message that matches the time the node became abnormal.

2. Count the IPv4 neighbor entries of every network namespace on the node, not only the host's:

   ```bash
   ip -4 neigh show | wc -l
   for pid in $(lsns -t net -n -o PID); do
     printf '%s %s\n' "$(nsenter -t "$pid" -n ip -4 neigh show | wc -l)" "$pid"
   done | sort -rn | head -10
   for pid in $(lsns -t net -n -o PID); do nsenter -t "$pid" -n ip -4 neigh show | wc -l; done | awk '{s+=$1} END {print "total", s}'
   ```

   Expected for this cause: the host count is small, while the total is close to or above `gc_thresh3`. A count taken after recovery is a sample, not the exact value at the time of the fault.

3. Map the namespaces with the most entries to their Pods. For a PID from the list above, read the Pod IP of that namespace and look it up:

   ```bash
   nsenter -t <pid> -n ip -4 -o addr show scope global
   kubectl get pod -A -o wide --field-selector spec.nodeName=<node-name> | grep -w <pod-ip>
   ```

   Expected for this cause: the top namespaces belong to different workloads. If they are concentrated in Kube-OVN components, or one namespace holds most of the entries and keeps growing, investigate that source instead.

4. Compare the overflow timeline with the Kube-OVN CNI:

   ```bash
   kubectl get pod -A -o wide --field-selector spec.nodeName=<node-name> | grep -E 'kube-ovn|ovs'
   journalctl --since "<start-time>" | grep -E 'cni-server|kube-ovn' | head -20
   ```

   Expected for this cause: no Kube-OVN start or restart before the first overflow message. A Kube-OVN component that failed before the overflow started points to a network component fault, which raising the thresholds does not fix.
