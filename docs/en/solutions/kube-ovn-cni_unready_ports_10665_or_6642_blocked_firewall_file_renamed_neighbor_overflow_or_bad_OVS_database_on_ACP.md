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

# kube-ovn-cni unready: ports 10665 or 6642 blocked, firewall file renamed, neighbor overflow or bad OVS database on ACP

Related articles: [Kube-OVN fails on one node only, or Pod traffic fails while the node path works, on ACP](Kube-OVN_fails_on_one_node_only_or_Pod_traffic_fails_while_the_node_path_works_on_ACP.md), [kube-ovn-cni fails on one node after a NIC rename, clock skew or hostname change on ACP](kube-ovn-cni_fails_on_one_node_after_a_NIC_rename_clock_skew_or_hostname_change_on_ACP.md), [Cross-node Pod traffic fails on the Kube-OVN Geneve overlay because of UDP 6081, TX offload or MTU on ACP](Cross_node_Pod_traffic_fails_on_the_Kube-OVN_Geneve_overlay_because_of_UDP_6081_TX_offload_or_MTU_on_ACP.md).

## Issue

On a Kube-OVN cluster a node is `Ready`, but `kube-ovn-cni`, `ovs-ovn` or `kube-ovn-pinger` in `kube-system` is not, or new Pods on that node stay in `ContainerCreating` or `Init`. Typical messages:

- probe failures on port `10665` (`/readyz`, `/livez`) with `connect: connection refused` or a timeout, and `Container cni-server failed liveness probe, will be restarted`;
- `kubectl logs` for Pods on the node fails with `no route to host` after a reboot;
- `cni-server` exits with code `143` and logs `sendmsg: invalid argument`, `failed to init ovn0 check` and `failed to initialize node gateway`;
- sandbox events `plugin type="kube-ovn" failed (add): RPC failed; Post "http://dummy/api/v1/add": dial unix /run/openvswitch/kube-ovn-daemon.sock: connect: no such file or directory`;
- `kube-ovn-cni` repeats `<ovn0-ip> network not ready after <n> ping to gateway <join-gateway>` after `wait ovn0 gw ready`.

The visible symptom is often elsewhere: the platform console returns `500`, Pods including `coredns` are `Unknown`, `ContainerCreating`, `Init:0/1` or `Pending`, or a plugin fails to install. `dial unix /run/openvswitch/kube-ovn-daemon.sock` only says that `kube-ovn-cni` is not serving on that node; find out why it is down before clearing anything.

## Root Cause

### Cause 1: the CNI health port TCP 10665 is dropped by the host firewall

`kube-ovn-cni` serves its readiness and liveness endpoints on TCP `10665`. When the host `iptables` or firewall policy drops that port, the kubelet probes time out, `kube-ovn-cni` is restarted again and again, and its own log shows no programming error.

### Cause 2: after a reboot the firewall rules file was renamed to end in .old

After a node reboot (for example one that followed a kernel argument change such as `fips=0`), the firewall configuration that opened the cluster and CNI ports was renamed so that its file name ends in `.old`. The firewall service no longer loads it, the default policy drops cluster traffic, and `kubectl logs` for Pods on the node returns `no route to host`.

### Cause 3: neighbour: arp_cache: neighbor table overflow!

The kernel neighbor (ARP) table of the node is full. `ovn0` cannot resolve the join subnet gateway, so `kube-ovn-cni` fails its gateway check with `sendmsg: invalid argument`, `failed to init ovn0 check` and `failed to initialize node gateway`, and the kernel log shows `neighbour: arp_cache: neighbor table overflow!`. The thresholds `net.ipv4.neigh.default.gc_thresh1/2/3` are too low for the neighbor entries the Pods on the node need; see [Node NotReady with neighbor table overflow because gc_thresh is too low for the Pods on a Kube-OVN node on ACP](Node_NotReady_with_neighbor_table_overflow_because_gc_thresh_is_too_low_for_the_Pods_on_a_Kube-OVN_node_on_ACP.md) for the sizing.

