---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.0"
  - "4.2"
  - "4.2.5"
  - "4.3"
---

# Kube-OVN overlay bandwidth, ovs-ovn CPU, inner Pod addresses on security devices and genev_sys_6081 alerts on ACP

Related articles: [Cross-node Pod throughput far below node bandwidth because TX offload is off on Kube-OVN genev_sys_6081 on ACP](Cross_node_Pod_throughput_far_below_node_bandwidth_because_TX_offload_is_off_on_Kube-OVN_genev_sys_6081_on_ACP.md), [Kube-OVN Pod egress times out: ECMP gateway without SNAT, distributed gateway conntrack, or a host mangle rule on ACP](Kube-OVN_Pod_egress_times_out_ECMP_gateway_without_SNAT_distributed_gateway_conntrack_or_a_host_mangle_rule_on_ACP.md).

## Issue

The Kube-OVN overlay works, but one of these is reported:

- Application timeouts on a cluster that mixes underlay and overlay line up with `ovs-vsctl` timeouts in the `kube-ovn-cni` log and with `ovs-ovn` using a full CPU core.
- Host-to-host `iperf3` reaches about `9 Gb/s` while cross-node Pod-to-Pod `iperf3` reaches about `2 Gb/s`.
- An aggregation switch or an intrusion-detection appliance reports overlay Pod addresses, and the security team suspects that Pod traffic leaves the node unencapsulated.
- A monitoring agent alerts because the error rate of `genev_sys_6081` is above its threshold.

## Root Cause

### Cause 1: ovs-ovn near 100% CPU with more than 20000 datapath flows

OVS on the node cannot keep up. The datapath flow count was above `20000`, driven by a large number of connections to one application port, and `ovs-ovn` hit its CPU limit, so `ovs-vsctl` calls from the CNI timed out and application traffic stalled. Raising the CPU limit of `ovs-ovn` to `4` stopped the recurrence. This is a capacity problem, not a blackhole route.

There is no tested table of `ovs-ovn` CPU per flow count; its CPU use also depends on single-core speed, traffic volume, connection churn, upcalls and misses, and overlay versus underlay. Typical clusters run datapath flows in the thousands, so more than `20000` is abnormal and its source should be found: abnormal connection patterns, frequent flow updates, or stale `Mac_Binding` entries.

### Cause 2: cross-node Pod bandwidth is reduced by Geneve encapsulation and OVS

About `9 Gb/s` between hosts and about `2 Gb/s` between Pods on different nodes matches the cost of Geneve encapsulation plus OVS processing on such a platform. There is no extra policer to remove, and further sysctl tuning does not close a gap of this size. Underlay subnets avoid the encapsulation overhead. Before accepting the gap, check that TX offload on `genev_sys_6081` is not left off by a defect; that is a separate, fixable cause described in the throughput article in the Related articles.

### Cause 3: a security device that parses Geneve shows inner Pod addresses

Captures on `genev_sys_6081` and on the physical NIC show that only Geneve-encapsulated frames leave the node. The device parses the Geneve header and prints the inner addresses. This is not an unencapsulated leak and not a missing `natOutgoing`.

### Cause 4: genev_sys_6081 error-rate alert on an idle tunnel interface

On a node that uses only underlay subnets plus the join subnet, the Geneve interface exists (`ovs-vsctl show` lists a normal `br-int` with a Geneve port) but carries no traffic, and its counters do not climb. An error-rate rule that divides by near-zero traffic fires anyway. Checksum offload can be `on` on that interface without being the driver of the alert.

### Cause 5: a virtual-machine network interface cannot offload Geneve encapsulation

A likely cause of Pod cross-node throughput being well below host-to-host throughput is a virtio interface without Geneve offload. Cross-node overlay traffic then uses software Geneve encapsulation and decapsulation, producing high CPU soft-interrupt activity concentrated on the CPUs bound to the few virtio RX queues. This is an infrastructure bottleneck, not a Kube-OVN bandwidth setting; confirm the cause and available optimization options with the IaaS or virtualization-network vendor. For example, a host-to-host result near `4 Gb/s` and a cross-node Pod result near `1.4 Gb/s` can illustrate this gap.

## Resolution

### Cause 1: ovs-ovn near 100% CPU with more than 20000 datapath flows

1. Confirm the container name, the current resources and the flow count:

   ```bash
   kubectl -n kube-system get ds ovs-ovn -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{" "}{.resources}{"\n"}{end}'
   kubectl -n kube-system top pod -l app=ovs
   kubectl -n kube-system exec <ovs-ovn-pod> -- ovs-dpctl show | grep -E 'lookups|flows'
   ```

