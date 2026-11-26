---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.14"
  - "3.18"
  - "4.1"
  - "4.2"
  - "4.3"
  - "4.4"
---

# Cluster creation stuck at EnsureWaitClusterModuleReady, ChartDownloading, or plugins that never become ready on ACP

## Issue

The new cluster's nodes are up and every node step in the execution progress shows success (`EnsurePrepareNode`, `EnsureContainerRuntime`, `EnsureInitOrJoin`, `EnsureInternalHa`, `EnsureKubeNode`, `EnsureNode`, `EnsurePostJoin`, `EnsurePostClusterInstallHook`), but creation does not finish. On global, `kubectl get cls` keeps the cluster in `Initializing`, and the progress stays on `EnsureWaitClusterModuleReady` (sometimes shown as `ensurewaitcluster`, or as `处理中`, processing). The creation can appear to re-run its steps repeatedly. On the new cluster, `kubectl get ars -A` shows rows such as `marketplace`, `sentry`, `auth-manager`, `acp-business`, or `platform-registry` in `ChartDownloading`, `ChartDownloadFailed`, or `Syncing` while other rows are `Synced`. Typical event text on the stuck row:

```text
Warning  ChartValidate  sentry  failed to download chart ait/chart-<name>-<version>, err: failed to do request: Head "http://<platform-domain>/v2/ait/chart-<name>/manifests/<version>": dial tcp: lookup <platform-domain> on <cluster-dns-ip>:53: read udp ...: i/o timeout
[1/1] failed to download chart acp/chart-<name>-<version>, err: failed to do request: Head "http://<platform-domain>/v2/...": dial tcp: lookup <platform-domain> on <dns-ip>:53: no such host
failed to download chart ait/chart-marketplace-v4.1.3, err: pull access denied, repository does not exist or may require authorization: authorization failed: no basic auth credentials
```

A global deployment shows the same phase as stuck at the plugin installation step (`安装插件`), with the installer log repeating `cpaas-installer wait cluster module ready` and `please waiting...`, sometimes while every `ars` is already `Synced` / `Ready` (Cause 4).

This phase installs the platform modules through `sentry`, which downloads charts from the platform registry by its domain name, and it needs working Pod networking between the new nodes.

Related articles: "All charts stay ChartDownloading on a new Kube-OVN cluster because ovn-default was created as overlay on ACP"; "Cross-node Pod traffic fails on the Kube-OVN Geneve overlay because of UDP 6081, TX offload or MTU on ACP".

## Root Cause

### Cause 1: waiting registry pod, platform-registry stays ChartDownloading

`cpaas-installer` logs `waiting registry pod` and `install image registry [Error] ... timed out waiting for the condition`. `kubectl get ars -A` shows `platform-registry` in `ChartDownloading` while other components are `Ready`, and no Pod is outside `Running`.

### Cause 2: ChartDownloading with lookup <registry-domain> on <coredns-ip>:53: i/o timeout, or the platform domain resolves to the wrong address

`sentry` downloads charts by the platform domain name, using the cluster DNS. The stall comes down to how the platform domain resolves inside the new cluster:

- **CoreDNS cannot reach its upstream name servers.** On a new ACP 4.4 business cluster every Pod is `Running`, `marketplace` is `ChartDownloading`, and `kubectl describe ars marketplace` says `sentry failed to download chart` because the lookup against the cluster DNS Service timed out. A `curl` from the node to the same URL answers (`UNAUTHORIZED`, which proves reachability).
- **The domain resolves only through the node's `/etc/hosts`.** `nslookup` on the node works, the same lookup from inside a Pod fails, and CoreDNS has no record for the domain. Every `ars` in `cpaas-system` can be `ChartDownloadFailed` with `lookup <registry-domain> on <dns-server>:53: no such host`.
- **The nodes cannot reach the DNS server on port 53.** `marketplace` stays downloading with the `read udp ...: i/o timeout` lookup error, `/etc/resolv.conf` is identical to nodes in working clusters, and `nslookup <platform-domain>` on a new node returns `;; connection timed out; no servers could be reached`. A network policy blocks port 53 for the new machines.
- **The domain resolves, but to an address that is not usable from the new cluster.** For example, the new cluster reaches global through a multi-hop NAT path, and DNS returns an address the new masters cannot use. When the name resolves to an unusable address, the event changes from the lookup timeout to `net/http: request canceled while waiting for connection (Client.Timeout exceeded while awaiting headers)` or `context deadline exceeded`, or the connection to the registry fails with an unreachable network.
- **On ACP 4.2.2, `sentry` resolves the platform address wrongly and `sentry-service` cannot start.** cert-manager is also missing the issuer that `sentry` needs, so its certificates are not issued, and a first CoreDNS change is reverted because `sentry-service` is not running and no ResourcePatch (`rpch`) was created for it.

