---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.12.x
  - 3.18.x
  - 4.0.x
  - 4.2.x
  - 4.3.x
---

# kube-ovn-cni fails on one node after a NIC rename, clock skew or hostname change on ACP

Related articles: [Pods fail on one Kube-OVN node after Docker or a second runtime is installed or old cluster state remains on ACP](Pods_fail_on_one_Kube-OVN_node_after_Docker_or_a_second_runtime_is_installed_or_old_cluster_state_remains_on_ACP.md).

## Issue

`kube-ovn-cni` keeps restarting on one node or a group of nodes, or Pods there cannot be created, and the network plugin itself is not what broke. Typical reports:

- After a master VM was migrated, `kube-ovn-cni` on it does not start. It is in `BackOff`, and the `cni-server` log ends with `"failed to parse config" err="network interface <old-nic> not exist"`.
- After an IaaS upgrade renamed the NICs of every worker (IPs unchanged), many Pods are `Unknown`, `kube-ovn-cni` logs `iface <old-nic> has no valid IP address`, and restarting `ovs-ovn` does not help.
- Adding a node fails with `Check network interface`, or a node whose NIC was renamed never brings OVN up.
- A node that was powered off came back with a wrong clock, and `kube-ovn-cni` and `ovs-ovn` there cannot create Pods.
- A node (for example a GPU node) was removed from the cluster, its hostname was changed, and after it rejoined, the component Pods on it are abnormal.
- A newly added node stays abnormal because its OVN components do not run: `kube-ovn-cni` fails its probes with `dial tcp <node-ip>:10665: connect: connection refused`, and its log ends at `finish adding chassis annotation`.
- In a newly created cluster, the network plugin never becomes ready on some of the nodes, those nodes cannot ping the gateway of the join subnet, and their `ovn-controller` log repeats `tcp:<ip>:6642: connection attempt timed out` for every control-plane node, although `ping` from the node to the control-plane nodes works.
- On a node that has been in the cluster for a long time, `kube-ovn-cni` is in `CrashLoopBackOff`, its probes on port `10665` fail with `connection refused`, the `cni-server` container is restarted with `Back-off restarting failed container cni-server`, and its previous log ends at `finish adding chassis annotation` followed by `wait ovn0 gw ready`. Workloads on the node fail.

Causes 1 to 5 are host properties: interface names, clock, identity in the OVN database, or the network path to the OVN databases. Cause 6 has none identified.

## Root Cause

### Cause 1: Check network interface, the configured interface name is not on the node

The cluster was created with one interface name, but some machines use another name, so those nodes never finish joining. Separately, renaming a NIC on a node that is already in the cluster leaves OVN unable to start, because restarting `ovs-ovn` does not re-read host NIC configuration. At cluster creation the platform can take a different interface name per node. For a node already in the cluster, check Cause 2 first; re-adding the node after the name is corrected is the fallback.

### Cause 2: failed to parse config or failed to initialize config for the old NIC after a VM migration or IaaS upgrade

`kube-ovn-cni` reads the tunnel interface of a node from the Node annotation `ovn.kubernetes.io/tunnel_interface`. The per-node annotation overrides the DaemonSet `--iface` argument. When the NIC is renamed on the host side (VM migration, IaaS upgrade) and the annotation still holds the old name, `kube-ovn-cni` cannot build its configuration and `cni-server` keeps restarting.

After a VM migration (Kube-OVN `v1.9.25`), the events show `NodeNotReady`, `SandboxChanged`, `Error: services have not yet been read at least once, cannot construct envvars`, repeated restarts of the `cni-server` container and `Back-off restarting failed container`. The `cni-server` log reads:

```text
Find node tunnel interface name: <old-nic>
network interface <old-nic> not exist
failed to find iface <old-nic>, network interface <old-nic> not exist
"failed to parse config" err="network interface <old-nic> not exist"
```

After an IaaS upgrade that renamed the NICs but kept the IPs (Kube-OVN `v1.15.17`), the old name may still exist without the node IP:

```text
iface <old-nic> has no valid IP address
"failed to initialize config" err="iface <old-nic> has no valid IP address"
```

Restarting `ovs-ovn` does not help in either case. Setting the annotation to the current interface name does.

### Cause 3: the node clock is far from the cluster after a power cycle

After a node is shut down and powered on again, its clock can be far from the rest of the cluster. `kube-ovn-cni` and `ovs-ovn` on that node then cannot create Pods, a large set of Pods stays abnormal, and new Pods cannot be created there. A clock hours ahead of the API server also makes the API server reject that node's clients. The platform requires node clocks to stay within 10 seconds of each other.

### Cause 4: the node rejoined with a new hostname and OVN still holds its old chassis

When a node is removed, renamed and joined again (seen on ACP 3.12), the OVN southbound database still holds a chassis record for the old hostname. The component Pods on the node are abnormal until that stale chassis is destroyed. A node that moves between clusters or gets a new management IP can leave the same stale row.

### Cause 5: a newly added node cannot reach the OVN databases on TCP 6641 and 6642

The OVN northbound and southbound databases (`ovsdb-server` in the `ovn-central` Pods on the control-plane nodes) listen on TCP `6641` and `6642`. `ovn-controller` in the `ovs-ovn` Pod of every node connects to the southbound database, and the ACP communication matrix lists `6641` to `6644` as ports that must be reachable between the cluster nodes. When a firewall between a new node and the `ovn-central` nodes drops this traffic, the OVN components on the new node cannot run, so `kube-ovn-cni` never becomes ready and the node stays abnormal (seen on ACP 3.12, Kube-OVN `v1.9.25`).

The `kube-ovn-cni` log looks healthy up to its last line: it connects to the API server and ends at `finish adding chassis annotation`, without an error that names the databases. The kubelet probes on port `10665` fail with `connection refused`. From the new node, a TCP test to `6641` and `6642` on the `ovn-central` nodes times out, while the same test from a working node connects.

The same block affects the nodes of a newly created cluster: only the nodes whose path to the `ovn-central` nodes drops TCP `6642` fail to get the network plugin ready, and they cannot ping the join subnet gateway. The `ovn-controller` log on such a node names the failure directly: `tcp:<ovn-central-node-ip>:6642: connection attempt timed out`, then `waiting 2 seconds before reconnect`, `waiting 4 seconds before reconnect`, and finally `continuing to reconnect in the background but suppressing further logging`. ICMP is not filtered by the same rule, so a successful `ping` to the control-plane nodes does not show that `6642` is open; only a TCP test does.

### Cause 6: kube-ovn-cni on an existing node stops at wait ovn0 gw ready

The `wait ovn0 gw ready` line means `kube-ovn-cni` is waiting for the node's `ovn0` interface to reach its gateway in the join subnet, and its probe port does not answer meanwhile. On a node that has been in the cluster for a long time (Kube-OVN `v1.11.12`, `ovs-ovn` up for about two years), `cni-server` restarts in a loop with its log ending at `wait ovn0 gw ready` while `ovs-ovn` stays `Running`. No underlying cause was identified. Flushing the OpenFlow flows of the integration bridge `br-int` inside the `ovs-ovn` Pod of that node and then restarting the OVN Pods restored the node network.

## Resolution

### Cause 1: Check network interface, the configured interface name is not on the node

- For a cluster that has not finished creating, recreate it and set each node's interface to the name shown by `ip -br link` on that machine. Do not keep a single global name that only some nodes have.
- For a node already in the cluster whose interface was renamed, try Cause 2 first. If the `kube-ovn-cni` log shows no Cause 2 signature, or the annotation did not recover the node, remove the node, fix the host interface name (or the per-node interface setting) so it matches what Kube-OVN was given, and add the node again through the platform node workflow.

  > **Warning:** `kubectl drain` evicts workloads and `kubectl delete node` removes the node from scheduling. Pods with local storage stay stranded. Add the node back before leaving the maintenance window. Precondition: no Cause 2 signature, or the Cause 2 annotation did not recover the node. With a Cause 2 signature, do not drain or delete the node; annotate it instead.

  ```bash
  kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data
  kubectl delete node <node-name>
  ```

