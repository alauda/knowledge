---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.2"
  - "4.3"
---

# CoreDNS upstream timeouts, high DNS latency and names that resolve only in some places on ACP

## Issue

CoreDNS logs lookups timing out, DNS looks slow, or a name resolves in one place and not in another. Typical reports:

- CoreDNS latency sits around two seconds, and the log contains `read udp <coredns-pod-ip>:<port>-><upstream>:53: i/o timeout`.
- The CoreDNS log repeats `kube-ovn.io A: read udp ...:53: i/o timeout`.
- A node-monitoring chart draws DNS delay as several seconds, sometimes more than ten, while an application logs `UnknownHostException` for a Service in its own namespace.
- A global installation fails to resolve a name although that name was added to CoreDNS inside the `minialauda-control-plane` container.
- DNS latency measured by the platform is very high on a test environment, OVS CPU on one node is very high, and pings between that node and others show occasional spikes from a fraction of a millisecond to almost a second.

Cluster DNS on ACP is the `coredns` Deployment in `kube-system`. It loads the `Corefile` key of ConfigMap `cpaas-coredns`. The Pod listens on `1053`, and the `kube-dns` Service listens on `53` and forwards to that port; the server block is `.:1053`.

## Root Cause

### Cause 1: the first upstream nameserver times out, and every miss waits for it

The `kubernetes` plugin has `fallthrough`, so a name that is not a cluster Service continues into `forward . /etc/resolv.conf`, whose upstreams are the `nameserver` lines of the node that runs the CoreDNS Pod. With `policy sequential`, the servers are tried in order; with `max_fails 0`, a server that does not answer is never marked down. When the first nameserver times out, every such lookup waits out that timeout before the next server answers, so latency stays near two seconds while CoreDNS and the node are idle. Both settings are in the platform's default forward block (see [Host DNS changes do not reach CoreDNS: systemd-resolved, kubelet resolvConf, missing nameserver or a new upstream on ACP](Host_DNS_changes_do_not_reach_CoreDNS_systemd-resolved_kubelet_resolvConf_missing_nameserver_or_a_new_upstream_on_ACP.md)), so the fault to fix is the upstream that times out.

A customized Corefile kept by a ResourcePatch is re-applied after every direct edit of `cpaas-coredns`; removing such a patch and restoring the platform Corefile lowered the latency once, and putting the customized Corefile back later did not bring the delay back, which fits an upstream that had started answering again.

Mixed intranet and public resolvers that return NXDOMAIN immediately are a different problem; see [Pods fail to resolve Service names or resolve them to external addresses: search domains and ndots on ACP](Pods_fail_to_resolve_Service_names_or_resolve_them_to_external_addresses_search_domains_and_ndots_on_ACP.md).

### Cause 2: kube-ovn.io A read udp i/o timeout

`kube-ovn.io` is the public site of the Kube-OVN project. `kube-ovn-pinger` uses it as its default `--external-dns` probe; the control plane and the data plane do not resolve it to forward packets. A timeout for it only affects pinger metrics and alerts. Two sources are known: CoreDNS timing out to its upstream (Cause 1, or a resolver the node cannot reach), and a short node load spike, after which a Pod `nslookup` succeeds with no change.

### Cause 3: the node chart shows multi-second DNS delay, but the samples are milliseconds

On some 4.x builds the unit of the node-monitoring DNS latency chart is wrong: the samples are milliseconds and the chart draws seconds. Later 4.x builds fix the display. The chart alone does not prove that CoreDNS or the CNI is slow; an application error has to be matched to a CoreDNS log line at the same time.

### Cause 4: the name resolves inside minialauda-control-plane but not on the node

Lookups on a node use the node resolver and `/etc/hosts`; they use neither the cluster CoreDNS Service nor the CoreDNS inside `minialauda-control-plane`. A record added only in that container leaves the installer node unchanged. The same split explains a node that still returns an old address after the CoreDNS hosts were updated.

### Cause 5: one node's Pod network is unstable, and the platform DNS latency check runs through it

The platform's DNS latency and node connectivity checks are run by `kube-ovn-pinger`, which is itself a Pod on the node network. When one node's Pod network is unstable (OVS CPU on that node very high, intermittent loss and latency spikes between that node and the others, on underlay subnets and toward the nodes), the measured DNS latency and connectivity are abnormal although CoreDNS is fine. A network-heavy workload on that node (an Istio control-plane Pod) was the load; moving it off the node returned the node network to normal.

## Resolution

### Cause 1: the first upstream nameserver times out, and every miss waits for it

1. Find the upstream that times out and the nameserver order on the nodes that run CoreDNS:

   ```bash
   kubectl -n kube-system logs -l k8s-app=kube-dns --tail=200 | grep 'i/o timeout' | grep -o '\->[^ ]*:53' | sort | uniq -c
   kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
   cat /etc/resolv.conf          # on each node that runs CoreDNS
   dig @<first-nameserver> <external-name> +time=2 +tries=1
   ```

2. Make the first nameserver answer, or move a dead server out of first place (or remove it) in `/etc/resolv.conf` on every node that runs CoreDNS, then recreate the CoreDNS Pods so that the kubelet copies the new list into them.

   > **Warning:** The nameserver list on the node affects every process on that node, and a rollout restart replaces the CoreDNS Pods one by one, which can stall lookups briefly. Keep a copy of each file (`cp -a /etc/resolv.conf /root/resolv.conf.before`) and restore it to roll back. Make sure more than one CoreDNS replica is Ready.

   ```bash
   kubectl -n kube-system rollout restart deploy/coredns
   kubectl -n kube-system rollout status deploy/coredns
   ```

