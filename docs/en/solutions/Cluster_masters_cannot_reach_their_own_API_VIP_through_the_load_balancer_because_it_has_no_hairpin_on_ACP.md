---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.1"
  - "4.2"
  - "4.3"
  - "4.4"
---

# Cluster masters cannot reach their own API VIP through the load balancer because it has no hairpin on ACP

## Issue

Cluster creation, or a new node of the global cluster, stops although the API server on the masters is running and answers on the node's own address. The VIP works from a laptop, but the masters cannot use it. Typical text:

- `curl -k https://<node-ip>:6443` from a master returns `403` `forbidden: User "system:anonymous" cannot get path "/"`, while `curl -k https://<vip>:6443` from the same master gets no response.
- `EnsureInitOrJoin 失败` (EnsureInitOrJoin failed).
- `EnsurePostJoin` `FailedInit` with `could not bootstrap the admin user in file admin.conf: unable to create ClusterRoleBinding: Post "https://<vip>:6443/apis/rbac.authorization.k8s.io/v1/clusterrolebindings?timeout=10s": context deadline exceeded`.
- `EnsurePostJoin` failing with `Client.Timeout exceeded while awaiting headers` on `https://<vip>:6443/api/v1/nodes/<node>`.

Many hardware and cloud load balancers do not forward traffic from a backend back to that same backend through the VIP: source-in source-out, or hairpin, is not supported. kubeadm and the platform components on the masters call the API through the VIP, so they fail while every other client works. The VIP must expose at least ports 6443 and 11443, and for a workload cluster global must also reach 6443 and 11780 on its control plane; each of these ports through the VIP is affected the same way.

Related articles:

- "Cluster creation fails on the API VIP or the load balancer on ACP" covers a VIP that no client can reach, load-balancer health checks and listeners, and firewalls between global and the VIP.
- "New global cluster nodes do not join because the installer cannot reach the load balancer VIP on port 6443 on ACP" covers the bootstrap cluster on the installer node that cannot reach the VIP.

## Root Cause

### Cause 1: the master can open the VIP but still cannot obtain kubeconfig (no source-in source-out)

Telnet from a control-plane node to `<vip>:6443` succeeds, firewalls are open, and creation still fails while the node tries to fetch kubeconfig through the VIP, because the load balancer does not support hairpin. The same limitation shows up as:

- kubeadm stopping in `mark-control-plane` with `could not bootstrap the admin user in file admin.conf: unable to create ClusterRoleBinding: client rate limiter Wait returned an error: context deadline exceeded`, or with the `Post "https://<vip>:6443/apis/rbac.authorization.k8s.io/v1/clusterrolebindings?timeout=10s": context deadline exceeded` text. `EnsureCerts`, `EnsureContainerRuntime`, `EnsureControlPlaneFile`, `EnsureInitOrJoin`, `EnsureInternalHa`, `EnsureKubeNode`, `EnsureKubeconfig`, and `EnsurePrepareNode` succeed, and `ControlPlaneInitialized`, `ControlPlaneReady`, and `InfrastructureReady` stay in processing.
- On ACP 4.3.1 behind a cloud load balancer, adding a node on the global deployment page (port 8080) fails because the first global master cannot reach port 11443 through the VIP. After the node is added, the Kubernetes installation stalls with `Unknown-Context get clsm[global] error[clustermodules.cluster.alauda.io "global" not found]`, and `kubectl get upmachine -A` on the bootstrap control plane shows the master machine in phase `Initializing` for a long time and the worker machines with no phase.

The kubeadm `client rate limiter` text is not specific to hairpin; any slow or blocked path to the API produces it. It means the local client gave up waiting for the API, not that kube-apiserver needs more QPS.

### Cause 2: EnsureInitOrJoin fails because the masters cannot use the VIP for 6443 and 11780

Creating a workload cluster stops with `EnsureInitOrJoin 失败` (EnsureInitOrJoin failed). On a master, `curl -k https://<node-ip>:6443` against the node's own address returns the API server's `403`, and the same request against `<vip>:6443` returns nothing: the VIP does not forward traffic that comes from the masters. Port 11780 through the VIP is affected the same way.

## Resolution

### Cause 1: the master can open the VIP but still cannot obtain kubeconfig (no source-in source-out)

1. Confirm from a control-plane node, not only from a laptop on the client network:

   ```bash
   curl -k --max-time 5 https://<vip>:6443/healthz
   curl -k --max-time 5 https://<this-node-ip>:6443/healthz
   ```

   `ok` from the VIP means the hairpin path works. A TCP connect that never returns HTTP headers through the VIP, while the node's own address answers, is this cause.