### Cause 3: ChartDownloading with no basic auth credentials, plugins stuck upgrading, or charts stuck on Client.Timeout, while the registry is fine and sentry is stuck

The registry and its credential work, but `sentry` is in a bad state:

- In an air-gapped installation, `marketplace` stays in `ChartDownloading` with `authorization failed: no basic auth credentials`, and the `sentry` log repeats the same error for `acp/chart-alauda-alb2:v4.1.2` and `ait/chart-marketplace:v4.1.3`. All Pods are `Running`, a manual chart pull from the node succeeds, and the `global-registry-auth` Secret in `cpaas-system` is correct.
- After the nodes are added, functional plugins (for example Alauda Container Platform Base, Cluster Essentials, cert-manager, CoreDNS) stay in processing or upgrading, namespaces cannot be created, and `kubectl get ars -A` shows rows such as `alive`, `auth-manager`, and `victoriametrics` in `Syncing` with `[1/1] chart ... Upgrading`, while every Pod in `cpaas-system` and `kube-system` is normal.
- On a new ACP 4.4.0 global deployment, `base-central` and `cluster-manager` stay in `ChartDownloading` with `failed to do request: Head "https://<registry>:11443/v2/...": net/http: request canceled while waiting for connection (Client.Timeout exceeded while awaiting headers)`, every other row is `Synced`, and the `sentry` log repeats the same errors and then stops processing. Editing the AppRelease to trigger an update does nothing.

### Cause 4: every ars is Ready but the global deployment stays at the plugin step: the cluster label cpaas.io/region-component is still deploying

A global deployment stays at the plugin installation step, the installer log repeats `cpaas-installer wait cluster module ready` and `please waiting...`, and the reported error can be `start reconciling imagepull job cpaas-kube-ovn not found`. All AppReleases in `cpaas-system` are `Synced` / `Ready` with `chart synced` (or, on ACP 4.0.7, the base `prdb` is `Running` and nothing else is being created). The cluster controller repeats `Cluster Reconcile 'global' error: ClusterModule.cluster.alauda.io "global" not found`, and the `global` cluster object still carries the label `cpaas.io/region-component: deploying`. This is a known intermittent issue.

### Cause 5: kube-ovn-pinger is abnormal because NIC checksum offload breaks node-to-node overlay traffic

While creating a cluster whose nodes run Kylin, adding a single node works, but with three master nodes the creation stays at `EnsureWaitClusterModuleReady` and the node check can report a timeout. The `ovn-pinger` (`kube-ovn-pinger`) Pods are abnormal, which keeps the `ars` stuck. Checksum offload is enabled on the physical NIC; with older kernels and some domestic NICs the NIC computes wrong checksums for the encapsulated Kube-OVN traffic, and the receiving side drops it, so Pods on different nodes cannot reach each other.

## Resolution

### Cause 1: waiting registry pod, platform-registry stays ChartDownloading

Confirm that the installer can reach the chart and image repository, and that `describe` shows no DNS error, then redeploy the cluster; the second deployment completes with `platform-registry` leaving `ChartDownloading`.

```bash
kubectl get ars -A
kubectl describe ars -n cpaas-system <component>
kubectl get pods -A | grep -v Running || true
```

If `kubectl get ars` is not found, use the short name that is actually installed (`kubectl api-resources | grep -i apprelease`). Do not delete unrelated `Ready` components to unstick the registry row. If `describe` shows a DNS `lookup ... i/o timeout`, follow Cause 2 instead.

### Cause 2: ChartDownloading with lookup <registry-domain> on <coredns-ip>:53: i/o timeout, or the platform domain resolves to the wrong address