3. If the Corefile in `cpaas-coredns` is customized and the customization keeps returning after edits, find the ResourcePatch that holds it before changing anything; see [CoreDNS Host Alias records do not take effect because a ResourcePatch removes data hosts from cpaas-coredns on ACP](CoreDNS_Host_Alias_records_do_not_take_effect_because_a_ResourcePatch_removes_data_hosts_from_cpaas-coredns_on_ACP.md).

   ```bash
   kubectl get resourcepatch -A | grep -i coredns
   kubectl -n kube-system get cm cpaas-coredns -o yaml > /tmp/cpaas-coredns.before.yaml
   ```

### Cause 2: kube-ovn.io A read udp i/o timeout

If upstream timeouts are general, fix Cause 1 first. If `kube-ovn.io` is the only name in the errors and business names resolve, nothing is broken. If the line was logged only while the node load was high and a Pod `nslookup` of an internal Service now returns in milliseconds, leave it.

To point the probe at a name your resolvers answer, change `--external-dns` on the `kube-ovn-pinger` DaemonSet.

> **Warning:** Editing the DaemonSet restarts `kube-ovn-pinger` on every node; application Pods are not restarted. Keep the saved YAML and set the argument back to `kube-ovn.io` to roll back.

```bash
kubectl -n kube-system get ds kube-ovn-pinger -o yaml > /tmp/kube-ovn-pinger.before.yaml
kubectl -n kube-system edit ds kube-ovn-pinger
```

### Cause 3: the node chart shows multi-second DNS delay, but the samples are milliseconds

No CoreDNS edit, restart or replica change belongs to this cause. Read the series as milliseconds, or upgrade to a later 4.x build where the unit is fixed. If the application error continues, turn on query logging (Diagnostic Steps) and choose the cause from the log line, not from the chart.

### Cause 4: the name resolves inside minialauda-control-plane but not on the node

Only when the lookup fails on the installer node and succeeds inside `minialauda-control-plane`. Add the name to `/etc/hosts` on each node that must resolve it during installation.

> **Warning:** An `/etc/hosts` line affects every process on that node and does not change Pod DNS. Take the address from a resolver that is already correct, keep a copy of the file, and delete the line to roll back.

```bash
cp -a /etc/hosts /root/hosts.before
printf '%s %s\n' '<platform-address>' '<platform-name>' >> /etc/hosts
getent hosts <platform-name>
```

When the installation also needs the name in the CoreDNS of minialauda and of the new global cluster, see [Global cluster deployment stalls with cluster-api-provider-alauda in Init or image-loader DNS timeouts on ACP](Global_cluster_deployment_stalls_with_cluster-api-provider-alauda_in_Init_or_image-loader_DNS_timeouts_on_ACP.md).

### Cause 5: one node's Pod network is unstable, and the platform DNS latency check runs through it

1. Find the node: compare pings between nodes and Pods, and OVS CPU per node:

   ```bash
   kubectl -n kube-system get pod -o wide | grep -E 'kube-ovn-pinger|ovs-ovn'
   kubectl -n kube-system logs <kube-ovn-pinger-pod> --tail=100 | grep -iE 'dns|loss|ping'
   kubectl top pod -n kube-system | grep ovs-ovn
   ping -c 100 -i 0.2 <other-node-ip> | tail -n 3
   kubectl get pod -A -o wide --field-selector spec.nodeName=<node-name>
   ```

2. Move the network-heavy workload off that node (for example by deleting its Pod so that it is scheduled elsewhere, or with an anti-affinity or node selector change), then watch the node network and the measured DNS latency.

   > **Warning:** Deleting or rescheduling the Pod interrupts it; for a control-plane workload such as Istio, make sure other replicas are Ready first. Restore the previous scheduling settings to roll back.

   ```bash
   kubectl -n <namespace> delete pod <heavy-pod>
   kubectl -n <namespace> get pod -o wide
   ```

## Diagnostic Steps

1. See which Corefile CoreDNS loaded and what it logs:

   ```bash
   kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
   kubectl -n kube-system get cm cpaas-coredns -o yaml
   kubectl -n kube-system logs -l k8s-app=kube-dns --tail=80
   ```

2. Check that the Pod's `nameserver` is the `kube-dns` ClusterIP; otherwise the query never reaches this Corefile:

   ```bash
   kubectl -n kube-system get svc kube-dns
   kubectl -n <namespace> exec <pod> -- cat /etc/resolv.conf
   ```

3. Turn query logging on when the log has no client names: add `log` next to `errors` in the `.:1053` block.

   > **Warning:** `log` writes every query and can fill the node disk on a busy cluster. Remove it after the capture, or apply the saved ConfigMap. A direct edit can be answered with a ResourcePatch; see the Host Alias article linked above.

   ```bash
   kubectl -n kube-system get cm cpaas-coredns -o yaml > /tmp/cpaas-coredns.before.yaml
   kubectl -n kube-system edit cm cpaas-coredns
   ```

4. Map the evidence:

   - `i/o timeout` to the first nameserver, latency near two seconds: Cause 1.
   - Only `kube-ovn.io` fails, business names succeed: Cause 2.
   - The chart says seconds, the CoreDNS log shows fast `NOERROR` answers: Cause 3.
   - `getent` fails on the node, the name exists in minialauda CoreDNS: Cause 4.
   - Pinger-measured latency and loss concentrate on one node with high OVS CPU, CoreDNS logs are clean: Cause 5.
   - CoreDNS Pods do not start, or names flap only from a new node: see [Intermittent DNS failures in Pods from a new node, NIC flapping, the KubeDNS alert or CoreDNS upstream timeouts on ACP](Intermittent_DNS_failures_in_Pods_from_a_new_node_NIC_flapping_the_KubeDNS_alert_or_CoreDNS_upstream_timeouts_on_ACP.md).