2. Change the load balancer so that a control-plane node can connect to the VIP and receive the reply when the selected backend is itself (source-in source-out, or hairpin NAT). Then create the cluster again.
3. When the load balancer cannot do hairpin, add a local NAT rule on the control-plane node that sends that node's own traffic for the failing VIP port to itself. For 11443:

   > **Warning:** The rule bypasses the load balancer for traffic that the node itself sends to `<vip>:11443`, so that node no longer fails over to another backend on that port. Add it only on control-plane nodes behind a load balancer that is confirmed unable to hairpin, and only for the port that fails. Rules added with `iptables` are lost at reboot unless saved; check that the rule is still present while the installation runs. Rollback: the same command with `-D` instead of `-I`.

   ```bash
   sudo iptables -t nat -I OUTPUT -p tcp -d <vip> --dport 11443 -j DNAT --to-destination <this-node-ip>:11443
   sudo iptables -t nat -S OUTPUT | grep 11443
   curl -k --max-time 5 -o /dev/null -w '%{http_code}\n' https://<vip>:11443/v2/
   ```

4. When `mark-control-plane` or `EnsurePostJoin` times out on `<vip>:6443` during creation, add the 6443 rule on the first master only, pointing at its own address.

   > **Warning:** Only when `mark-control-plane` or `EnsurePostJoin` times out on `<vip>:6443` and `curl -k https://<master1-ip>:6443` from master1 answers while the VIP does not. Apply it on master1 only. Adding the same rule on the other masters breaks their join, because on a master whose kube-apiserver is not running yet the rule keeps VIP traffic local to a port with nothing behind it. The rule bypasses the load balancer for master1's own API traffic, and it is lost at reboot. Rollback: the same command with `-D` instead of `-I`.

   ```bash
   # on master1 only
   sudo iptables -t nat -I OUTPUT -p tcp -d <vip> --dport 6443 -j DNAT --to-destination <master1-ip>:6443
   sudo iptables -t nat -S OUTPUT | grep 6443
   curl -k --max-time 5 https://<vip>:6443/healthz
   ```

5. If `EnsurePostJoin` then fails with `failed to create cluster accessor ... Client.Timeout exceeded` on `<vip>:6443`, test the VIP from a global node. A failure there is a network policy between global and the VIP, not hairpin; see Cause 3 of "Cluster creation fails on the API VIP or the load balancer on ACP".

If the first creation used the wrong cluster address (for example a self-built VIP instead of the load balancer), delete the cluster from the web console, wait until the deletion has finished, run the node cleanup script on every node, run the node initialization script again, and then create the cluster with the correct address.

### Cause 2: EnsureInitOrJoin fails because the masters cannot use the VIP for 6443 and 11780

1. Confirm the split from a master: its own address answers and the VIP does not.

   ```bash
   curl -k --max-time 5 https://<this-node-ip>:6443/
   curl -k --max-time 5 https://<vip>:6443/
   curl -k --max-time 5 https://127.0.0.1:6443/
   ```

2. Ask the load-balancer owner to enable hairpin first.
3. Otherwise add two NAT rules on each master of the workload cluster, sending the node's own traffic for the VIP to its local ports. The installation then goes past `EnsureInitOrJoin`.

   > **Warning:** Only when the curl to the node's own address returns `403` or `ok` and the curl to the VIP gets no answer. Add the rules on a master only when its own kube-apiserver answers on `127.0.0.1:6443`; on a master that is still joining, the same redirect sends its discovery request to a port with nothing behind it and the join fails. The rules bypass the load balancer for that node's own traffic on 6443 and 11780. Rollback: the same commands with `-D` instead of `-A`.

   ```bash
   sudo iptables -t nat -A OUTPUT -p tcp -d <vip> --dport 6443 -j DNAT --to-destination 127.0.0.1:6443
   sudo iptables -t nat -A OUTPUT -p tcp -d <vip> --dport 11780 -j DNAT --to-destination 127.0.0.1:11780
   sudo iptables -t nat -S OUTPUT | grep -E '6443|11780'
   curl -k --max-time 5 https://<vip>:6443/healthz
   ```

4. The rules do not survive a reboot. Add them to the host's boot-time configuration with the mechanism your site already uses for persistent iptables rules (a saved rule set, or a boot script such as `rc.local` where it is enabled), and remove them once the load balancer supports hairpin.

## Diagnostic Steps

Run the same two requests from the place that fails, and compare:

```bash
curl -k --max-time 5 https://<master-ip>:6443/
curl -k --max-time 5 https://<vip>:6443/
```

- From a master: own address answers, VIP does not, and the failure is kubeconfig, `mark-control-plane`, `EnsurePostJoin`, or 11443 on the global deployment page: Cause 1.
- From a master: own address answers, VIP does not, and the failure is `EnsureInitOrJoin` with 6443 and 11780: Cause 2.
- From the installer's bootstrap Pod: the master answers and the VIP hangs at `Trying`: see "New global cluster nodes do not join because the installer cannot reach the load balancer VIP on port 6443 on ACP".
- From global: the VIP times out while the masters reach it: not hairpin; see Cause 3 of "Cluster creation fails on the API VIP or the load balancer on ACP".
- From every client: `connection refused`: see Cause 1 of that article.

List the rules already present on every master before adding one:

```bash
sudo iptables -t nat -S OUTPUT | grep -E '6443|11443|11780'
```

A `REDIRECT` or `DNAT` for the VIP on a master whose API server is not yet running breaks that master's join.
