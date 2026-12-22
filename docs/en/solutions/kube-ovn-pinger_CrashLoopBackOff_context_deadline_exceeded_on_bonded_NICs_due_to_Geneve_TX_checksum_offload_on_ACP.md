---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.3.x
---

# kube-ovn-pinger CrashLoopBackOff context deadline exceeded on bonded NICs due to Geneve TX checksum offload on ACP

## Issue

Right after a workload cluster is created on physical machines whose network uses a bond, every `kube-ovn-pinger` pod in `kube-system` is `0/1` `CrashLoopBackOff`. Other pods that talk to the API server, such as `kube-prometheus-exporter-kube-state` and `vm-operator` in `cpaas-system`, can crash-loop as well.

The `kube-ovn-pinger` log shows that the pod cannot reach the API server through the `kubernetes` Service ClusterIP:

```text
config.go:162] failed to get self pod kube-system/kube-ovn-pinger-<pod>: Get "https://<cluster-ip>:443/api/v1/namespaces/kube-system/pods/kube-ovn-pinger-<pod>?timeout=15s": context deadline exceeded (Client.Timeout exceeded while awaiting headers)
"failed to parse config" err=... context deadline exceeded
```

`<cluster-ip>` is the ClusterIP of the `default/kubernetes` Service (`443/TCP`). The nodes themselves can reach each other.

The same log, on the worker nodes only while the pinger on the control-plane node is `Running`, also appears when UDP `6081` is blocked between the nodes (Cause 2), and then turning off TX offload does not help. Rule that out first with Diagnostic Steps, step 3, before changing offload settings.

## Root Cause

### Cause 1: TX checksum offload on the bond's slave NICs corrupts Geneve packets

Kube-OVN carries pod traffic between nodes in Geneve tunnels (UDP `6081`). With TX checksum offload enabled, the kernel leaves the checksum of the encapsulated packets for the NIC to fill in. On some physical NICs, the checksum computed after offload for Geneve-encapsulated packets is wrong, so the receiving side drops the packets.

Pod-to-API-server traffic through the `kubernetes` Service crosses that path, so it times out, and `kube-ovn-pinger` exits because it cannot load its own pod. Host-to-host traffic is not encapsulated and keeps working, which is why the nodes look healthy.

A bond is a virtual interface: the offload is actually performed by its slave (member) NICs, so the setting has to be changed on every slave NIC, not only on the bond.

The permanent fix is a NIC firmware update from the NIC vendor. Disabling TX offload is the workaround.

### Cause 2: UDP 6081 is blocked between the nodes

When a host firewall, security group or network ACL drops UDP `6081` between the worker nodes and the control-plane nodes, the Geneve tunnel never carries traffic. Pod traffic from the workers to the API server through the `kubernetes` Service crosses that tunnel, so every pinger on the workers times out with the log above and stays in `CrashLoopBackOff`; the pinger on the control-plane node reaches the API server on its own node and keeps running. `tcpdump` on a worker shows no UDP `6081` packets from the other nodes at all, which tells this cause apart from Cause 1, where the packets arrive but carry bad checksums. Disabling TX offload does not help here.

A one-way policy fails in the same way as a complete block. When the policy allows TCP only, or allows UDP `6081` from the control-plane nodes to the workers but not from the workers to the control-plane nodes, the workers do receive Geneve packets and a capture on a worker shows them, yet their replies are dropped, the tunnel carries no traffic, and the pinger on the added node still logs the timeout above. On a newly added node, check the security group attached to that node as well as the host firewall: a security group that does not allow UDP at all produces the same log, and turning TX offload off or restarting `ovs-ovn` and `kube-ovn-cni` does not help.

On a newly deployed cluster, TCP `6642` to the `ovn-central` nodes is often blocked by the same policy. Then `kube-ovn-cni` on the workers also restarts with `network not ready after <n> ping to gateway`, and `kube-ovn-controller` logs `chassis ... not registered for node ...`. Opening `6642` brings the CNI up; the pingers recover only after `6081` is opened as well. The general procedure for a blocked Geneve port is in [Cross-node Pod traffic fails on the Kube-OVN Geneve overlay because of UDP 6081, TX offload or MTU on ACP](Cross_node_Pod_traffic_fails_on_the_Kube-OVN_Geneve_overlay_because_of_UDP_6081_TX_offload_or_MTU_on_ACP.md), Cause 1.

## Resolution

### Cause 1: TX checksum offload on the bond's slave NICs corrupts Geneve packets

1. On each affected node, list the slave NICs of the bond:

   ```bash
   cat /proc/net/bonding/<bond-name> | grep 'Slave Interface'
   ```

2. Disable TX offload on every slave NIC.

   > **Warning:** Changing NIC offload settings can briefly disturb traffic on that NIC and moves checksum work to the CPU, which increases CPU usage under heavy traffic. Apply it only when the checksum-offload signature in the Diagnostic Steps is confirmed, and on production clusters apply it one node at a time. To roll back, run `ethtool -K <nic> tx on` and remove the persistent setting from step 3.

   ```bash
   ethtool -K <nic> tx off
   ethtool -k <nic> | grep -E 'tx-checksumming|tx-checksum-ip-generic'
   ```

   Expected: `tx-checksumming: off`.

