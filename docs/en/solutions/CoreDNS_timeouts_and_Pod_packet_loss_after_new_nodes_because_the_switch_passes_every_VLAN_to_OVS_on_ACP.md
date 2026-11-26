---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# CoreDNS timeouts and Pod packet loss after new nodes because the switch passes every VLAN to OVS on ACP

## Issue

After new nodes join a cluster that uses Kube-OVN VLAN networking, clients report Redis connection errors and the platform shows nothing obviously broken:

- In Data Services, a Redis Sentinel instance keeps switching between running and `处理中` (processing), with `no usable sentinel node`. While it shows running, the Sentinel status also says `nodeport <port>,<port> not applied`. All Redis Pods are `Running`, and their logs show frequent master/replica switchovers.
- StatefulSet events of the Sentinel Pods (`rfs-<instance>-0`, `-1`, `-2`): `Unhealthy: Liveness probe failed: dial tcp <pod-ip>:26379: i/o timeout`.
- `redis-operator` restarts often with normal resource usage and logs, for several instances, `create sentinel node failed ... "error": "dial tcp: lookup rfs-<instance>-2.rfs-<instance>-hl.<namespace>: i/o timeout"`, `failed to update sentinel monitor config ... "error": "no usable sentinel node"` and `check connection to redis failed ... dial tcp <ip>:6379: i/o timeout`.
- CoreDNS repeats `[ERROR] plugin/errors: 2 <name>. A: read udp <coredns-pod-ip>:<port>-><upstream-dns>:53: i/o timeout` (also for `AAAA`, `PTR` and `ANY`) and `plugin/kubernetes: Warning: watch ended with error`.

Port `26379` is the Redis Sentinel port. The operator connects to it on the `rfs-` Pods to create Sentinel nodes, update the monitor configuration and check that a Sentinel is available; data traffic uses `6379`.

## Root Cause

### Cause 1: the switch ports of the new nodes pass every VLAN, and OVS on those nodes is overloaded

The switch ports of some newly added nodes pass traffic for every VLAN on the switch, not only the VLAN (or VLANs) the cluster uses. OVS on those nodes has to process all of it: `ovs` CPU on the new nodes is abnormally high, and the datapath flow table on an affected worker holds tens of thousands of flows (`30105` on one node) for VLAN IDs the cluster does not use, all with `actions:drop`.

That load makes Pod traffic and DNS resolution through CoreDNS time out. From a master, ping to a Pod IP on an affected node shows heavy loss (70%) with RTTs of several hundred milliseconds, while ping to the upstream DNS server is clean (0% loss, under a millisecond). The DNS timeouts make the Sentinel groups switch masters again and again and make `redis-operator` fail with `no usable sentinel node`. Redis, the operator and CoreDNS are victims of the data plane, not the cause.

## Resolution

### Cause 1: the switch ports of the new nodes pass every VLAN, and OVS on those nodes is overloaded

Only when the datapath flows on the affected nodes contain many VLAN IDs the cluster does not use and OVS CPU on those nodes is high.

1. List the VLANs the cluster uses, and add the management, storage and any other VLANs each node needs on the host side:

   ```bash
   kubectl get vlan -o custom-columns=NAME:.metadata.name,ID:.spec.id,PROVIDER:.spec.provider
   kubectl get provider-networks
   ```

2. Ask the network team to restrict the allowed VLAN list on the switch ports of the affected nodes to those VLANs.

   > **Warning:** Narrowing the allowed VLAN list drops every VLAN that is not on the list for that node. If the list misses a VLAN the node uses for management, storage or a second Kube-OVN VLAN, the node or its Pods lose that network. Precondition: the complete list of VLANs each node needs, the current switch port configuration saved, and a maintenance window agreed with the network team. Rollback: restore the saved switch port configuration.

3. Check the same signals again on the affected nodes. Clean ping results, no new CoreDNS `i/o timeout` lines, and Sentinel Pods without new liveness failures are the acceptance test:

   ```bash
   ping -c 20 <pod-ip-on-affected-node>
   kubectl -n kube-system logs -l k8s-app=kube-dns --since=10m | grep -c 'i/o timeout'
   kubectl -n <redis-namespace> describe sts rfs-<instance> | grep -A3 Unhealthy
   kubectl -n kube-system exec <ovs-ovn-pod-on-node> -- ovs-appctl dpctl/dump-flows | grep -c vlan
   ```

## Diagnostic Steps

1. Find out whether the problem follows the data plane rather than CoreDNS: compare ping from a master to a Pod IP on a new node with ping to the upstream DNS server.

   ```bash
   kubectl get pod -A -o wide | grep <new-node-name>
   ping -c 20 <pod-ip-on-new-node>
   ping -c 20 <upstream-dns>
   ```

   Loss and hundreds of milliseconds to the Pod, with a clean path to the upstream DNS server, point at the node's OVS data plane.

2. Compare OVS CPU on the new nodes with an older node:

   ```bash
   kubectl -n kube-system get pod -o wide | grep ovs-ovn
   kubectl top pod -n kube-system | grep ovs-ovn
   top -b -n 1 | grep -E 'ovs-vswitchd|ovsdb-server'
   ```

3. Dump the datapath flows on an affected node and count VLAN IDs the cluster does not use. Replace `<cluster-vlan-id>` with the ID from `kubectl get vlan`.

   ```bash
   kubectl -n kube-system exec <ovs-ovn-pod-on-node> -- ovs-appctl dpctl/dump-flows > /tmp/dpctl-flows.txt
   grep -w vlan /tmp/dpctl-flows.txt | grep -vw <cluster-vlan-id> | wc -l
   grep -o 'vid=[0-9]*' /tmp/dpctl-flows.txt | sort | uniq -c | sort -nr | head
   ```

   Tens of thousands of flows for foreign VLAN IDs ending in `actions:drop` is this cause. A healthy node shows only the cluster's VLAN IDs.

4. Confirm that the CoreDNS and Redis symptoms line up with the same window:

   ```bash
   kubectl -n kube-system logs -l k8s-app=kube-dns --tail=100 | grep -E 'i/o timeout|watch ended'
   kubectl get pod -A | grep redis-operator
   kubectl -n <redis-namespace> get pod -o wide | grep -E 'rfr-|rfs-'
   ```

5. Look-alikes:

   - CoreDNS `i/o timeout` to the upstream while the Pod network is clean: see [CoreDNS upstream timeouts, high DNS latency and names that resolve only in some places on ACP](CoreDNS_upstream_timeouts_high_DNS_latency_and_names_that_resolve_only_in_some_places_on_ACP.md).
   - Service names fail only from a new node and a CoreDNS restart fixes it: see [Intermittent DNS failures in Pods from a new node, NIC flapping, the KubeDNS alert or CoreDNS upstream timeouts on ACP](Intermittent_DNS_failures_in_Pods_from_a_new_node_NIC_flapping_the_KubeDNS_alert_or_CoreDNS_upstream_timeouts_on_ACP.md).
   - Sentinel Pods fail after a NetworkPolicy change: see [Application breaks after a NetworkPolicy change: Ingress, Pod-to-Pod ping, Redis Sentinel or Harbor on ACP](Application_breaks_after_a_NetworkPolicy_change_Ingress_Pod-to-Pod_ping_Redis_Sentinel_or_Harbor_on_ACP.md).
