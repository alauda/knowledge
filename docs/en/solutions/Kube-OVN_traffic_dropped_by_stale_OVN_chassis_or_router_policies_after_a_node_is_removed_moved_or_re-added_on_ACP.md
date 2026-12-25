---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.0"
  - "4.2"
  - "4.3"
---

# Kube-OVN traffic dropped by stale OVN chassis or router policies after a node is removed, moved or re-added on ACP

Related articles: [Kube-OVN Pod egress times out: ECMP gateway without SNAT, distributed gateway conntrack, or a host mangle rule on ACP](Kube-OVN_Pod_egress_times_out_ECMP_gateway_without_SNAT_distributed_gateway_conntrack_or_a_host_mangle_rule_on_ACP.md), [kube-ovn-cni fails on one node after a NIC rename, clock skew or hostname change on ACP](kube-ovn-cni_fails_on_one_node_after_a_NIC_rename_clock_skew_or_hostname_change_on_ACP.md).

## Issue

Traffic is dropped inside OVN after a node left a cluster, moved to another cluster or came back with a different address. The node is `Ready` and the CNI Pods look healthy. Typical reports:

- A node was removed from cluster A and added to cluster B, and traffic in A to or from that node's old address is dropped.
- A worker was removed and added again with a management IP in a different subnet. Its Pods and `ovn0` cannot reach other nodes, and `kubectl ko sbctl show` still lists the old IP.
- An nginx Pod cannot reach its backend, and the address in the failing request is the IP of a node that the cluster no longer has.
- One external address is reachable from the node but not from a container, after a node was deleted.
- A node is added to the global cluster with the same IP as a node removed earlier, and during the join a platform component on the container network cannot reach port `22` on the new node.
- A node removed from a cluster can no longer connect normally.

## Root Cause

### Cause 1: chassis and logical router policies of a node that moved or changed address remain in OVN

OVN keeps a chassis record for every node in the southbound database, and Kube-OVN keeps logical router policies for each node address on the `ovn-cluster` router in the northbound database. When a node is removed from one cluster and added to another, or removed and re-added with a management IP in a different subnet, the old rows can stay behind. `kubectl ko sbctl list chassis` and `kubectl ko nbctl lr-policy-list ovn-cluster` still show the old node address, and OVN keeps steering or dropping packets according to them. This is leftover control-plane state, not a firewall. For a node re-added with a new IP, deleting the stale `chassis` row and its `chassis_private` row restores traffic.

### Cause 2: a node was deleted while the operator clock was skewed, and its OVN rows were not cleaned up

When a node is deleted from a terminal whose clock differs from the hosts, the OVN cleanup for the node's IP does not finish. The leftover chassis or router policy rows keep steering traffic for the deleted node's address: requests to that address go nowhere, or one external destination is reachable from the node but not from containers.

The same leftover state shows up in two more forms:

- A new node joins with the same IP as a removed node. Router policies of the old node at priority `30000` (`ip4.dst == <node-ip>`) and `29000` (`ip4.src == $ovn.default.<old-node>_ip4`) conflict with the new node, and the join fails while a component on the container network cannot reach the new node.
- A route related to OVN that was left on the network side keeps intercepting a removed node's traffic. Deleting that route on the network side fixes it. OVN itself creates no significant iptables rules for node IPs, so if a removed node still loses traffic locally, an iptables trace shows which rule drops it.

## Resolution

### Cause 1: chassis and logical router policies of a node that moved or changed address remain in OVN

1. Save the chassis list and the router policies, and find the rows that name the address of the node that left (or the node's old address):

   ```bash
   kubectl ko sbctl list chassis | tee /root/chassis.before
   kubectl ko nbctl lr-policy-list ovn-cluster | tee /root/lr-policy.before
   kubectl ko sbctl show | grep -B2 -A6 <old-node-ip>
   kubectl get nodes -o wide
   ```

   On some nodes the plugin binary is `kubectl-ko` instead of `kubectl ko`; use whichever answers `--help`.

2. Delete only the stale rows.

   > **Warning:** `chassis-del`, `destroy chassis_private` and `lr-policy-del` take effect immediately and are not undone by a Pod restart. Deleting the chassis of a live node cuts that node's Pod traffic until its `ovn-controller` registers again. Match the retired address exactly against `kubectl get nodes -o wide`, and keep the saved files. Rebuilding a wrongly deleted row needs a node reboot or re-adding the node.

   ```bash
   kubectl ko sbctl chassis-del <stale-chassis>
   kubectl ko sbctl destroy chassis_private <stale-chassis>   # for a node re-added with a new IP
   kubectl ko nbctl lr-policy-del ovn-cluster <priority> '<match>'
   ```

   Copy `<priority>` and `<match>` from the `lr-policy-list` output.

3. Retest from a Pod on the affected node, and from `ovn0` on that node.

### Cause 2: a node was deleted while the operator clock was skewed, and its OVN rows were not cleaned up

1. Confirm that the address is no longer a node, and that OVN still knows it. Compare the clock of the workstation used for node deletion with a healthy node:

   ```bash
   date
   kubectl get nodes -o wide
   kubectl ko sbctl list chassis | tee /root/chassis.before
   kubectl ko nbctl lr-policy-list ovn-cluster | tee /root/lr-policy.before
   ```

2. Delete only the rows that still name the deleted node, with the commands of Cause 1 step 2 and the same Warning. For a node that joins with the IP of a removed node, delete the two policies of the old node, copying the match text from the list:

   ```bash
   kubectl ko nbctl lr-policy-list ovn-cluster | grep -E '<node-ip>|<old-node>_ip4'
   kubectl ko nbctl lr-policy-del ovn-cluster 30000 'ip4.dst == <node-ip>'
   kubectl ko nbctl lr-policy-del ovn-cluster 29000 'ip4.src == $ovn.default.<old-node>_ip4'
   ```

3. Fix the clock of the workstation before the next node deletion, so that the OVN cleanup runs against the host time.

4. For a removed node that still loses traffic, check its routes and trace the drop before touching OVN. Remove the trace rule afterwards.

   ```bash
   ip route | grep -E 'ovn0|100\.64\.' || true
   iptables -t raw -I PREROUTING -s <peer-ip> -j TRACE
   xtables-monitor --trace 2>/dev/null | head -50 || dmesg | grep TRACE | tail
   iptables -t raw -D PREROUTING -s <peer-ip> -j TRACE
   ```

   A leftover route to the old cluster's networks has to be removed where it was configured (on the node or on the network device).

## Diagnostic Steps

1. Compare the nodes the cluster has with the addresses OVN still uses:

   ```bash
   kubectl get nodes -o wide
   kubectl ko sbctl --columns=name,hostname list chassis
   kubectl ko sbctl show | grep -E 'Chassis|ip:'
   kubectl ko nbctl lr-policy-list ovn-cluster | grep -E '29000|30000'
   ```

2. Trace the failing flow; a drop that follows a policy or a `nexthop` pointing at an address that is not a current node confirms stale state:

   ```bash
   kubectl ko trace <namespace>/<pod> <destination> tcp <port>
   ```

- An address in the chassis or policy list that belongs to a node now in another cluster, or the old IP of a re-added node: Cause 1.
- An address in those lists that no current node has, after a node deletion from a terminal with a wrong clock, or a new node that reuses a removed node's IP: Cause 2.
- A chassis that still carries the old hostname of a renamed node is Cause 4 of the NIC rename article in the Related articles.
