---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.18"
  - "4.3"
---

# Cluster VIP unreachable during installation or cluster add: VIP not bound, F5 port 11443 or external LB on ACP

Related articles: [All masters NotReady: cluster VIP not forwarding 6443, or kubelet and runtime not started after a reboot on ACP](All_masters_NotReady_cluster_VIP_not_forwarding_6443_or_kubelet_and_runtime_not_started_after_a_reboot_on_ACP.md), [New global cluster nodes do not join because the installer cannot reach the load balancer VIP on port 6443 on ACP](New_global_cluster_nodes_do_not_join_because_the_installer_cannot_reach_the_load_balancer_VIP_on_port_6443_on_ACP.md).

## Issue

A platform deployment, a cluster addition or first access fails because the cluster VIP does not carry `6443` (API server) or `11443` (platform and image registry) to the masters:

- A new platform deployment hangs, and the installer logs show image pulls through the VIP failing over and over.
- Adding a business cluster fails with a VIP access error.
- Adding nodes to a new global cluster says it cannot connect to `11443`, although the F5 looks healthy; after the launcher check is skipped, Kubernetes creation fails anyway.
- The deployment says that the first global master cannot access the self-built VIP on `11443`.
- The platform cannot be reached through the address of a highly available load balancer.

The VIP can be a self-built VIP, keepalived plus HAProxy, or an external load balancer such as an F5. The application ALB is not involved unless its access address is the one that fails.

## Root Cause

### Cause 1: the self-built VIP is not bound on the first global node during installation

During a new ACP 4.3 deployment with a self-built VIP, the installer components (`cpaas-install`, `cluster-api-provider-alauda-manager`, `cluster-transformer`, running inside the installer's bootstrap container) keep pulling images through the VIP and fail. The VIP is not configured on any interface of the first global node; the node's interface was a bond VLAN interface (shown as `<bond>.<vlan>@<bond>`), and the VIP had not been brought up on it.

### Cause 2: a hand-bound VIP on a business cluster master is not reachable from the same subnet

The business cluster has no `alive` Pod and no separate keepalived. The VIP was bound by hand on the master's primary interface, yet other nodes in the same subnet cannot ping it, so `cluster-api-provider-alauda-manager` on the global cluster cannot reach the new cluster through it and the deployment fails. Why the network refused the hand-bound address was not determined.

### Cause 3: the F5 VIP does not give the nodes Layer-4 access to 11443

The global cluster runs on physical nodes behind an F5. Adding nodes fails with an inability to connect to `11443`. Skipping the launcher's connectivity check only moves the failure: `11443` exists on the first master, while the second and third masters cannot pull images. The F5 virtual server did not provide the Layer-4 connectivity the cluster nodes need to reach `11443`.

### Cause 4: the self-built VIP switch was not turned on in the deployment configuration

The cluster was planned with a self-built VIP, but the self-built VIP switch was not enabled in the deployment configuration, so nothing brought the VIP up and `11443` on it was unreachable from the first global master.

### Cause 5: nothing forwards the external high-availability address to the nodes

The access address is the virtual address of an external high-availability load balancer, not a cluster node address. The platform deployment does not create forwarding from that address to the backend nodes, and it had not been configured. When the address belongs to a host-network ALB in high-availability mode, the ALB runs only on the nodes that carry its node label (for example `alive-alb=true`), and only those nodes are valid backends.

## Resolution

### Cause 1: the self-built VIP is not bound on the first global node during installation

Bind the VIP to the interface that carries the node address, then let the installer continue.

> **Warning:** If another host already holds the address, binding it here causes an IP conflict that can cut that host off. The address does not survive a reboot and does not move if this node fails. Precondition: `arping -D -I <interface> -c 3 <vip>` gets no reply and the VIP is in the node subnet. Roll back with `ip addr del <vip>/32 dev <interface>`.

```bash
ip -br addr show
arping -D -I <interface> -c 3 192.0.2.10
ip addr add 192.0.2.10/32 dev <interface>
ip addr show dev <interface> | grep 192.0.2.10
```

For a VLAN interface shown as `<name>@<parent>`, pass the part before `@`. Image pulls and the deployment continue after the bind. Make the VIP persistent with what keeps it up on this site (keepalived or the network configuration) before the installation finishes.

### Cause 2: a hand-bound VIP on a business cluster master is not reachable from the same subnet

Use an external load balancer that forwards `6443` (and the other cluster ports the deployment form asks for) to the masters, and add the business cluster again with that address. Remove the hand-bound address from the master afterwards so that two owners do not answer for it.

> **Warning:** Adding the cluster again repeats the cluster deployment; clean up the failed attempt as the add-cluster workflow requires, and test the external load balancer from every master and from the global cluster first. Removing the hand-bound VIP is reversible with `ip addr add`.

```bash
ip addr del 192.0.2.20/32 dev <interface>
```

### Cause 3: the F5 VIP does not give the nodes Layer-4 access to 11443

Fix the F5 virtual server, not the launcher check. The VIP must give TCP reachability for the platform ports the launcher checks, including `11443`, from every cluster node to the masters that serve them; `6443` goes through the same VIP once the cluster exists. Re-run the connectivity test from each master before restarting the installation, and do not skip the launcher check once it passes.

```bash
nc -vz -w 3 192.0.2.10 11443
nc -vz -w 3 192.0.2.10 6443
```

### Cause 4: the self-built VIP switch was not turned on in the deployment configuration

Confirm from the master that the VIP does not answer, enable the self-built VIP switch in the deployment configuration, and retry the step.

```bash
curl -k --max-time 5 https://192.0.2.10:11443/ -o /dev/null -w '%{http_code}\n'
```

### Cause 5: nothing forwards the external high-availability address to the nodes

The owner of that load balancer has to create the forwarding from the virtual address to the backend nodes for the platform ports (for example `443`, `6443`, `11443`). When the address is an ALB access address, the backends are only the nodes that run that ALB:

```bash
kubectl get node --show-labels | grep alive
kubectl get pods -n cpaas-system -o wide | grep <alb-name>
```

`kubectl get node --show-labels alive` treats `alive` as a node name and returns `nodes "alive" not found`; filter with `grep`. Test each port against the node IPs first, then against the virtual address.

## Diagnostic Steps

1. From each master and from a worker, test the VIP ports and compare with a master's node IP:

   ```bash
   nc -vz -w 3 192.0.2.10 6443
   nc -vz -w 3 192.0.2.10 11443
   curl -k --max-time 5 https://192.0.2.10:6443/healthz
   curl -k --max-time 5 https://<master-node-ip>:6443/healthz
   ```

   The node IP answering and the VIP not answering puts the fault on the VIP. `11443` failing only from some masters: Cause 3.

2. Is the VIP held anywhere, and does the neighbor see it?

   ```bash
   ip -br addr | grep 192.0.2.10
   arping -I <interface> -c 3 192.0.2.10
   kubectl get pods -n kube-system | grep alive
   ```

   No address on the first global node during installation: Cause 1, or Cause 4 if the self-built VIP switch is off. A hand-bound address that neighbors cannot ping, with no `alive` Pod: Cause 2.

3. Installer and global-side logs:

   ```bash
   kubectl get pods -A | grep -E 'cpaas-install|cluster-api-provider-alauda|cluster-transformer'
   kubectl -n <namespace> logs <pod-name> --tail=100 | grep -iE 'pull|vip|11443|6443|timeout'
   ```

4. An access address outside the cluster that answers on no port while the ALB nodes answer directly: Cause 5.