2. Raise the CPU limit of the OVS container to `4`. The container is named `openvswitch` in the platform DaemonSet; use the name printed above.

   > **Warning:** Changing the DaemonSet rolls `ovs-ovn` on every node, which restarts OVS and briefly interrupts Pod forwarding node by node. Use a maintenance window. Save the previous values and set them back to roll back. More CPU does not reduce the flow count; it only lets OVS keep up.

   ```bash
   kubectl -n kube-system get ds ovs-ovn -o yaml > /root/ovs-ovn.before.yaml
   kubectl -n kube-system set resources ds/ovs-ovn -c=openvswitch --limits=cpu=4
   ```

3. While CPU is raised, find where the flows come from:

   ```bash
   kubectl ko sbctl --columns=logical_port,ip,mac list mac_binding | grep -c logical_port
   conntrack -S | head
   ss -tan | awk '{print $4}' | sort | uniq -c | sort -rn | head
   ```

### Cause 2: cross-node Pod bandwidth is reduced by Geneve encapsulation and OVS

1. Check the offload state of the tunnel interface on both nodes; `tx-checksumming: off` with TSO `off [requested on]` is the defect in the throughput article, not this cause:

   ```bash
   ethtool -k genev_sys_6081 | grep -E '^tx-checksumming|^tcp-segmentation-offload'
   ```

2. Otherwise no data-plane change applies. If the application needs host-level bandwidth across nodes, plan an underlay subnet for it. Keep the test method fixed (`iperf3 -s` on one side, `iperf3 -c <ip> -t 30` on the other) so later numbers compare.

### Cause 3: a security device that parses Geneve shows inner Pod addresses

No node change. Give the device owner a capture that shows only encapsulated traffic on the physical NIC, and ask them to confirm Geneve parsing:

```bash
tcpdump -ni genev_sys_6081 -c 20
tcpdump -ni <physical-nic> -c 20 'udp and port 6081'
tcpdump -ni <physical-nic> -c 20 net <pod-cidr>
```

The last capture should show nothing: Pod addresses appear only inside Geneve.

### Cause 4: genev_sys_6081 error-rate alert on an idle tunnel interface

Leave the interface in place; a node with only underlay subnets still owns the join network that created it. Exclude `genev_sys_6081` from that custom alert, or require the error counter to increase before the rule fires. Do not delete the OVS Geneve port.

```bash
kubectl -n kube-system exec <ovs-ovn-pod> -- ovs-vsctl show | grep -A3 genev
cat /proc/net/dev | grep genev_sys_6081
```

## Diagnostic Steps

1. For timeouts with high OVS CPU, correlate the CNI log with `ovs-ovn` usage on the same node:

   ```bash
   kubectl -n kube-system logs <kube-ovn-cni-pod> --since=1h | grep -c 'took too long'
   kubectl -n kube-system top pod -l app=ovs | sort -k2 -rn | head
   kubectl -n kube-system exec <ovs-ovn-pod> -- ovs-dpctl show | grep flows
   ```

   `ovs-vsctl` timeouts, `ovs-ovn` at its CPU limit and more than `20000` flows: Cause 1.

2. For bandwidth, measure host and Pod paths with the same tool between the same two nodes. Small packets passing and Pod bandwidth around a quarter of the host's, with offload on: Cause 2.

3. For a security report, captures on the physical NIC that contain only UDP `6081`: Cause 3.

4. For the alert, read the counters twice a few minutes apart:

   ```bash
   ip -s link show genev_sys_6081
   ```

   Counters that do not move on a node without overlay workloads: Cause 4.

5. For a virtual-machine overlay performance gap, compare the host and Pod tests and inspect soft interrupts and tunnel offload:

   ```bash
   ethtool -k genev_sys_6081 | grep -E 'tx-checksumming|tcp-segmentation-offload|generic-segmentation-offload'
   ethtool -k <physical-nic> | grep -i geneve
   mpstat -P ALL 1 5
   ```

   Host throughput near the IaaS limit, much lower cross-node Pod throughput, high soft-interrupt activity during the Pod test, and no Geneve offload support identify Cause 5. If the tunnel offload state is disabled or reports `requested on`, use the separate TX-offload article instead.

### Cause 5: a virtual-machine network interface cannot offload Geneve encapsulation

1. Confirm the signature without changing the network: run the same `iperf` or `iperf3` test between the two hosts and between Pods on those hosts, and collect the tunnel and physical-interface offload state.

2. Ask the IaaS or virtualization-network vendor to confirm whether Geneve offload or another virtualization-network optimization is available. There is no Kube-OVN parameter that removes this virtio software-processing bottleneck.