### Cause 4: ovn-controller is not running because /etc/origin/openvswitch holds an invalid database

The local Open vSwitch database of the node lives under `/etc/origin/openvswitch`. When it holds invalid data, `ovsdb-server` and `ovs-vswitchd` run but `ovn-controller` does not. `kube-ovn-cni` and `ovs-ovn` are `CrashLoopBackOff`, `kube-ovn-pinger` stays `ContainerCreating`, the probe to `https://<node-ip>:10665/readyz` is refused, and the logs name invalid interface data in the local database. A node reboot or a VM restore does not clear it, because the database is on disk.

The same applies when the container runtime was moved from Docker to containerd and the pre-migration OVS database was left in place: `kube-ovn-cni` does not start and Pods get no address.

A third form: `kube-ovn-cni` is `CrashLoopBackOff` with `connection refused` on `10665`, sandbox creation fails with the `kube-ovn-daemon.sock` error above (some events end in `EOF`), and the `kube-ovn-cni` log has many `could not open network device <id>_h (No such device)`, `skip del port request` and `ovs-vsctl command took too long` warnings. Restarting `ovs-ovn` and `kube-ovn-cni` does not help, and clearing the local OVS database does. Which part of the OVS data was faulty is not known.

This is not the same as a hand-installed Docker that overwrote the containerd binaries; there the fix is to restore those binaries and leave this directory alone (see [Pods fail on one Kube-OVN node after Docker or a second runtime is installed or old cluster state remains on ACP](Pods_fail_on_one_Kube-OVN_node_after_Docker_or_a_second_runtime_is_installed_or_old_cluster_state_remains_on_ACP.md)).

### Cause 5: worker chassis cannot register because TCP 6642 to ovn-central is blocked

`ovn-controller` on every node registers its chassis in the OVN southbound database, which `ovn-central` serves on TCP `6642` on the control-plane nodes. When a firewall between the workers and the control-plane nodes drops `6642` (often on a newly deployed cluster), the workers never register. `kube-ovn-controller` logs `chassis "<id>" not registered for node <node>, do chassis gc once`, `failed to update chassis tag for node <node>: chassis <id> not found for node <node>` and `error syncing add node "<node>": chassis <id> not found ..., requeuing` for each worker. `kube-ovn-cni` on the workers initializes the node gateway (`init node gw`, `wait ovn0 gw ready`) and then counts `network not ready after <n> ping to gateway <join-gateway>` until it is restarted, so it accumulates hundreds of restarts. `ping` from a worker to the control-plane nodes works; only a TCP test to `6642` shows the block. The same mechanism on a newly added node is Cause 5 of [kube-ovn-cni fails on one node after a NIC rename, clock skew or hostname change on ACP](kube-ovn-cni_fails_on_one_node_after_a_NIC_rename_clock_skew_or_hostname_change_on_ACP.md).

A blocked UDP `6081` usually comes with it and keeps `kube-ovn-pinger` on the workers in `CrashLoopBackOff` with `context deadline exceeded` after the CNI has recovered; see Cause 1 of the Geneve article linked above.

## Resolution

### Cause 1: the CNI health port TCP 10665 is dropped by the host firewall

Allow TCP `10665` on the affected node.

> **Warning:** Opening `10665` exposes the CNI health endpoint on the node. Restrict the source to the node itself or the cluster node range if the policy supports it. A `firewalld` reload can interrupt unrelated flows for a moment. Roll back with `iptables -D INPUT -p tcp --dport 10665 -j ACCEPT` or `firewall-cmd --permanent --remove-port=10665/tcp && firewall-cmd --reload`.

```bash
iptables -I INPUT -p tcp --dport 10665 -j ACCEPT
# or, when firewalld manages the node:
firewall-cmd --permanent --add-port=10665/tcp
firewall-cmd --reload
```