### Cause 2: failed to parse config or failed to initialize config for the old NIC after a VM migration or IaaS upgrade

1. Confirm the signature, and compare the annotation with the interfaces the node really has. `ip link` prints a VLAN interface as `<name>@<parent>` (for example `bond0.1341@bond0`); compare the part before `@` with the annotation.

   ```bash
   kubectl -n kube-system logs <kube-ovn-cni-pod-on-this-node> -c cni-server --tail=100 | grep -E 'tunnel interface|not exist|no valid IP|failed to (parse|initialize) config'
   kubectl get node <node-name> -o jsonpath='{.metadata.annotations.ovn\.kubernetes\.io/tunnel_interface}{"\n"}'
   kubectl -n kube-system get ds kube-ovn-cni -o yaml | grep -- '--iface'
   ip -br addr
   ip route show default
   kubectl get node <node-name> -o yaml > /root/node-<node-name>.before.yaml
   ```

2. Set the annotation to the NIC that now holds the node IP.

   > **Warning:** The annotation decides which NIC Kube-OVN uses for the tunnel on this node; a wrong name leaves the node without a working tunnel. Only when the log names the old NIC (`not exist` or `has no valid IP address`), `ip -br addr` shows the node IP on another NIC, and the NIC changed on the host side. To roll back, restore the annotation from the saved node YAML.

   ```bash
   kubectl annotate node <node-name> --overwrite ovn.kubernetes.io/tunnel_interface=<new-nic>
   kubectl -n kube-system get pod -o wide | grep -E 'kube-ovn-cni|ovs-ovn' | grep <node-name>
   ```

   After a VM migration, `kube-ovn-cni` starts after the annotation update; no Pod deletion, drain or node re-add is needed. Annotate every renamed node.

3. If `kube-ovn-cni` stays in back-off (as after the IaaS upgrade), restart it on that node.

   > **Warning:** Deleting the `kube-ovn-cni` Pod stops sandbox creation on that node until the new Pod is Ready. Only after the annotation names the NIC that holds the node IP. The DaemonSet recreates the Pod; there is nothing to roll back.

   ```bash
   kubectl -n kube-system delete pod -l app=kube-ovn-cni --field-selector spec.nodeName=<node-name>
   ```

### Cause 3: the node clock is far from the cluster after a power cycle

1. Compare the clock with a healthy node, and set it from the same time source the healthy nodes use:

   ```bash
   timedatectl
   chronyc tracking || true
   ```

2. Delete the `kube-ovn-cni` and `ovs-ovn` Pods on that node so the DaemonSets recreate them.

   > **Warning:** Deleting `ovs-ovn` drops forwarding on that node until the new Pod is Ready. Confirm the clock is correct first. Stepping the clock by hours can expire TLS sessions on the node; that is part of the repair, and local clients reconnect. There is no rollback of a deleted Pod; the DaemonSet creates another.

   ```bash
   kubectl -n kube-system delete pod <kube-ovn-cni-pod-on-this-node> <ovs-ovn-pod-on-this-node>
   ```

3. If a TopoLVM volume-prepare Pod in `nativestor-system` is still not `Completed` after the network Pods are Ready, delete that prepare Pod too; it is recreated and reaches `Completed`. Skip this when that namespace has no stuck prepare Pod.

   > **Warning:** Deleting the TopoLVM prepare Pod retries volume-group setup and can disrupt a volume that was mid-prepare.

   ```bash
   kubectl -n nativestor-system delete pod <topolvm-prepare-vg-pod>
   ```

### Cause 4: the node rejoined with a new hostname and OVN still holds its old chassis

Find the chassis whose hostname is the node's old name, destroy only that row, and restart the OVN Pods on the node.