1. Find the variant. Run the lookup on the node and from a Pod, and test the DNS server port from the node:

   ```bash
   # on a node of the new cluster
   nslookup <platform-domain>
   grep <platform-domain> /etc/hosts || true
   dig @<dns-server> <platform-domain>
   # from a Pod of the new cluster
   kubectl -n cpaas-system exec -it <any-running-pod> -- nslookup <platform-domain>
   # CoreDNS configuration and log
   kubectl -n kube-system get cm,deploy | grep -i coredns
   kubectl -n kube-system logs deploy/coredns --tail=100
   ```

2. If `dig` to the DNS server fails from the new nodes, open UDP and TCP 53 from the new nodes to the DNS server. Creation then completes.
3. If the platform domain resolves to an address the new cluster cannot reach, correct the address at the DNS source, so that it returns the address the new cluster's masters actually use to reach global (in a NAT layout, the mapped address on the master-to-global path).
4. If CoreDNS cannot reach its upstream, or the domain exists only in the node's `/etc/hosts`, let the CoreDNS Pods reach the upstream name servers. As a direct fix, add the platform domain to CoreDNS with the `hosts` plugin. On 4.x the Corefile is in the ConfigMap `cpaas-coredns` in `kube-system`; older versions use `coredns`.

   > **Warning:** Editing the CoreDNS ConfigMap changes resolution for every Pod in the cluster; a syntax error makes CoreDNS fail to load the new Corefile. Apply only when one of the variants above is confirmed. Back up the ConfigMap first. A hard-coded entry must be updated by hand if the platform address changes. Rollback: `kubectl apply -f /tmp/coredns-cm.yaml` and restart CoreDNS.

   ```bash
   kubectl -n kube-system get cm <coredns-configmap> -o yaml > /tmp/coredns-cm.yaml
   kubectl -n kube-system edit cm <coredns-configmap>
   ```

   Inside the server block of the Corefile, before `forward`, add (or extend an existing `hosts` block with the address line):

   ```text
   hosts {
       203.0.113.20 <platform-domain>
       fallthrough
   }
   ```

   Then restart CoreDNS and watch the components leave `ChartDownloading`:

   ```bash
   kubectl -n kube-system rollout restart deployment/coredns
   kubectl get ars -A | grep -v -E 'Ready|Synced'
   ```

5. The platform keeps its managed objects in line with the platform definition. Check that your change produced an `rpch`; if the ConfigMap reverts, apply it again once `sentry-service` is running. If `sentry-service` still fails, check that the cert-manager issuer it depends on exists:

   ```bash
   kubectl get rpch -A | grep -i coredns
   kubectl -n cpaas-system get pods | grep sentry
   kubectl -n kube-system get cm <coredns-configmap> -o yaml | grep -A3 hosts
   kubectl get issuer,clusterissuer -A
   ```

### Cause 3: ChartDownloading with no basic auth credentials, plugins stuck upgrading, or charts stuck on Client.Timeout, while the registry is fine and sentry is stuck

1. Prove that the registry and the credential are good:

   ```bash
   kubectl get ars -A | grep -v -E 'Ready|Synced'
   kubectl get secret -n cpaas-system global-registry-auth -o jsonpath='{.type}{"\n"}'
   kubectl -n cpaas-system get pods -l app=sentry -o wide
   kubectl -n cpaas-system logs -l app=sentry --tail=200 | grep -i -E 'auth|denied|chart|Client.Timeout'
   # on a master node of the new cluster, with the account from global-registry-auth
   helm3 registry login -u <user> <registry-host>
   helm3 chart pull <registry-host>/acp/chart-alauda-alb2:v4.1.2
   ```

   `Login succeeded` and `Status: Downloaded newer chart` prove the registry and the account.

2. Restart `sentry` so that it pulls again.

   > **Warning:** Deleting the `sentry` Pod pauses platform module reconciliation on that cluster until the new Pod is running; workloads are not affected. Apply only when the chart pull fails while a manual pull with the same credential works, or when `sentry` has stopped processing. Rollback is not needed; the Deployment recreates the Pod.

   ```bash
   kubectl -n cpaas-system delete pod -l app=sentry
   kubectl get ars -A -w
   ```

3. The chart downloads then succeed, plugins that were stuck upgrading return to normal, and the creation or global deployment continues (in the 4.4.0 case, new `base-api`, `cluster-transformer`, and `erebus` Pods come up).

### Cause 4: every ars is Ready but the global deployment stays at the plugin step: the cluster label cpaas.io/region-component is still deploying