3. Make the setting persistent across reboots. On systems that use `network-scripts`, add the option to the configuration file of each slave NIC:

   ```bash
   echo 'ETHTOOL_OPTS="-K <nic> tx off"' >> /etc/sysconfig/network-scripts/ifcfg-<nic>
   ```

   On systems managed by NetworkManager without `network-scripts`, use the equivalent persistent setting of that tool.

4. Delete the crash-looping pods so they restart immediately instead of waiting for the back-off:

   ```bash
   kubectl -n kube-system delete pod -l app=kube-ovn-pinger
   ```

   Confirm they become `1/1 Running`.

5. Contact the NIC vendor for a firmware update that fixes Geneve checksum offload. After the firmware is updated, TX offload can be re-enabled and verified.

### Cause 2: UDP 6081 is blocked between the nodes

1. On a worker, capture Geneve traffic while a pinger restarts, and test TCP `6642` to each `ovn-central` node:

   ```bash
   tcpdump -ni any -c 20 'udp and port 6081'
   kubectl -n kube-system get pod -o wide | grep ovn-central
   nc -v -z -w 2 <ovn-central-node-ip> 6642
   ```

   No UDP `6081` packets from the other nodes confirms this cause. `Ncat: TIMEOUT.` on `6642` means that port is blocked too. Packets arriving on the new node do not rule this cause out, because the block may be on the return direction only: read the host firewall on the new node and on the control-plane nodes, and the security group attached to the new node, and check whether UDP is allowed in both directions.

2. Open UDP `6081` between all cluster nodes, in both directions, and TCP `6642` from every node to the `ovn-central` nodes, on the host firewalls and on every network device in the path. Limit the source to the cluster node addresses. A rule that allows only TCP, or UDP from the control-plane nodes to the workers without the reverse, must be changed so that UDP `6081` is allowed both ways between every pair of nodes.

   > **Warning:** The rules open the Geneve and OVN southbound ports on the nodes. Restrict the source to the node CIDR and apply them in a maintenance window with console access. To roll back, delete the same rules (`iptables -D INPUT ...`); rules on a network device are rolled back on that device.

   ```bash
   iptables -I INPUT -p udp -s <node-cidr> --dport 6081 -j ACCEPT
   iptables -I INPUT -p tcp -s <node-cidr> --dport 6642 -j ACCEPT   # on the ovn-central nodes
   ```

   Persist the rules with the mechanism the nodes already use (`iptables-save`, `firewall-cmd --permanent`, or the cloud security group).

3. Repeat the capture until Geneve packets arrive, then delete the crash-looping pinger Pods so they restart without waiting for the back-off:

   ```bash
   kubectl -n kube-system delete pod -l app=kube-ovn-pinger
   kubectl -n kube-system get pod -o wide | grep -E 'kube-ovn-pinger|kube-ovn-cni'
   ```

   Expected: every pinger and `kube-ovn-cni` Pod becomes `Running` and Ready. Do not turn TX offload off for this cause.

## Diagnostic Steps

1. Check whether the failure is limited to pod-to-Service traffic. From the node, the API server answers; from inside the pod network, the ClusterIP times out:

   ```bash
   kubectl get svc -n default kubernetes
   curl -k -m 5 https://<master-ip>:6443/healthz            # on the node: ok
   ```

   If the node cannot reach `<master-ip>:6443` either, the problem is in the host network (firewall, routing), not in the overlay.

2. Check the offload state of the bond's slave NICs. `tx-checksumming: on` on a slave NIC of the encapsulation path matches this issue; `off [fixed]` rules it out:

   ```bash
   ethtool -k <nic> | grep -E 'tx-checksumming|tx-checksum-ip-generic'
   ```

3. Capture Geneve traffic on the receiving node. Packets arriving with bad checksums point at the offload (Cause 1). No UDP `6081` packets arriving from the other nodes at all while the sender transmits means the port is blocked between the nodes (host firewall, security group or network firewall), not an offload fault (Cause 2): open UDP `6081` between all nodes in both directions and delete the `kube-ovn-pinger` Pods as in Resolution, Cause 2, before you touch the offload settings:

   ```bash
   tcpdump -i <nic> -nn -vv udp port 6081
   ```

   A capture taken on the sending node shows bad checksums whenever offload is on, because `tcpdump` sees the packet before the NIC fills in the checksum. Only a capture on the receiving side is evidence. If UDP `6081` packets do arrive from the other nodes, capture on a control-plane node while a worker pinger restarts: no UDP `6081` from the worker, or a firewall or security group rule that allows UDP in one direction only, is the same Cause 2.

4. If disabling TX offload on all slave NICs makes `kube-ovn-pinger` recover, Cause 1 is confirmed. If the pingers recover only after UDP `6081` is opened, it is Cause 2.