`ss -lnt | grep 10665` shows the listener, and the `kube-ovn-cni` Pod on the node becomes Ready.

### Cause 2: after a reboot the firewall rules file was renamed to end in .old

Find the rules file whose name now ends in `.old` and give it back the name the firewall service loads.

> **Warning:** Restarting the firewall can drop the session you are working in. Work from a console, keep a copy of the current file, and make sure the restored file still allows SSH and the API server. A wrong file can lock the node out; the rename itself is reversible.

```bash
find /etc -name '*.old' -print
cp -a <current-file> <current-file>.before-fix 2>/dev/null || true
mv <renamed-file>.old <current-file>
systemctl restart firewalld || systemctl restart iptables
```

Use the path that `find` prints on this node; the location depends on the firewall service in use.

### Cause 3: neighbour: arp_cache: neighbor table overflow!

Raise the IPv4 neighbor garbage-collection thresholds, largest first so that the kernel accepts the intermediate values, persist them, and restart `kube-ovn-cni` on the node. `1024`, `2048` and `4096` cleared the `ovn0` check failure; size them for the node with the neighbor-overflow article linked above.

> **Warning:** Larger neighbor tables use more kernel memory. Apply on the affected node first. Roll back by writing the previous values and removing the sysctl file. Deleting the `kube-ovn-cni` Pod stops sandbox creation on the node until the new Pod is Ready.

```bash
sysctl -w net.ipv4.neigh.default.gc_thresh3=4096
sysctl -w net.ipv4.neigh.default.gc_thresh2=2048
sysctl -w net.ipv4.neigh.default.gc_thresh1=1024
cat >/etc/sysctl.d/99-kube-ovn-neigh.conf <<'EOF'
net.ipv4.neigh.default.gc_thresh1 = 1024
net.ipv4.neigh.default.gc_thresh2 = 2048
net.ipv4.neigh.default.gc_thresh3 = 4096
EOF
sysctl --system
kubectl -n kube-system delete pod <kube-ovn-cni-pod-on-this-node>
```

### Cause 4: ovn-controller is not running because /etc/origin/openvswitch holds an invalid database

Only on the one node where `ovn-controller` is not running while `ovsdb-server` and `ovs-vswitchd` are, and the logs name invalid interface data; or after a Docker-to-containerd move left the old database; or when `kube-ovn-cni` crash-loops with the `kube-ovn-daemon.sock` error and a restart of `ovs-ovn` and `kube-ovn-cni` alone did not help. Archive and clear the local OVS database, then recreate the OVN Pods of that node.

> **Warning:** Clearing `/etc/origin/openvswitch` deletes the local OVS database of the node. Forwarding on the node stops until the new `ovs-ovn` Pod is Ready; flows and port bindings are rebuilt from the OVN southbound database. Do not confuse it with `/etc/origin/ovn`, the central NB/SB database on the control-plane nodes. Run it on one node at a time, from a console. Roll back by restoring the archive and deleting the `ovs-ovn` Pod again (which also restores the faulty database).

```bash
kubectl -n kube-system exec <ovs-ovn-pod-on-this-node> -- pgrep -a ovn-controller
mkdir -p /root/openvswitch.db.before
cp -a /etc/origin/openvswitch/. /root/openvswitch.db.before/
rm -rf /etc/origin/openvswitch/*
kubectl -n kube-system delete pod <ovs-ovn-pod-on-this-node>
kubectl -n kube-system delete pod <kube-ovn-cni-pod-on-this-node>
```

Wait until `ovn-controller` runs inside the new `ovs-ovn` Pod before retrying application Pods.

### Cause 5: worker chassis cannot register because TCP 6642 to ovn-central is blocked

1. From a failing worker, test TCP `6642` (and `6641`) to each node that runs `ovn-central`, and compare with a working node:

   ```bash
   kubectl -n kube-system get pod -o wide | grep ovn-central
   nc -v -z -w 2 <ovn-central-node-ip> 6642
   curl -v --max-time 5 telnet://<ovn-central-node-ip>:6642
   ```

   A timeout from the worker confirms the block.

