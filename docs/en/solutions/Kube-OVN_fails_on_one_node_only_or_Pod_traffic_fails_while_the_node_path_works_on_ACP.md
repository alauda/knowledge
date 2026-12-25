---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.18"
  - "4.0"
  - "4.2"
  - "4.3"
---

# Kube-OVN fails on one node only, or Pod traffic fails while the node path works, on ACP

Related articles: [kube-ovn-cni unready: ports 10665 or 6642 blocked, firewall file renamed, neighbor overflow or bad OVS database on ACP](kube-ovn-cni_unready_ports_10665_or_6642_blocked_firewall_file_renamed_neighbor_overflow_or_bad_OVS_database_on_ACP.md), [kube-ovn-cni fails on one node after a NIC rename, clock skew or hostname change on ACP](kube-ovn-cni_fails_on_one_node_after_a_NIC_rename_clock_skew_or_hostname_change_on_ACP.md), [Pods fail on one Kube-OVN node after Docker or a second runtime is installed or old cluster state remains on ACP](Pods_fail_on_one_Kube-OVN_node_after_Docker_or_a_second_runtime_is_installed_or_old_cluster_state_remains_on_ACP.md).

## Issue

On a Kube-OVN cluster, one node (or a few) misbehaves while the others are healthy. The OVN Pods on that node often still show `1/1 Running`. Typical signatures:

- New Pods on the node stay in `ContainerCreating` or `Init:0/1` with:

  ```text
  Failed to create pod sandbox: ... plugin type="kube-ovn" failed (add): RPC failed; request ip return 500 configure nic eth0 for pod <pod>/<namespace> failed: network <pod-ip>/16 with gateway <gateway> is not ready for interface eth0 after 200 checks: resolve MAC address of <gateway> timeout: read packet <mac>: i/o timeout
  ```

- `kube-ovn-cni` and `kube-ovn-pinger` on the node crash-loop. `kube-ovn-cni` stops at `wait ovn0 gw ready` because `ovn0` cannot reach the join subnet gateway, and the pinger has no route to the `kubernetes` Service on `443`. Neighbor table overflow and `sendmsg: invalid argument` are absent. A node reboot restores it.
- Pods get no IP: the `cni-server` log shows `init node gw` and `network ready after 1 ping, gw <join-gateway>`, then for each new Pod `network not ready after 3 ping to gateway` up to `network not ready after 15 ping to gateway`, next to `failed to set checksum off for genev_sys_6081, exit status 1` and `could not open network device <id>_h (No such device)`.
- The global plugin `Alauda Container Platform Base` shows installation failed (`kubectl get ars -A` shows `cni-kube-ovn` `Failed`). On one node `kube-ovn-pinger` logs `failed to resolve dns kube-ovn.io. ... i/o timeout`, `ovs-ovn` logs `Failed to locate tunnel to reach main chassis`, `kube-ovn-cni` logs `failed to replace route ... network is unreachable`, and `ovs-vsctl show` lists no Geneve `remote_ip` for that node, although UDP `6081` is open and `6443` answers.
- The console shows an internal server error, and platform components on one node time out to other services and to the API server (`context deadline exceeded`, `Client.Timeout exceeded while awaiting headers`).
- A sandbox is recreated hundreds of thousands of times with `plugin type="kube-ovn" failed (add): netplugin failed with no error message: signal: segmentation fault (core dumped)`.
- Pods on the node can be neither created nor killed (`KillPodSandboxError ... dial unix /run/openvswitch/kube-ovn-daemon.sock: connect: no such file or directory`), `kube-ovn-cni` fails its probes on `10665`, and its log stops after `finish adding chassis annotation`.
- ALB Pods do not start on one physical worker that carries several underlay subnets in an overlay cluster: `resolve MAC address of <gateway> timeout`, `failed to get provider info: failed to get vlan vlan-<id>: vlan.kubeovn.io "vlan-<id>" not found`, and the `ovs-ovn` Pod memory grows until it is OOM-killed, drops and grows again.

A different report: from the node, a destination and port answer; from a Pod, the same destination does not.

## Root Cause

### Cause 1: stale OVS or ovn-controller state on one node, cleared by restarting ovs-ovn and kube-ovn-cni there

