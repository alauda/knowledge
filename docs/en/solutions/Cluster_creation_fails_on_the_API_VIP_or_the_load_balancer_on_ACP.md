---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.18"
  - "4.1"
  - "4.2"
  - "4.3"
  - "4.4"
---

# Cluster creation fails on the API VIP or the load balancer on ACP

## Issue

Creating a global or business cluster hangs or loops on the same error, and the error names the cluster address on port 6443. Typical text on the global cluster or in the installer:

- `dial tcp <vip>:6443: connect: connection refused` at the availability check.
- `EnsureMaster` failing with `Timeout when waiting for kube-apiserver-healthcheck-port (default: 6443)`.
- `6443端口不通` (port 6443 unreachable).
- `EnsurePostJoin` `FailedInit` with `Client.Timeout exceeded while awaiting headers` or `net/http: TLS handshake timeout` on `https://<vip>:6443/api/v1/nodes/<node>`.
- `validator_tmp mock get -u 'https://<lb-address>:6443'` exiting without status.
- `远程命令执行异常中断，导致节点加入集群失败` (remote command execution was interrupted, so the node failed to join the cluster) at `EnsureJoin`, or `'wait: remote command exited without exit status or exit signal'` after a `kubeadm join phase preflight` command.
- `访问Master端口：<node> 不能访问 <lb>:6443, 原因(1): Error: Get "https://<lb>:6443": EOF` (master port check: the node cannot access `<lb>:6443`) at a node health check, although `curl` to `<lb>:6443` works from global and from the node.

The control-plane nodes themselves are usually fine. The fault is the path to the VIP: an external load balancer that does not forward or health-checks the wrong thing, a firewall or iptables rule between the nodes, global, and the new VIP, or a VIP address that cannot be served.

Related articles:

- "Cluster masters cannot reach their own API VIP through the load balancer because it has no hairpin on ACP" covers masters whose own address answers while the VIP does not (`mark-control-plane` `could not bootstrap the admin user`, `EnsureInitOrJoin` with the VIP silent from the masters).
- "Cluster creation fails before the nodes join: setup script, SSH key, validator copy, NIC check, or CPU architecture on ACP" covers node-level problems that are not about the VIP.

## Root Cause

### Cause 1: dial tcp <vip>:6443: connect: connection refused

Global's availability check dials the cluster VIP on TCP 6443 and the kernel answers with connection refused. Nothing is accepting on that VIP yet, or the load balancer is not forwarding to the planned control-plane nodes. The same text is shown when `ss -lntp | grep 6443` on those nodes is empty. Variants:

- The creation workflow keeps looping on one error: `curl -k https://<master-ip>:6443` from the same client answers, while `curl -k https://<vip>:6443` fails. The forwarding configuration of the VIP on the load balancer is wrong.
- The machine addresses are in the `172.17.x.x` range, which the installer's own default container network also uses (the installer has already failed with an overlap error in the same environment). Global cannot reach the cluster API on those addresses.

### Cause 2: EnsureMaster: Timeout when waiting for kube-apiserver-healthcheck-port (default: 6443)

The creation pipeline passes its earlier steps (container runtime, etcd join, node preparation) and then fails `EnsureMaster` after about 60 attempts. The external load-balancer VIP has a backend health check that is configured incorrectly, so the VIP does not forward to the first master while kube-apiserver is coming up. The same family of load-balancer settings produces:

- `6443端口不通` (port 6443 unreachable) on ACP 4.1, with a VIP health check interval of 5 seconds: after the platform's `nc` listener opens 6443, the VIP has not yet marked the backend up when the platform probes.
- The master port check failing with `failed running '/usr/local/bin/validator_tmp mock get -u 'https://<lb-address>:6443'' on root@<master>:22: 'wait: remote command exited without exit status or exit signal'`, because behind a hardware load balancer 6443 is not yet serving when the check runs.
- On ACP 4.2.4, the Kubernetes installation step cannot pull from the image address, also after the containerd configuration was changed, because the VIP has no layer-4 load balancing and no health check configured.
- The 6443 port check passes only after several retries.

### Cause 3: EnsurePostJoin TLS handshake timeout because global cannot reach the new VIP

`kube-apiserver` on the new control plane is running, but `EnsurePostJoin` fails with `Get "https://<vip>:6443/api/v1/nodes/<node>?timeout=30s": net/http: TLS handshake timeout`, `Client.Timeout exceeded while awaiting headers`, or `request canceled while waiting for connection`. A curl from a global-cluster server to `<vip>:6443` times out: a firewall or network policy between the global cluster and the new cluster's VIP drops the traffic. Variants, all fixed on the network side:

- The business cluster is in a different network zone from global.
- Global master1 loses pings to the new VIP while the new nodes reach it, because the cloud-side allow rule for the VIP on the network interface is missing. The `alive` (keepalived) Pod of the new cluster runs without errors and sends gratuitous ARPs for the VIP.
- A cluster on a different segment from global (ACP 4.2.1): the compute nodes fail the check with `访问Master端口: <node> 不能访问 <vip>:6443, 原因(127): bash: line 1: /usr/local/bin/validator_tmp: No such file or directory`, and `curl` to the VIP on 6443 also fails because the network policy for 6443 is not open.
- The VIP itself cannot reach the master nodes.

### Cause 4: the cluster address was the first node's dummy0 address

On a fresh ACP 4.3.2 bare-metal installation, the installer UI works, but adding control-plane nodes fails with ports 22 and 6443 unreachable, and nothing listens on 6443. The address the deployment uses as the cluster address is the `dummy0` interface address of the initial node, and nothing forwards 6443 on it.

### Cause 5: remote command execution interrupted at EnsureJoin: iptables rules on the masters block node-to-VIP 6443

Creation fails at `EnsureJoin` with `远程命令执行异常中断，导致节点加入集群失败` and status `FailedInit` after every earlier step succeeded; only one node joined:

```text
kubeadm.Join error: exec cmd "/usr/bin/kubeadm join phase preflight --ignore-preflight-errors=ImagePull,Port-10250,... --config=/etc/kubernetes/kubeadm-config.yaml" eror: failed running ... on root@<node>:22: 'wait: remote command exited without exit status or exit signal'
```

The first master is `NotReady`, both `coredns` Pods are `Pending`, and restarting `tke-platform` and recreating gives the same result. Running the preflight command by hand with `--v=5` passes the checks and then repeats:

```text
[discovery] Failed to request cluster-info, will try again: Get "https://<vip>:6443/api/v1/namespaces/kube-public/configmaps/cluster-info?timeout=10s": dial tcp <vip>:6443: connect: connection refused
```

NAT `OUTPUT` `REDIRECT` rules for the VIP were added by hand on all three masters:

```text
iptables -t nat -I OUTPUT -p tcp -d <vip> --dport 6443 -j REDIRECT --to-ports 6443
iptables -t nat -I OUTPUT -p tcp -d <vip> --dport 60080 -j REDIRECT --to-ports 60080
```

Such rules are meant for master1 only. On master2 and master3 they redirect the joining node's own `<vip>:6443` traffic to its local kube-apiserver, which is not running yet, so discovery gets `connection refused`.

### Cause 6: Get "https://<lb>:6443": EOF, or validator_tmp mock get exits without status, because the load balancer works at layer 7

The node health check fails on the master port although `curl` to the load balancer on 6443 succeeds from global and from the node:

- ACP 4.1.1, adding a node: `访问Master端口：<node> 不能访问 <lb>:6443, 原因(1): Error: Get "https://<lb>:6443": EOF`. The load balancer in front of 6443 is a layer-7 load balancer.
- ACP 4.2.1, adding a node during the platform deployment: the virtual server for the VIP uses the HTTPS protocol instead of TCP, and the check fails with `/usr/local/bin/validator_tmp mock get -u 'https://<vip>:6443' ... wait: remote command exited without exit status or exit signal`.

kube-apiserver terminates TLS itself and expects the raw TCP stream; a listener that terminates or inspects HTTPS breaks the check even when a plain `curl` appears to work.

### Cause 7: masters on a VPC VXLAN network and workers on a VLAN passthrough network cannot reach VIP 6443

A cluster with master virtual machines on a VPC VXLAN network and worker physical machines on a VLAN passthrough network can be deployed, provided the network policies that cluster deployment requires are met. When they are not, the deployment fails during node addition with the added nodes unable to connect to VIP 6443.

## Resolution

### Cause 1: dial tcp <vip>:6443: connect: connection refused