1. Confirm that the modules are done and that the label is the only thing left. Run against the cluster where `kubectl get cls` lists `global`:

   ```bash
   kubectl get ars -A | grep -v -E 'Ready|Synced'
   kubectl get cls global --show-labels | tr ',' '\n' | grep region-component
   kubectl get cluster -A --show-labels 2>/dev/null | grep -E 'global.*region-component'
   ```

2. Change the label on the object that shows `cpaas.io/region-component=deploying` (the `cls` resource, or the `global` Cluster resource in `cpaas-system`).

   > **Warning:** Only when every `ars` is `Synced` / `Ready` (or the base `prdb` is `Running` and nothing else is being created) and the label still says `deploying`. Changing it earlier marks an unfinished deployment as done. Rollback: set the label back to `deploying` with the same command.

   ```bash
   kubectl label cls global cpaas.io/region-component=deployed --overwrite
   # or, when the label is on the Cluster resource in cpaas-system:
   kubectl -n cpaas-system label cluster global cpaas.io/region-component=deployed --overwrite
   ```

3. The deployment continues once the label is `deployed`. If an earlier step also failed to pull from the registry on 11443, fix that path first.

### Cause 5: kube-ovn-pinger is abnormal because NIC checksum offload breaks node-to-node overlay traffic

1. Confirm that the Pod network between nodes is the problem:

   ```bash
   kubectl -n kube-system get pods -o wide | grep -E 'pinger|kube-ovn-cni|ovs-ovn'
   kubectl -n kube-system logs <kube-ovn-pinger-pod> --tail=50
   # on each node, for the NIC that carries the overlay
   ethtool -k <nic> | grep -E 'tx-checksumming|tx-checksum-ip-generic'
   uname -r
   ```

2. Turn off transmit checksum offload on the physical NIC of every node, or, on Kylin with the `4.19.90` kernel line, upgrade the kernel to `4.19.90-25.16.v2101` or later.

   > **Warning:** `ethtool -K` changes the NIC immediately and can briefly disturb traffic on that interface; on a bond, apply it to every member NIC. The setting is lost at reboot unless it is made persistent. Rollback: `ethtool -K <nic> tx on`.

   ```bash
   sudo ethtool -K <nic> tx off
   ethtool -k <nic> | grep tx-checksumming
   ```

3. Node-to-node traffic recovers, the `kube-ovn-pinger` Pods become ready, and the creation leaves `EnsureWaitClusterModuleReady`. To make the change persistent, and for bonded NICs, follow "Cross-node Pod traffic fails on the Kube-OVN Geneve overlay because of UDP 6081, TX offload or MTU on ACP".

## Diagnostic Steps

On global:

```bash
kubectl get cls <cluster-name> -o yaml | grep -n -E 'Ensure|phase:|reason:|message:'
```

On the new cluster:

```bash
kubectl get nodes
kubectl get ars -A | grep -v -E 'Ready|Synced'
kubectl describe ars -n cpaas-system <row-that-is-not-ready> | tail -n 20
kubectl get pods -A | grep -v -E 'Running|Completed'
kubectl -n cpaas-system get pods | grep sentry
```

Sort by the first message:

- `platform-registry` stuck with no DNS error: Cause 1.
- `lookup <domain> ... i/o timeout`, `no such host`, or the domain resolves to an address the new cluster cannot use: Cause 2.
- `no basic auth credentials` or `failed to download chart` while a manual pull works, `Syncing` rows with `[1/1] chart ... Upgrading`, or `Client.Timeout` with a `sentry` log that stops processing: Cause 3.
- Every `ars` `Ready`, the installer repeating `cpaas-installer wait cluster module ready`, and `cpaas.io/region-component=deploying` on the cluster: Cause 4.
- `kube-ovn-pinger` abnormal or crashing, Pods on different nodes cannot reach each other, and `tx-checksumming: on` on the node NIC: Cause 5.
- Every `ars` stays `ChartDownloading`, every Pod is `Running`, the nodes reach the registry, a `sentry` restart changes nothing, but `curl` to the registry from inside the `sentry` container fails: see "All charts stay ChartDownloading on a new Kube-OVN cluster because ovn-default was created as overlay on ACP".

```bash
kubectl -n cpaas-system exec <sentry-pod> -- curl -k -s -o /dev/null -w '%{http_code}\n' https://<registry-address>/
```