The local `ovn-controller` or `ovs-vswitchd` on the node holds a stale logical flow, port binding or MAC entry. Gateway MAC resolution from the Pod network namespace, the `ovn0` gateway check, or tunnel setup then fails on that node only. Restarting `ovs-ovn` (OVS and `ovn-controller`) and `kube-ovn-cni` on that node resynchronizes them from the OVN southbound database and recovers forwarding for every signature listed under Issue. The restart does not explain why the state went stale, and the reason has not been established. Save the logs before restarting.

Two variants have extra hints:

- `kube-ovn-controller` logging a continuous stream of `http: TLS handshake error from <source>:<port>: client sent an HTTP request to an HTTPS server` on port `10660`, all from one address, identifies a scanner or security agent sending plain HTTP to the controller. It is worth stopping, but it was not shown to cause the node failure.
- For the variant with `vlan.kubeovn.io ... not found` and a growing `ovs-ovn`, the memory growth on a Kylin node may be related to the kernel; upgrading the kernel and observing was advised, without a confirmed mechanism.

When `<gateway>` in the `resolve MAC address` message is a physical underlay gateway and several nodes fail, the physical network is the usual fault; see [Kube-OVN underlay Pods fail with resolve MAC address timeout or bridge network InitOVSBridgeFailed on ACP](Kube-OVN_underlay_Pods_fail_with_resolve_MAC_address_timeout_or_bridge_network_InitOVSBridgeFailed_on_ACP.md).

### Cause 2: a node of a deleted cluster still has container services and iptables rules

The path from the node to a destination works and the same path from a Pod does not. A node in that path used to be a node of a cluster that was later deleted, and the node cleanup was never run, so the old cluster's container services and iptables rules are still on the host and break Pod networking. Which rule is responsible, and whether the node hosts the failing Pod or is its destination, varies; check every node in the path that has this history.

## Resolution

### Cause 1: stale OVS or ovn-controller state on one node, cleared by restarting ovs-ovn and kube-ovn-cni there

1. Save the logs and the tunnel state of the node:

   ```bash
   kubectl -n kube-system logs <ovs-ovn-pod-on-this-node> --tail=500 > /root/ovs-ovn.before-restart.log
   kubectl -n kube-system logs <kube-ovn-cni-pod-on-this-node> --tail=500 > /root/kube-ovn-cni.before-restart.log
   kubectl -n kube-system logs <kube-ovn-cni-pod-on-this-node> --tail=500 | grep -E 'network not ready after|wait ovn0 gw ready|failed to replace route|failed to get vlan|finish adding chassis annotation' | tail
   kubectl -n kube-system exec <ovs-ovn-pod-on-this-node> -- ovs-vsctl show | grep -C5 remote_ip
   ```

2. Restart `ovs-ovn` and `kube-ovn-cni` on that node only.

   > **Warning:** Deleting `ovs-ovn` and `kube-ovn-cni` stops forwarding and sandbox creation on the node until both new Pods are Ready; expect a short traffic break for the Pods on it. Only on a node that shows one of the signatures above while the other nodes are healthy, one node at a time, preferably in a maintenance window. Do not roll the DaemonSets across the cluster. There is nothing to roll back; the DaemonSets recreate the Pods and the saved logs are the only record of the failed state.

   ```bash
   kubectl -n kube-system delete pod <ovs-ovn-pod-on-this-node> <kube-ovn-cni-pod-on-this-node>
   kubectl -n kube-system get pod -o wide | grep -E 'ovs-ovn|kube-ovn-cni|kube-ovn-pinger' | grep <node-name>
   ```

   For the `kube-ovn-daemon.sock` variant whose log stops at `finish adding chassis annotation`, deleting only the `ovs-ovn` Pod was enough. Rebooting the node has the same effect as this restart, with a larger impact.

3. Verify after `ovn-controller` has reconnected: `ovn0` reaches the join gateway, and Pods on the node start.

   ```bash
   kubectl -n kube-system exec <ovs-ovn-pod-on-this-node> -- pgrep -a ovn-controller
   ping -c 3 -I ovn0 <join-gateway>
   ```

