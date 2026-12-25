---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.0.x
  - 4.1.x
  - 4.2.x
  - 4.3.x
---

# Pods do not start and ovn-central logs Connection refused on 6641 or 6642 after master disks fill on ACP

## Issue

On an Alauda Container Platform cluster with Kube-OVN, containers do not start, and restarting the Kube-OVN Pods on the node where the workload runs does not help. The `ovn-central` log repeats connection failures to the OVN Northbound and Southbound databases:

```text
failed to query leader info from ovsdb-server <ip> for database OVN_Southbound: ... exit status 1
output: ovsdb-client: failed to connect to "tcp:<ip>:6642" (Connection refused)
failed to query leader info from ovsdb-server <ip> for database OVN_Northbound: ... exit status 1
output: ovsdb-client: failed to connect to "tcp:<ip>:6641" (Connection refused)
```

`<ip>` is a control-plane (master) node that runs `ovn-central`. Port `6641` is the Northbound database and `6642` the Southbound database.

## Root Cause

### Cause 1: the OVN databases refuse connections because filesystems on the masters are full

When the filesystems on the master nodes that run `ovn-central` are full, the OVS/OVN databases break and `ovsdb-server` refuses connections on `6641` and `6642`. Pod networking then fails for every workload that needs those databases. Restarting only `ovs-ovn` on the workload's node leaves the errors in place, because the databases on the masters are not answering.

Service comes back after the master disks are freed, `ovn-central` is restarted, and `ovs-ovn` is restarted after it. A restart while the disks are still full puts the databases back into the same failure.

## Resolution

### Cause 1: the OVN databases refuse connections because filesystems on the masters are full

Only when the `ovn-central` log shows `Connection refused` to `6641` or `6642`. Check the masters behind those addresses before restarting anything.

1. Find the OVN Pods and check the disks on each master named in the refused connections:

   ```bash
   kubectl -n kube-system get pod -o wide | grep -E 'ovn-central|ovs-ovn'
   df -hT / /var /cpaas
   ```

2. If a filesystem is full, free it first; see [Node disk alert or DiskPressure eviction: finding what filled the node on ACP](./Node_disk_alert_or_DiskPressure_eviction_finding_what_filled_the_node_on_ACP.md).
3. Restart `ovn-central` on the affected masters.

   > **Warning:** Deleting an `ovn-central` Pod drops OVN database leadership for the time it is down; new Pods can fail to get network configuration until it is Ready, and existing traffic may briefly be disturbed. Precondition: the log signature above is confirmed and the master disks have free space. Rollback: none needed; the controller recreates the Pod.

   ```bash
   kubectl -n kube-system delete pod <ovn-central-pod>
   kubectl -n kube-system get pod -o wide | grep ovn-central
   ```

4. When `ovn-central` is Running and Ready, restart `ovs-ovn` on the nodes whose workloads were failing. Restarting `ovs-ovn` before `ovn-central` does not clear the failure.

   > **Warning:** Deleting an `ovs-ovn` Pod restarts the node's OVS datapath helper; Pods on that node can lose connectivity during the restart. Precondition: `ovn-central` is already Running, and you delete the `ovs-ovn` Pod of the failing node from the list in step 1. Rollback: none needed; the DaemonSet recreates the Pod.

   ```bash
   kubectl -n kube-system delete pod <ovs-ovn-pod>
   ```

5. Confirm new Pods reach Running. To read the log from before the restart:

   ```bash
   kubectl -n kube-system logs <ovn-central-pod> -p --tail=80
   ```

## Diagnostic Steps

1. Match the signature in the `ovn-central` log:

   ```bash
   kubectl -n kube-system logs <ovn-central-pod> --tail=50 | grep -E '6641|6642|Connection refused'
   ```

   `Connection refused` on `6641` or `6642` from `ovsdb-client` points to this article.

2. On each master named in that log, run `df -hT`. A full filesystem confirms Cause 1.
3. If the master disks have space, check the `ovn-central` Pods and the database leaders before blaming the disk:

   ```bash
   kubectl -n kube-system get pod -o wide | grep ovn-central
   kubectl -n kube-system get pod -l ovn-nb-leader=true -o wide
   kubectl -n kube-system get pod -l ovn-sb-leader=true -o wide
   kubectl -n kube-system get endpoints ovn-nb ovn-sb ovn-northd
   ```

   All `ovn-central` Pods `1/1 Running`, one NB leader, one SB leader, and populated endpoints mean the databases are up; a few `Connection refused` lines from startup are then not the fault. Look at the path between the nodes instead:

   - A TCP test from a worker to a master on `6642` times out (for example `telnet <master-ip> 6642` returns `Connection timed out`), `kube-ovn-cni` logs `network not ready after <n> ping to gateway`, or `kube-ovn-controller` logs `chassis ... not registered for node`: a firewall blocks the OVN database ports; see Cause 5 of [kube-ovn-cni fails on one node after a NIC rename, clock skew, or hostname change on ACP](./kube-ovn-cni_fails_on_one_node_after_a_NIC_rename_clock_skew_or_hostname_change_on_ACP.md).
   - Pods (for example `kube-ovn-pinger`) cannot reach the `kubernetes` Service ClusterIP on `443` or the masters on `6443` while the hosts can, or `kube-ovn-pinger` is `CrashLoopBackOff` with `failed to get self pod ... context deadline exceeded`: the Geneve overlay is broken by a blocked UDP `6081` or by NIC transmit offload (including on Kylin OS hosts); see [Cross-node Pod traffic fails on the Kube-OVN Geneve overlay because of UDP 6081, TX offload or MTU on ACP](./Cross_node_Pod_traffic_fails_on_the_Kube-OVN_Geneve_overlay_because_of_UDP_6081_TX_offload_or_MTU_on_ACP.md).

4. After the restarts, a new Pod should start. If `6642` is still refused, the disk is still full or `ovn-central` did not become Ready; check that Pod before restarting `ovs-ovn` again.
