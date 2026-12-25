---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.18"
  - "4.3"
---

# All masters NotReady: cluster VIP not forwarding 6443, or kubelet and runtime not started after a reboot on ACP

Related articles: [Cluster VIP unreachable during installation or cluster add: VIP not bound, F5 port 11443 or external LB on ACP](Cluster_VIP_unreachable_during_installation_or_cluster_add_VIP_not_bound_F5_port_11443_or_external_LB_on_ACP.md), [Node NotReady caused by network, storage or host-level faults on ACP](Node_NotReady_caused_by_network_storage_or_host_level_faults_on_ACP.md).

## Issue

On a running cluster:

- All master nodes turn `NotReady`, sometimes in two clusters at once, while platform components look normal; access from the cluster through the load balancer to a backend repository is down.
- A business cluster shows as abnormal, and its cluster resource on the global cluster has `NodeNotReady`, `ComponentNotHealthy` and `NotAccessible` set to `True` with `Get "https://<VIP>:6443/version?timeout=30s": net/http: request canceled while waiting for connection (Client.Timeout exceeded while awaiting headers)`.
- A pipeline step fails with `couldn't get current server API group list ... dial tcp <vip>:443: i/o timeout` and `TLS handshake timeout`.
- Nodes turn `NotReady` right after load balancer settings were changed, and kubelet logs `dial tcp <VIP>:6443: connect: connection refused`.
- Some nodes go `NotReady` for a while and recover by themselves, and etcd logs `leader changed`.
- On a newly deployed platform, refreshing the console now and then redirects to the login page, and `kubectl get cls` shows `global` failed with errors connecting to `6443`.
- After a kernel upgrade and a reboot, the master nodes of the global cluster do not become ready.

## Root Cause

### Cause 1: the VIP-to-6443 path is broken

Kubelets and platform components reach the API server through the VIP on `6443`. When that path is down, every master turns `NotReady`. The VIP is either an F5 whose load balancing failed, or a software load balancer built from keepalived and HAProxy that stopped forwarding. Milder forms: intermittent kubelet errors on a master while `curl` to a node's `6443` works and the VIP does not; a pipeline timing out on the VIP's `443` that recovered after HAProxy and keepalived were restarted; or the management cluster turning abnormal while workload clusters stay normal, with the internal platform address answering on `443` and the public VIP hanging on `6443` and `443`.

### Cause 2: the cluster VIP was entered into a MetalLB address pool

An external address pool (`IPAddressPool`) was created with the platform-built cluster VIP as its address, and a load balancer was configured on it. The nodes then treat the VIP as a local LoadBalancer address (with kube-proxy in IPVS mode it is added to `kube-ipvs0`) instead of sending it to the API server. kubelet logs `"Error updating node status, will retry" err="error getting node ... dial tcp <VIP>:6443: connect: connection refused"`, and `telnet <VIP> 6443` from a master ends with `Connection closed by foreign host`.

### Cause 3: keepalived multicast fails on the VIP hosts and the VIP loses packets, with slow etcd disks

etcd logs repeated `leader changed`, many `apply request took too long` warnings (several hundred milliseconds to about 2.6 s against an expected 100 ms), `leader failed to send out heartbeat on time; took too long, leader is overloaded likely from slow disk` and `waiting for ReadIndex response took too long, retrying`. Ping from a master to the VIP loses about 9% of packets. Two faults contribute: keepalived multicast (VRRP) between the two hosts that hold the VIP malfunctions after a switch replacement, and the IaaS VM storage is saturated (`dd` with direct I/O measured about 4 MB/s read and 8 MB/s write).

### Cause 4: the F5 pool for the VIP includes worker nodes

On a newly deployed 3.18.1 platform, `kube-apiserver` is `Running` on every master, and repeated `curl -k https://<VIP>:6443` mostly returns the API server's `403` (`forbidden: User "system:anonymous" cannot get path "/"`) while some attempts fail with `curl: (7) Failed to connect to <VIP> port 6443: Connection refused`. The F5 pools for `6443`, `11780`, `11443` and `443` contained the masters and the worker nodes. Workers do not run kube-apiserver, so every connection sent to a worker was refused; the `global` cluster was intermittently unreachable, which broke the OIDC login flow.

### Cause 5: kubelet and the container runtime did not start after a kernel upgrade and reboot

After the kernel was upgraded and the masters were rebooted, the `kubelet`, `docker` and `cri-docker` services did not come up at boot, so the nodes stayed not ready. The VIP is not involved: the node itself has no running kubelet.

## Resolution

### Cause 1: the VIP-to-6443 path is broken

For an F5 VIP, have the network team restore the load balancing for `6443`; the nodes return to `Ready` once kubelets reach the API server. There is no supported procedure for repointing nodes from the VIP to a master address during the outage.

For a keepalived plus HAProxy VIP, restart both on the VIP hosts, the way they run there (systemd units or containers).

> **Warning:** Restarting keepalived can move the VIP to another host, and restarting HAProxy drops the connections it proxies, including API calls in flight. Run it on one VIP host at a time, when the masters are already `NotReady` through this path or in a window. If the VIP does not come back, check `ip addr` on each VIP host and the keepalived log before restarting again.