4. For the TLS handshake variant, find the source address and have its owner stop sending plain HTTP to port `10660`:

   ```bash
   kubectl -n kube-system logs deploy/kube-ovn-controller --tail 2000 | grep 'TLS handshake error from' | sed -E 's/.*error from ([0-9.]+):.*/\1/' | sort | uniq -c | sort -rn | head
   ```

5. For the `vlan.kubeovn.io ... not found` variant, watch `ovs-ovn` memory after the restart:

   ```bash
   kubectl -n kube-system top pod -l app=ovs | grep <ovs-ovn-pod-on-this-node>
   ```

If the node keeps failing at `wait ovn0 gw ready` after this restart, see Cause 6 of the NIC rename article in the Related articles, which flushes the `br-int` flows.

### Cause 2: a node of a deleted cluster still has container services and iptables rules

1. On the node, confirm the split and look for what the deleted cluster left behind:

   ```bash
   timeout 3 bash -c '</dev/tcp/<destination>/<port>' && echo open || echo closed
   systemctl list-units --type=service --all | grep -Ei 'docker|kubelet|containerd'
   crictl ps -a
   iptables-save > /root/iptables.before-node-cleanup
   grep -Ei 'KUBE|OVN|CNI' /root/iptables.before-node-cleanup | head
   ```

2. Run the platform's node cleanup script on that node. When a node is deleted from a cluster in the web console, the dialog offers **Download Cleanup Script**.

   > **Warning:** The cleanup script removes the Kubernetes and container data on the node, and it cannot be undone; the saved iptables file is only a record of the old rules. Run it only when the node path works, the Pod path fails, the node belonged to a deleted cluster and was never cleaned, and the leftover services or rules above are present. Never run it on a healthy member of a cluster in use; if the node has since joined a cluster, remove it from that cluster first.

   ```bash
   sudo bash <cleanup-script>.sh
   ```

3. Retest from the Pod. Add the node to a cluster again afterwards if it should belong to one.

## Diagnostic Steps

1. When the cluster status is abnormal and the CNI is only suspected, test the cluster API VIP on `6443` against a master address first; a VIP that does not answer is not a CNI fault (see [All masters NotReady: cluster VIP not forwarding 6443, or kubelet and runtime not started after a reboot on ACP](All_masters_NotReady_cluster_VIP_not_forwarding_6443_or_kubelet_and_runtime_not_started_after_a_reboot_on_ACP.md)).

   ```bash
   curl -k --max-time 5 -s -o /dev/null -w '%{http_code}\n' https://<cluster-vip>:6443/healthz
   curl -k --max-time 5 -s -o /dev/null -w '%{http_code}\n' https://<master-ip>:6443/healthz
   ```

2. Count the Pods that are not running per node:

   ```bash
   kubectl get pod -A --field-selector=status.phase!=Running,status.phase!=Succeeded -o custom-columns=NODE:.spec.nodeName --no-headers | sort | uniq -c
   kubectl -n kube-system get pod -o wide | grep -E 'kube-ovn-cni|ovs-ovn|kube-ovn-pinger' | grep <node-name>
   ```

3. Rule out the look-alikes on the node before restarting anything:

   ```bash
   dmesg -T | grep -i neighbour | tail
   journalctl -k -b -1 | grep -i 'neighbor table' | tail
   ss -lnt | grep 10665 || true
   kubectl -n kube-system get pod -o wide | grep ovn-central
   nc -v -z -w 2 <ovn-central-node-ip> 6642
   tcpdump -ni any -c 20 'udp and port 6081'
   ```

- `neighbor table overflow` in the current or previous boot, `10665` blocked, `6642` timing out, or an invalid `/etc/origin/openvswitch`: see the `kube-ovn-cni` unready article.
- No UDP `6081` packets from the other nodes, or a node that works only after `ethtool -K <nic> tx off`: see [Cross-node Pod traffic fails on the Kube-OVN Geneve overlay because of UDP 6081, TX offload or MTU on ACP](Cross_node_Pod_traffic_fails_on_the_Kube-OVN_Geneve_overlay_because_of_UDP_6081_TX_offload_or_MTU_on_ACP.md).
- A renamed NIC, a wrong clock or a re-added node: see the NIC rename article.
- None of these, one node only, with an overlay gateway: Cause 1.
- The node reaches the destination and the Pod does not, and a node in the path came from a deleted cluster: Cause 2.