1. Prove the path before expecting kube-apiserver to exist. From the global cluster, the VIP must forward to every planned control-plane node. Start a temporary listener on each planned control-plane node:

   > **Warning:** The temporary listener is an unauthenticated HTTP server on port 6443. Start it only on control-plane hosts that do not yet run kube-apiserver, and stop it before the real API server starts; leaving it running makes kube-apiserver fail to bind. Rollback is to stop that process. Do not start it on a node that already serves the API.

   ```bash
   # on each planned control-plane node
   ss -lntp | grep 6443 || true
   python3 -m http.server 6443 --bind 0.0.0.0
   ```

2. From global, run `curl -sv --max-time 3 http://<vip>:6443/` until every control-plane node's server log shows a request. Stop the Python process on all nodes. If the listener is unreachable, fix the load-balancer pool or the firewall before retrying; do not keep recreating the cluster.
3. Add the control-plane nodes again in one UI action. Adding them one by one while the VIP has no listener reproduces connection refused.
4. Once kube-apiserver runs, compare a member with the VIP from the same client:

   ```bash
   curl -k --max-time 5 https://<master-ip>:6443/healthz
   curl -k --max-time 5 https://<vip>:6443/healthz
   ```

   A member that answers while the VIP does not is a load-balancer forwarding problem. Correct the virtual server, pool, or forwarding rule; the creation workflow resumes by itself.

5. If the node addresses fall inside a range the installer uses for its own container networks (`172.17.x.x` to `172.18.x.x`, as listed in the node preprocessing checks), use node IPs that do not overlap.

### Cause 2: EnsureMaster: Timeout when waiting for kube-apiserver-healthcheck-port (default: 6443)

1. While `EnsureMaster` is waiting, compare the local API with the VIP on the first control-plane node:

   ```bash
   ss -lntp | grep 6443 || true
   curl -k --max-time 5 https://127.0.0.1:6443/healthz
   curl -k --max-time 5 https://<vip>:6443/healthz
   ```

   Local `ok` and a VIP timeout point at the load balancer, not the master. If the local check also fails, kube-apiserver is not up; read the kubelet log.

2. Review the health monitor of the load-balancer pool behind the VIP:
   - A health check that never marks the first master up: switch it to a ping (ICMP) monitor; `EnsureMaster` then passes on the next attempt.
   - A long health check interval: shorten it (for example from 5 seconds to 2 seconds); the 6443 check then passes.
   - No layer-4 load balancing on the VIP: configure the VIP as a layer-4 (TCP) load balancer with a health check for every port it carries, then redeploy.
   - A check that passes only after several retries: review the health-check timing with the load-balancer owner, as for the interval case.
3. For `validator_tmp mock get` exiting without status, confirm on the target whether 6443 is serving yet, check iptables on both sides, and retry once it is:

   ```bash
   ss -lntp | grep 6443
   kubectl get pod -A | grep apiserver
   telnet <lb-address> 6443
   sudo iptables -L -n | grep 6443
   ```

### Cause 3: EnsurePostJoin TLS handshake timeout because global cannot reach the new VIP

1. Run the test from a global-cluster node, because that is the side that times out:

   ```bash
   # on a global-cluster node
   curl -k --max-time 5 https://<new-cluster-vip>:6443/healthz
   ping -c 20 <new-cluster-vip>
   traceroute -n <new-cluster-vip>
   # on a new control-plane node
   curl -k --max-time 5 https://127.0.0.1:6443/healthz
   ```

2. Open TCP 6443 from the global cluster to the new cluster's VIP and control-plane nodes (including the cloud-side allow rule for the VIP), then let the workflow retry. Open 6443 and 11443 from the new cluster to the global VIP and global masters in the same change; see Cause 6 of "Node add availability check and preflight failures on ACP" for the port guidance. Once the path works, `kubectl get cls -A` on global shows the new cluster within minutes.
3. If the business cluster sits in a network zone that global cannot reach, manage it from a global cluster in a reachable zone.
4. When the path is open but the link is slow, the node health check can still fail; see Cause 3 of "Node add fails on SSH, sudo, timeouts, or the network path between global and the node on ACP".

### Cause 4: the cluster address was the first node's dummy0 address

Check which interface owns the address entered as the cluster address:

```bash
ip -br addr | grep -E 'dummy|<cluster-address>'
```

If it is a `dummy0` address with no forwarding for 6443, plan a VIP that is not on `dummy0` (an external load balancer or the platform-managed VIP) and restart the installation with the initial node's address and that VIP. The other control-plane nodes then join.

### Cause 5: remote command execution interrupted at EnsureJoin: iptables rules on the masters block node-to-VIP 6443