2. Open TCP `6642` from every node to the `ovn-central` nodes on the host firewalls and on every network device in the path, and open UDP `6081` between all nodes at the same time.

   > **Warning:** The rule opens the OVN southbound database port. Limit the source to the cluster node range. A rule on a network device is rolled back on that device; a host rule with `iptables -D`.

   ```bash
   iptables -I INPUT -p tcp -s <node-cidr> --dport 6642 -j ACCEPT   # on the ovn-central nodes
   ```

3. Once `nc` connects, `kube-ovn-cni` on the workers recovers by itself. If one stays in back-off, delete it so the DaemonSet recreates it at once (sandbox creation on that node pauses until the new Pod is Ready):

   ```bash
   kubectl -n kube-system delete pod -l app=kube-ovn-cni --field-selector spec.nodeName=<node-name>
   kubectl -n kube-system get pod -o wide | grep -E 'kube-ovn-cni|kube-ovn-pinger'
   ```

## Diagnostic Steps

1. When the cluster status is abnormal and the CNI is only suspected, first test the cluster API VIP on `6443` and compare it with a master address. A VIP that does not answer while the master does is a VIP forwarding fault, not the CNI; see [All masters NotReady: cluster VIP not forwarding 6443, or kubelet and runtime not started after a reboot on ACP](All_masters_NotReady_cluster_VIP_not_forwarding_6443_or_kubelet_and_runtime_not_started_after_a_reboot_on_ACP.md).

   ```bash
   curl -k --max-time 5 -s -o /dev/null -w '%{http_code}\n' https://<cluster-vip>:6443/healthz
   curl -k --max-time 5 -s -o /dev/null -w '%{http_code}\n' https://<master-ip>:6443/healthz
   ```

2. Find where the failures cluster and read the CNI Pod:

   ```bash
   kubectl -n kube-system get ds kube-ovn-cni ovs-ovn kube-ovn-pinger -o wide
   kubectl get pod -A --field-selector=status.phase!=Running,status.phase!=Succeeded -o custom-columns=NODE:.spec.nodeName --no-headers | sort | uniq -c
   kubectl -n kube-system describe pod <kube-ovn-cni-pod>
   kubectl -n kube-system logs <kube-ovn-cni-pod> --all-containers --previous --tail=200
   kubectl -n kube-system logs deploy/kube-ovn-controller --tail=200 | grep -E 'not registered|chassis .* not found'
   ```

3. On the node:

   ```bash
   ss -lnt | grep -E '10665|6641|6642' || true
   iptables -S | grep -E '10665|6081|6642' || true
   find /etc -name '*.old' -newer /etc/hostname 2>/dev/null | head
   dmesg -T | grep -i neighbour | tail
   kubectl -n kube-system exec <ovs-ovn-pod-on-this-node> -- pgrep -a ovn-controller
   ```

Read the result literally:

- Probe timeouts on `10665` with no programming error in the CNI log: Cause 1.
- `no route to host` after a reboot and a rules file ending in `.old`: Cause 2.
- `neighbor table overflow` in the kernel log, even if the CNI log only says the gateway init failed: Cause 3.
- `ovn-controller` missing while `ovsdb-server` and `ovs-vswitchd` run, invalid data in the local database, or a crash loop with `kube-ovn-daemon.sock` that a Pod restart did not clear: Cause 4.
- `chassis ... not registered` in `kube-ovn-controller`, `network not ready after <n> ping to gateway` on all workers, and `6642` timing out from them: Cause 5.
- `resolve MAC address ... timeout` or `network not ready after <n> ping to gateway` on one node only, with `6642` open and no neighbor overflow: see the one-node article in the Related articles.
- A NIC name that no longer exists, a wrong clock or a re-added node: see the NIC rename article. A tunnel that never forms or a node that works only after `ethtool -K <nic> tx off`: see the Geneve article.