> **Warning:** Destroying a chassis takes effect immediately. Destroying the chassis of a live node cuts that node's Pod traffic until its `ovn-controller` registers again. Match the old hostname exactly and save the list first. There is no undo other than the node registering again.

```bash
kubectl ko sbctl --columns=_uuid,name,hostname list chassis | tee /root/chassis.before
kubectl ko sbctl destroy chassis <uuid-of-chassis-with-old-hostname>
kubectl -n kube-system delete pod <ovs-ovn-pod-on-this-node> <kube-ovn-cni-pod-on-this-node>
kubectl ko sbctl --columns=name,hostname list chassis | grep -A1 <new-hostname>
```

### Cause 5: a newly added node cannot reach the OVN databases on TCP 6641 and 6642

1. Find the nodes that run `ovn-central`, and test both ports from the new node and, for comparison, from a working node:

   ```bash
   kubectl -n kube-system get pod -o wide | grep ovn-central
   # on the new node, for each ovn-central node IP
   nc -v -z -w 2 <ovn-central-node-ip> 6641
   nc -v -z -w 2 <ovn-central-node-ip> 6642
   ```

   `Ncat: TIMEOUT.` from the new node and `Ncat: Connected to <ip>:6641.` from a working node confirm this cause.

   Where `nc` is not installed, `curl -v telnet://<ovn-central-node-ip>:6642` gives the same answer: it hangs at `Trying <ovn-central-node-ip>:6642...` when the port is blocked, and prints `Connected to` when it is open. On the node, the `ovn-controller` log shows the same failure:

   ```bash
   grep -h '6642' /var/log/ovn/ovn-controller.log | tail -20
   ```

   Expected for this cause: `tcp:<ovn-central-node-ip>:6642: connection attempt timed out`.

2. Open TCP `6641` and `6642` from the new node to the `ovn-central` nodes on every firewall in the path: the network firewall between the subnets and, if one is active, the host firewall on both sides. Allow the other ports of the communication matrix for the new node at the same time, for example Geneve UDP `6081` and the kubelet and CNI ports; a blocked `6081` gives the symptoms in [Cross-node Pod traffic fails on the Kube-OVN Geneve overlay because of UDP 6081, TX offload or MTU on ACP](Cross_node_Pod_traffic_fails_on_the_Kube-OVN_Geneve_overlay_because_of_UDP_6081_TX_offload_or_MTU_on_ACP.md).

3. Run the `nc` tests again until both ports connect, then watch the OVN Pods on the node:

   ```bash
   kubectl -n kube-system get pod -o wide | grep -E 'kube-ovn-cni|ovs-ovn' | grep <node-name>
   ```

   Once the ports are reachable, the components on the node come up and the node recovers. If `kube-ovn-cni` stays in back-off after both ports connect, restart it on that node.

   > **Warning:** Deleting the `kube-ovn-cni` Pod stops sandbox creation on that node until the new Pod is Ready. Only after `nc` to `6641` and `6642` connects from this node. The DaemonSet recreates the Pod; there is nothing to roll back.

   ```bash
   kubectl -n kube-system delete pod -l app=kube-ovn-cni --field-selector spec.nodeName=<node-name>
   ```

### Cause 6: kube-ovn-cni on an existing node stops at wait ovn0 gw ready

1. Confirm the signature and rule out Causes 2 to 5 first: the node was not renamed, re-added or moved, its clock matches the other nodes, and TCP `6641` and `6642` to the `ovn-central` nodes connect (Cause 5, step 1). If `journalctl -k` shows `neighbor table overflow`, see [Node NotReady with neighbor table overflow](Node_NotReady_with_neighbor_table_overflow_because_gc_thresh_is_too_low_for_the_Pods_on_a_Kube-OVN_node_on_ACP.md) instead.

   ```bash
   kubectl -n kube-system get pod -o wide | grep -E 'kube-ovn-cni|ovs-ovn' | grep <node-name>
   kubectl -n kube-system describe pod <kube-ovn-cni-pod-on-this-node> | tail -20
   kubectl -n kube-system logs <kube-ovn-cni-pod-on-this-node> -c cni-server --previous --tail=50
   ```

   Expected for this cause: probe failures on `10665` with `connection refused`, and a previous log whose last lines are `finish adding chassis annotation` and `wait ovn0 gw ready`.

