---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.0.x
---

# Global cluster deployment stalls with cluster-api-provider-alauda in Init or image-loader DNS timeouts on ACP

## Issue

A new `global` cluster deployment does not finish. The installer created the global nodes, but cluster-api does not come up. On the global cluster:

```bash
kubectl get po -A -o wide | grep -vi running
```

shows `cluster-api-provider-alauda-apiservice-*` Pods in `Init:0/1` and `cluster-api-provider-alauda-manager-*` Pods in `Init:CrashLoopBackOff`. Two different failures produce this state; they can occur one after the other in the same deployment.

- **The `clusters` resource type does not exist.** The `init` container of `cluster-api-provider-alauda-apiservice` repeats:

  ```text
  error: the server doesn't have a resource type "clusters"
  ```

  and `kubectl get clusters -A` on global returns the same error. In the bootstrap cluster (minialauda) the `cluster-api-provider-alauda-apiservice` log in `cpaas-system` repeats:

  ```text
  Unknown-Context get clsm(global).status.base error(<nil>)
  ```

  The `ClusterModule` `global` (`cluster.alauda.io/v1alpha2`) exists there with `spec.version` set to the platform version, but its `status` has no `base` field; it only shows `editable: false`, `needUpgrade: false`, `unableUpgradeReason: NoNewVersion` and `upgradable: false`. Other Pods, such as a `zeus-*` Pod in `ImagePullBackOff`, can be failing at the same time. This is Cause 1.

- **The platform registry domain cannot be resolved inside the cluster.** The `cluster-api-provider-alauda-manager` Pod shows `BackOff` restarting the `image-loader` container, and its log reads:

  ```text
  get digest for image <registry-domain>/ait/cri-containerd:<tag> ... dial tcp: lookup <registry-domain> on <cluster-dns-ip>:53: read udp ...: i/o timeout
  problem running once
  ```

  The platform access address is a self-managed VIP, and its domain name resolves on the hosts only through entries in `/etc/hosts`. This is Cause 2.

An early `FailedCreatePodSandbox ... dial unix /run/openvswitch/kube-ovn-daemon.sock: connect: no such file or directory` event on the same Pod only means that Kube-OVN was not ready yet when the Pod was first scheduled; it is not the cause of either failure.

## Root Cause

### Cause 1: the global Service CIDR overlaps the installer's 172.17.x.x container network

The installer runs its bootstrap cluster and registry on the first node with nerdctl, which needs the address range `172.17.x.x` to `172.18.x.x`. The product installation documentation requires that this range is not used elsewhere. When the Service CIDR entered for the global cluster lies inside `172.17.x.x`, the Service network of global overlaps the installer's container network and the deployment does not complete: the cluster-api resources are never registered on global, and minialauda waits for a `ClusterModule` `global` status that is never filled in.

Adding the VIP domain name to CoreDNS does not change this state. The deployment completes only after global is deployed again with a Service CIDR outside the range.

### Cause 2: the VIP domain name exists only in the hosts' /etc/hosts

Pods that use cluster DNS send their queries to CoreDNS. CoreDNS answers from its own records and forwards every other name to the upstream DNS servers in the node's `/etc/resolv.conf`; it does not read the node's `/etc/hosts`. When the platform access domain (which is also the registry domain) is defined only in `/etc/hosts` on the hosts, `nslookup` on a node works, but a Pod such as `image-loader` cannot resolve the name: the query to the cluster DNS Service times out or fails, and the container restarts in a loop.

Both clusters involved in the deployment need the name: minialauda, which drives the installation, and the new global cluster. The deployment completes after the VIP domain name is added to the CoreDNS configuration of both.

## Resolution

### Cause 1: the global Service CIDR overlaps the installer's 172.17.x.x container network

1. Confirm the overlap (Diagnostic Steps, step 1). The `CLUSTER-IP` column of global Services is inside `172.17.x.x`.

2. Choose a new Service CIDR that does not overlap `172.17.x.x`–`172.18.x.x`, the node network, the Pod CIDR, or any network the nodes must reach.

3. Deploy the global cluster again with the new Service CIDR.

   > **Warning:** Deploying again discards the global cluster that is being installed, including everything the installer has already done on its nodes. Precondition: only when the Service CIDR overlap in step 1 is confirmed and the global cluster is not yet in use. Clean up the nodes and run the installer as described in the installation documentation of your version. There is no rollback to the overlapping configuration; keep the original installation parameters so that the other values can be entered unchanged.

4. If the deployment then stops with the `image-loader` lookup timeout, continue with Cause 2.

### Cause 2: the VIP domain name exists only in the hosts' /etc/hosts

The preferred fix is to make the domain resolvable by the DNS servers listed in the nodes' `/etc/resolv.conf`; then CoreDNS forwards the query and no CoreDNS change is needed. When that is not possible, add a static record to CoreDNS in both clusters:

1. Note the VIP address and domain from `/etc/hosts` on a host:

   ```bash
   grep <vip-domain> /etc/hosts
   ```

