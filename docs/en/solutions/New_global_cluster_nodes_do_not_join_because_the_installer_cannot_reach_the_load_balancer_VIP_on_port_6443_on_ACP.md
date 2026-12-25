---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# New global cluster nodes do not join because the installer cannot reach the load balancer VIP on port 6443 on ACP

## Issue

A `global` cluster is deployed with an external layer-4 load balancer (for example a cloud load balancer) in front of the control-plane nodes, and the cluster address is the load balancer VIP. During the deployment the new nodes are created but do not join the cluster, and the installation page shows no error. The deployment logs report that connections to port `6443` fail.

Inside the bootstrap cluster (minialauda) every Pod is `Running`, including `capi-controller-manager`, `cluster-api-provider-alauda-*`, `kube-apiserver-minialauda-control-plane` and `etcd-minialauda-control-plane`.

From the deployer Pod in minialauda, a control-plane node answers on `6443`, but the VIP does not:

```text
$ curl -kv https://<control-plane-node-ip>:6443
...
< HTTP/2 403
{ ... "message": "forbidden: User \"system:anonymous\" cannot get path \"/\"", ... }

$ curl -kv https://<api-domain>:6443
*   Trying <vip>:6443...
(no further output)
```

## Root Cause

### Cause 1: traffic from the installer node to the load balancer VIP never reaches the load balancer

The installer node is also one of the control-plane nodes behind the load balancer. Its connections to `<vip>:6443` leave the node as TCP `SYN` packets, are retransmitted, and are never answered; a capture on the load balancer side shows that the packets do not arrive. The control-plane node itself answers on `6443`, so the apiserver is healthy and only the path through the VIP is broken. The deployment uses the VIP as the cluster address, so the new nodes can never complete their join.

Why the packets do not reach the load balancer depends on the load balancer and its network, and the exact mechanism has not been determined. One configuration difference to check is the availability-zone type: an internal load balancer of the multi-zone type (primary and standby zone) can show this while a single-zone instance of the same type and specification, used the same way, works.

A rule on the host that redirects the VIP is not enough: the deployment traffic is sent from inside the minialauda container, so the redirect has to be in that container.

## Resolution

### Cause 1: traffic from the installer node to the load balancer VIP never reaches the load balancer

There are two ways out. Use either one.

1. **Fix the load balancer path.** Compare the failing load balancer with one that is reachable from its own backends: listener type (layer 4, TCP `6443`), backend set, health checks and the availability-zone type. Change the load balancer so that a control-plane node reaches `<vip>:6443` (Diagnostic Steps 2), or create a new one that does, and continue the deployment.

2. **Send the minialauda traffic for the VIP straight to a control-plane node.** Inside the minialauda container, add a DNAT rule that rewrites `<vip>:6443` to `<control-plane-node-ip>:6443`:

   > **Warning:** The rule bypasses the load balancer for traffic from minialauda only: all of it goes to the one control-plane node named in the rule, so the deployment depends on that node until the rule is removed. Add it only when Diagnostic Steps 2 shows that the node answers on `6443` and the VIP does not. To roll back, delete the rule with the same arguments and `-D` instead of `-I`.

   ```bash
   sudo nerdctl exec minialauda-control-plane \
     iptables -t nat -I OUTPUT -p tcp -d <vip> --dport 6443 -j DNAT --to-destination <control-plane-node-ip>:6443
   sudo nerdctl exec minialauda-control-plane iptables -t nat -L OUTPUT -n --line-numbers
   ```

   Rollback:

   ```bash
   sudo nerdctl exec minialauda-control-plane \
     iptables -t nat -D OUTPUT -p tcp -d <vip> --dport 6443 -j DNAT --to-destination <control-plane-node-ip>:6443
   ```

   After the rule is in place, the deployer Pod reaches the cluster address and the nodes join. A rule in the container's network namespace is lost if the minialauda container is recreated; add it again in that case.

3. Once the `global` cluster is running, make sure that the load balancer itself is reachable from the cluster nodes and from the clients that use the VIP, because the rule in step 2 only covers minialauda.

## Diagnostic Steps

1. Check the bootstrap cluster:

   ```bash
   sudo nerdctl exec minialauda-control-plane kubectl --kubeconfig /etc/kubernetes/admin.conf get pods -A -o wide
   ```

   Expected for this cause: all Pods `Running` and ready. Pods that are not running point at a different fault; see [Global cluster deployment stalls with cluster-api-provider-alauda in Init or image-loader DNS timeouts on ACP](Global_cluster_deployment_stalls_with_cluster-api-provider-alauda_in_Init_or_image-loader_DNS_timeouts_on_ACP.md).

2. From the deployer Pod in minialauda, compare a control-plane node with the VIP:

   ```bash
   sudo nerdctl exec minialauda-control-plane kubectl --kubeconfig /etc/kubernetes/admin.conf get pods -A | grep cluster-api-provider-alauda
   sudo nerdctl exec minialauda-control-plane kubectl --kubeconfig /etc/kubernetes/admin.conf -n <namespace> exec <deployer-pod> -- \
     curl -kv --connect-timeout 5 https://<control-plane-node-ip>:6443
   sudo nerdctl exec minialauda-control-plane kubectl --kubeconfig /etc/kubernetes/admin.conf -n <namespace> exec <deployer-pod> -- \
     curl -kv --connect-timeout 5 https://<vip>:6443
   ```

   Expected for this cause: the node returns `HTTP/2 403` for `system:anonymous` (the apiserver answers), and the VIP stops at `Trying <vip>:6443...` and times out. If the VIP also returns `403`, the load balancer path works and this cause does not apply.

3. Capture on the installer node while repeating the VIP test:

   ```bash
   tcpdump -nni any host <vip> and tcp port 6443
   ```

   Expected for this cause: outgoing `SYN` packets and `SYN` retransmissions, no `SYN-ACK`. If the load balancer offers a capture or flow log, it shows no packets from the node.