1. Re-run the command from the error with `--v=5` on the failing node to see which connection it waits on, then list and save the rules on each master:

   ```bash
   curl -k --max-time 5 https://<vip>:6443/healthz
   sudo iptables -S | grep -E '6443|DROP|REJECT'
   sudo iptables -t nat -L OUTPUT -n --line-numbers | grep -E '6443|60080'
   sudo iptables-save > /root/iptables-before-cleanup.txt
   ```

2. Delete the hand-made `REDIRECT` rules on master2 and master3 only, and keep them on master1.

   > **Warning:** Only when the `--v=5` discovery error is `connection refused` on `<vip>:6443` and `iptables -t nat -S OUTPUT` on that master shows the `REDIRECT` for the VIP. The deletion takes effect at once and changes where that host's VIP traffic goes. Do not run it on master1, and do not delete rules created by kube-proxy or the CNI. Rollback: `sudo iptables-restore < /root/iptables-before-cleanup.txt`.

   ```bash
   sudo iptables -t nat -D OUTPUT -p tcp -d <vip> --dport 6443 -j REDIRECT --to-ports 6443
   sudo iptables -t nat -D OUTPUT -p tcp -d <vip> --dport 60080 -j REDIRECT --to-ports 60080
   # on the joining node, discovery must now get past cluster-info
   curl -k --max-time 5 https://<vip>:6443/healthz
   ```

3. Retry the creation; it succeeds once the rules are gone from the joining masters.

### Cause 6: Get "https://<lb>:6443": EOF, or validator_tmp mock get exits without status, because the load balancer works at layer 7

1. Check what the listener presents. Through a layer-4 listener the certificate the client sees is the kube-apiserver serving certificate; a layer-7 listener often presents its own certificate or closes the stream:

   ```bash
   # from the node being added
   echo | openssl s_client -connect <lb>:6443 2>/dev/null | openssl x509 -noout -subject -issuer
   echo | openssl s_client -connect <master-ip>:6443 2>/dev/null | openssl x509 -noout -subject -issuer
   curl -kv --max-time 5 https://<lb>:6443/healthz
   ```

   Different subjects or issuers from the two commands, or an `EOF` on the load-balancer address only, point at a layer-7 listener.

2. Change the listener (virtual server) for 6443 on the load balancer to layer 4 / TCP, with the control-plane nodes as backends, then run the node check again. The check passes and the node is added.

### Cause 7: masters on a VPC VXLAN network and workers on a VLAN passthrough network cannot reach VIP 6443

1. Test the path from the VLAN side and compare it with a master:

   ```bash
   # on a worker on the VLAN network
   curl -k --max-time 5 https://<vip>:6443/healthz
   # on a master on the VPC VXLAN network
   curl -k --max-time 5 https://127.0.0.1:6443/healthz
   ```

2. A master that answers locally while the worker's curl fails places the fault on the path between the two networks and the VIP. Open that path as required by the communication matrix, then add the node again.

## Diagnostic Steps

Separate the 6443 failures by the error text and by where the test runs:

```bash
kubectl get cls <cluster-name> -o yaml | grep -n -E 'Ensure|phase:|reason:|message:'
kubectl get upmachine -A
kubectl get pods -A | grep -E 'alive|cluster-api-provider-alauda'
```

- `connection refused` from every client: nothing is accepting, or the load balancer has no backend: Cause 1.
- A member answers and the VIP does not, from the same client, or `EnsureMaster` health-check timeout: load-balancer forwarding or health check: Causes 1 and 2.
- TCP connects but kubeconfig or `mark-control-plane` times out on a control-plane node, while the node's own address answers: hairpin; see "Cluster masters cannot reach their own API VIP through the load balancer because it has no hairpin on ACP".
- `EnsurePostJoin` timeout and the curl fails only from global: Cause 3.
- The cluster address is on `dummy0`: Cause 4.
- The curl fails only from the new nodes, and `iptables -t nat -S OUTPUT` on master2 or master3 shows a `REDIRECT` for `<vip>`: Cause 5.
- `Get "https://<lb>:6443": EOF` at the master port check, or `validator_tmp mock get` exiting without status while `curl` works, and the listener presents a different certificate: Cause 6.
- Masters on a VPC VXLAN network, workers on a VLAN passthrough network, and the worker's curl to `<vip>:6443` fails: Cause 7.

For a platform-managed VIP, check which node holds the address and whether `alive` is running before suspecting the network.