2. Add the record to the CoreDNS of the global cluster. On a global control-plane node, find the CoreDNS ConfigMap and add the entry in hosts-file format. On ACP the static records are kept in the `hosts` key of ConfigMap `cpaas-coredns` in `kube-system`:

   > **Warning:** The CoreDNS ConfigMap drives DNS for every Pod in the cluster, and a syntax error in it can break all in-cluster name resolution. Precondition: only when Diagnostic Steps, step 2 shows that the domain resolves on the node but not through the cluster DNS Service. Keep every existing line and only append the new one. Rollback: `kubectl apply -f cpaas-coredns.before.yaml`.

   ```bash
   kubectl -n kube-system get cm | grep -i coredns
   kubectl -n kube-system get cm cpaas-coredns -o yaml > cpaas-coredns.before.yaml
   kubectl -n kube-system edit cm cpaas-coredns
   ```

   ```yaml
   data:
     hosts: |
       <existing entries, unchanged>
       <vip-address> <vip-domain>
   ```

   After the platform is running, enter the same record under **Host Alias** of the **Alauda Container Platform Cluster DNS** cluster plugin so that it persists; see [Platform console does not open because the cluster VIP domain name cannot be resolved inside the cluster on ACP](Platform_console_does_not_open_because_the_cluster_VIP_domain_name_cannot_be_resolved_inside_the_cluster_on_ACP.md).

3. Add the same record to the CoreDNS of minialauda. Minialauda is a kind-style cluster that runs in the `minialauda-control-plane` container on the installer node; run `kubectl` inside that container:

   ```bash
   sudo nerdctl exec minialauda-control-plane kubectl --kubeconfig /etc/kubernetes/admin.conf -n kube-system get cm | grep -i coredns
   sudo nerdctl exec minialauda-control-plane kubectl --kubeconfig /etc/kubernetes/admin.conf -n kube-system get cm <coredns-configmap> -o yaml > minialauda-coredns.before.yaml
   sudo nerdctl exec -it minialauda-control-plane kubectl --kubeconfig /etc/kubernetes/admin.conf -n kube-system edit cm <coredns-configmap>
   ```

   If that ConfigMap has a `hosts` key like `cpaas-coredns`, append the line there. If it only has a `Corefile`, add a `hosts` block inside the `.:53 { ... }` server block, before the `forward` line:

   ```text
   hosts {
       <vip-address> <vip-domain>
       fallthrough
   }
   ```

   The same Warning as in step 2 applies. Rollback: apply `minialauda-coredns.before.yaml` inside the container in the same way.

4. Wait for CoreDNS to load the change (with the `reload` plugin in the Corefile this takes up to a few minutes), then check resolution through the cluster DNS Service again (Diagnostic Steps, step 2). If the answer is still missing, restart CoreDNS in that cluster.

   > **Warning:** Restarting CoreDNS briefly interrupts DNS for Pods in that cluster. Precondition: the record is present in the ConfigMap and resolution still fails. No rollback is needed for the restart itself.

   ```bash
   kubectl -n kube-system get deploy | grep -i coredns
   kubectl -n kube-system rollout restart deployment/<coredns-deployment>
   ```

5. Let the deployment continue. The `image-loader` container starts, the `cluster-api-provider-alauda` Pods leave `Init`, and the installer finishes.

## Diagnostic Steps

1. Read the Service CIDR in use on global and the addresses on the installer node:

   ```bash
   kubectl get svc -A | head -20
   ip -4 addr show
   ip route | grep -E '172\.1[78]\.'
   ```

   `CLUSTER-IP` values inside `172.17.x.x` are Cause 1. Host addresses or routes of the site network inside `172.17.x.x`–`172.18.x.x` are a different conflict with the same installer range: the installation documentation requires that this range is not used by the nodes, and the nerdctl configuration must then be adjusted (its `bip` parameter) before installing.

2. Compare name resolution on the node with resolution through the cluster DNS Service:

   ```bash
   grep <vip-domain> /etc/hosts
   kubectl -n kube-system get svc | grep -iE 'dns|coredns'
   nslookup <vip-domain>
   nslookup <vip-domain> <cluster-dns-ip>
   ```

   For Cause 2, the domain is in `/etc/hosts`, the first `nslookup` (which uses the node's DNS servers, not `/etc/hosts`) fails or times out, and the query against the cluster DNS Service IP times out as in the `image-loader` log. After the fix, the query against the cluster DNS Service returns `<vip-address>`.

3. Read the init and image-loader logs to tell the two causes apart:

   ```bash
   kubectl -n cpaas-system get pods | grep cluster-api-provider-alauda
   kubectl -n cpaas-system logs <cluster-api-provider-alauda-apiservice-pod> -c init --tail=20
   kubectl -n cpaas-system describe pod <cluster-api-provider-alauda-manager-pod>
   kubectl -n cpaas-system logs <cluster-api-provider-alauda-manager-pod> -c image-loader --tail=20
   ```

   `the server doesn't have a resource type "clusters"` is Cause 1. `lookup <registry-domain> on <cluster-dns-ip>:53: ... i/o timeout` from `image-loader` is Cause 2.

4. In minialauda, read the `ClusterModule` and the provider log:

   ```bash
   sudo nerdctl exec minialauda-control-plane kubectl --kubeconfig /etc/kubernetes/admin.conf get clustermodules.cluster.alauda.io global -o yaml
   sudo nerdctl exec minialauda-control-plane kubectl --kubeconfig /etc/kubernetes/admin.conf -n cpaas-system logs deploy/cluster-api-provider-alauda-apiservice --tail=10
   ```

   A `status` without `base` together with repeated `get clsm(global).status.base error(<nil>)` matches Cause 1.