```bash
systemctl restart keepalived haproxy
systemctl status keepalived haproxy --no-pager
```

When they run as containers, restart the containers with the host's runtime (for example `nerdctl -n k8s.io restart <container>`).

### Cause 2: the cluster VIP was entered into a MetalLB address pool

Delete the address pool that contains the cluster VIP (and the load balancer configured on it), stop the `speaker` and `kube-proxy` containers on each affected node so that they restart without the address, and remove the VIP from `kube-ipvs0`.

> **Warning:** Act only when the cluster VIP is confirmed in an `IPAddressPool` and kubelet logs `connection refused` to `<VIP>:6443`. Remove the address only from `kube-ipvs0`, never from the interface where `alive` or keepalived legitimately holds it, or the API VIP goes down for the whole cluster. Save the pool YAML first; re-applying it would break the cluster again. Stopping the containers is safe to repeat; kubelet restarts them.

```bash
kubectl -n metallb-system get ipaddresspool -o yaml | grep -n '<VIP>'
kubectl -n metallb-system get ipaddresspool <pool-name> -o yaml > /tmp/<pool-name>.yaml
kubectl -n metallb-system delete ipaddresspool <pool-name>
crictl ps | grep -E 'speaker|kube-proxy'
crictl stop <speaker-container-id> <kube-proxy-container-id>
ip -br addr | grep '<VIP>'
ip addr del <VIP>/32 dev kube-ipvs0
```

### Cause 3: keepalived multicast fails on the VIP hosts and the VIP loses packets, with slow etcd disks

Fix both:

- Repair keepalived multicast on the VIP hosts with the network team: VRRP advertisements must pass between them on the network that carries the VIP. The loss stops once multicast works.
- Relieve the saturated VM storage (for example by migrating VMs on the IaaS side). etcd leader changes continue until the storage is relieved.

### Cause 4: the F5 pool for the VIP includes worker nodes

Have the F5 owner remove the worker nodes from the pools of the platform VIP, so that `6443`, `11780`, `11443` and `443` forward only to the global masters. Then confirm that no attempt is refused:

```bash
for i in $(seq 1 30); do curl -sk -o /dev/null -w '%{http_code}\n' --max-time 3 https://192.0.2.10:6443/ || echo refused; done | sort | uniq -c
```

Every attempt should return the API server's answer (`403`). Any `000`/`refused` means a member that does not run kube-apiserver is still in the pool.

### Cause 5: kubelet and the container runtime did not start after a kernel upgrade and reboot

Start the services on each master, runtime first, and enable them so that they start at the next boot:

```bash
systemctl start docker cri-docker
systemctl start kubelet
systemctl is-enabled docker cri-docker kubelet
systemctl enable docker cri-docker kubelet
kubectl get nodes
```

On a containerd node the runtime unit is `containerd` instead of `docker` and `cri-docker`. If a service fails to start, read `journalctl -u <service> -b` before anything else; a runtime that changed version after a reboot is covered in [Container runtime conflicts on ACP nodes: Docker, podman, docker-runc and overwritten runtime binaries](Container_runtime_conflicts_on_ACP_nodes_Docker_podman_docker-runc_and_overwritten_runtime_binaries.md).

## Diagnostic Steps

1. On a NotReady master, check kubelet first, then the path to the API server:

   ```bash
   systemctl is-active kubelet docker cri-docker containerd
   journalctl -u kubelet --since '-15 min' | grep -iE '6443|timeout|connection refused' | tail
   nc -vz -w 3 192.0.2.10 6443
   curl -k --max-time 5 https://192.0.2.10:6443/healthz
   curl -k --max-time 5 https://<master-node-ip>:6443/healthz
   ```

   - kubelet or the runtime inactive after a reboot: Cause 5.
   - The master IP answers and the VIP does not: Cause 1 (also check `systemctl is-active keepalived haproxy` on the VIP hosts).

2. The VIP in an address pool, and VIP packet loss:

   ```bash
   kubectl -n metallb-system get ipaddresspool -o yaml | grep -n -A3 addresses
   ping -c 100 -i 0.2 192.0.2.10 | tail -n 3
   tcpdump -nn -i <vip-interface> vrrp
   kubectl -n kube-system logs etcd-<node> --since=1h | grep -cE 'leader changed|apply request took too long|failed to send out heartbeat on time'
   ```

   The VIP listed in a pool: Cause 2. Loss to the VIP with missing or one-sided VRRP packets, and etcd slow-disk warnings: Cause 3. To measure the disk, run in a scratch directory on the etcd disk and remove the 80 MB test file afterwards:

   ```bash
   dd if=/dev/zero of=test bs=8k count=10000 oflag=direct
   dd if=test of=/dev/null bs=8k count=10000 iflag=direct
   rm -f test
   ```

3. Intermittent refusals on the VIP while kube-apiserver runs on every master: run the loop from Cause 4 and compare the F5 pool members with `kubectl get nodes -l node-role.kubernetes.io/control-plane`.