2. Save the current flows of `br-int` on that node, then flush them.

   > **Warning:** Flushing `br-int` removes every OpenFlow flow of the node's integration bridge, so all Pod traffic on that node stops until the flows are programmed again by the OVN Pods restarted in step 3. Precondition: only on the node with the Cause 6 signature, Causes 2 to 5 ruled out, in a window where its workloads may briefly lose network. Rollback: restart the `ovs-ovn` and `kube-ovn-cni` Pods of that node (step 3) so the flows are programmed again; the dump is for analysis only.

   ```bash
   kubectl -n kube-system exec <ovs-ovn-pod-on-this-node> -- ovs-ofctl dump-flows br-int > /root/br-int-flows-<node-name>.before.txt
   kubectl -n kube-system exec <ovs-ovn-pod-on-this-node> -- ovs-ofctl del-flows br-int
   ```

3. Restart the OVN Pods on that node.

   > **Warning:** Deleting `ovs-ovn` and `kube-ovn-cni` drops forwarding and stops sandbox creation on that node until the new Pods are Ready. Precondition: step 2 is done on this node only. The DaemonSets recreate the Pods; there is nothing to roll back.

   ```bash
   kubectl -n kube-system delete pod <ovs-ovn-pod-on-this-node> <kube-ovn-cni-pod-on-this-node>
   kubectl -n kube-system get pod -o wide | grep -E 'kube-ovn-cni|ovs-ovn' | grep <node-name>
   ```

   Both Pods become Ready and Pods on the node regain their network. For a MySQL PXC instance that still reports `FULL_PXC_CLUSTER_CRASH`, see [MySQL PXC instance stays down with FULL_PXC_CLUSTER_CRASH after a node network failure on ACP](MySQL_PXC_instance_stays_down_with_FULL_PXC_CLUSTER_CRASH_after_a_node_network_failure_on_ACP.md).

## Diagnostic Steps

Look at the host before touching Kube-OVN objects:

```bash
kubectl get nodes -o wide
kubectl -n kube-system get pod -o wide | grep -E 'kube-ovn-cni|ovs-ovn|kube-ovn-pinger' | grep <node-name>
kubectl -n kube-system describe pod <kube-ovn-cni-pod-on-this-node> | tail -20
kubectl -n kube-system logs <kube-ovn-cni-pod-on-this-node> -c cni-server --tail=100
ip -br link
timedatectl
kubectl ko sbctl --columns=name,hostname list chassis
```

- A node-add check that names an interface the machine does not have is Cause 1.
- `network interface <old-nic> not exist` (`failed to parse config`) or `iface <old-nic> has no valid IP address` (`failed to initialize config`) after a VM migration or IaaS upgrade is Cause 2.
- A clock that differs from healthy nodes by more than a few seconds (often hours) after power-on is Cause 3.
- A rejoined node whose old hostname is still listed in the chassis table is Cause 4.
- A newly added node whose `kube-ovn-cni` log ends at `finish adding chassis annotation` and whose TCP tests to `6641` and `6642` on the `ovn-central` nodes time out is Cause 5. Do not restart `ovs-ovn` or clear OVS data for this signature before the ports are tested.
- A node of a new cluster that cannot ping the join subnet gateway, whose `ovn-controller` log shows `tcp:<ip>:6642: connection attempt timed out`, and that can ping the control-plane nodes is also Cause 5; test TCP `6642`, not ICMP.
- A node that has been in the cluster for a long time, with no NIC, clock or hostname change, whose `kube-ovn-cni` previous log ends at `wait ovn0 gw ready`, and whose TCP tests to `6641` and `6642` connect, is Cause 6.
- If Pods fail on the node with `no packets received from gateway` after Docker or another runtime was installed, or the node used to belong to another cluster, see the related article.
