---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.8"
  - "3.12"
  - "3.18"
  - "4.1"
  - "4.2"
  - "4.3"
  - "4.4"
---

# Node add availability check and preflight failures on ACP

## Issue

Adding a node fails before the node joins, either on an existing cluster or while a new cluster is being created. The UI stops in the availability check with `节点可用性检查未通过，无法添加节点到集群下` (the node availability check did not pass; the node cannot be added to the cluster) and a list of failed items, or the progress stays on `EnsureJoin`. Typical reports: `/etc/resolv.conf` exists, so why does the DNS check fail; AppArmor is disabled and the check still complains; `x509: certificate has expired or is not yet valid`; `decode ca cert`; the new nodes cannot reach the global registry.

Read every line of the check result, not only the first. The screen mixes blockers (clock, DNS, registry, sudo) with warnings (`UseDNS`, `UsePAM`, unsupported OS version), and the line that looks like the cause (often the registry line) can be a consequence of another one.

Related articles:

- "Node add check reports the platform image registry unreachable although the registry port is open on ACP" covers the registry line while `telnet` to the registry works.
- "Node add fails on SSH, sudo, timeouts, or the network path between global and the node on ACP" covers SSH, sudo, timeouts, firewalls, and slow links.
- "Node install steps fail after the availability check: EnsureInitOrJoin, EnsureContainerRuntime, or EnsureNodeReady" covers failures after the check passed.

## Root Cause

### Cause 1: CRI directory check: /var is mounted nosuid or nodev

The availability check reports that `/var` has mount options `nosuid` or `nodev` and refuses the node. The CRI data directory is on that mount, so the options fail the check even when the filesystem has free space.

### Cause 2: check /etc/resolv.conf failed, the file must exist and must contain a nameserver entry

`/etc/resolv.conf` is present, often as a symlink to `/run/systemd/resolve/resolv.conf`, and the check still fails. The checker requires a `nameserver` line in the file it reads. The same screen commonly also reports that the node cannot reach the platform image registry, and that AppArmor is enabled:

```text
检查DNS文件：检查/etc/resolv.conf失败，该文件必须存在，且必须要有nameserver配置项
访问镜像仓库地址：节点无法访问平台镜像仓库地址<registry>，将导致节点部署失败
关闭Apparmor：检查到Apparmor模块已启用，请在内核启动参数上增加配置项关闭此模块，参考配置: apparmor=0
```

(DNS file check: `/etc/resolv.conf` must exist and must contain a `nameserver` entry; registry check: the node cannot access the platform registry `<registry>`, which will make the node deployment fail; AppArmor check: the AppArmor module is enabled, add `apparmor=0` to the kernel boot parameters.)

On Ubuntu, `ls -l /etc/resolv.conf` can show `/etc/resolv.conf -> /run/systemd/resolve/resolv.conf` while the target does not exist (`more: cannot open /etc/resolv.conf: No such file or directory`). The file is effectively missing and has no `nameserver` line. The registry line comes from the same DNS problem and clears once the DNS file is fixed.

The AppArmor line stays until AppArmor is disabled at the kernel level, which is why it remains after the service was "already disabled". The check passes when `cat /sys/module/apparmor/parameters/enabled` returns `N`; `aa-status` still reporting the module, or output from `lsmod | grep apparmor`, does not affect the check. Clearing AppArmor alone does not clear the DNS or registry lines. A `UsePAM` warning on the same screen does not block the add.

### Cause 3: x509: certificate has expired or is not yet valid

Adding a node or evicting a Pod returns `x509: certificate has expired or is not yet valid`, and `tke-platform-api` logs the same text. On a new ACP 4.3.1 installation the node clock was simply not synchronized, because network policy blocked the NTP servers that chrony uses by default. A wrong clock and a truly expired platform certificate produce the same x509 sentence; `notBefore` / `notAfter` plus `date -u` tell them apart. The availability check also reports the clock directly when the offset is more than 10 seconds.

The time check is run by `cluster-api-provider-alauda-apiservice`, and it compares the clock of the host where that Pod runs with the new node. A reported time difference can therefore persist after all masters and workers have been aligned with each other: the reference clock is the host that runs the provider Pod. Moving the difference to within 10 seconds lets the node deploy.

A separate signature with the same word: the add or a cluster creation fails, `tke-platform-api` logs a certificate expired error against `https://localhost:9443/apis/platform.tkestack.io/v1/...`, and the clock, the platform access certificate, and the Kubernetes certificates are all fine. That is stale state in a long-running `tke-platform-api`.

### Cause 4: license quota exceeded

After an SSH error is resolved, the retry fails because the new CPU cores would exceed the license quota. The license is bound to a feature code that changes with the new total.

### Cause 5: decode ca cert

`EnsureJoin` fails and the node task says `decode ca cert`. The CA bytes in the join configuration are not a valid certificate pair. This is not the x509 time error in Cause 3. On a cluster created by TKE, the `ClusterCredential` of that cluster on global had a `caCert` but no `caKey` field.

### Cause 6: new-cluster nodes cannot reach the global registry on 11443 or global masters on 6443

Adding nodes for a new workload cluster fails because the node cannot access the platform registry `<global-domain>:11443` and cannot reach `<global-master>:6443` (`dial tcp ... i/o timeout`). On ACP 3.12.3, the VIP did not forward 11443, and every node resolved the platform domain to the first global master through a local hosts entry; the deployment timed out. In another add, the node also had to reach the global VIP on 6443, 60080, and 443 before it could join.

### Cause 7: an IPv6 or dual-stack cluster add did not collect an IPv6 address

The existing cluster has IPv6 enabled (Kube-OVN), and the add form was submitted with only the IPv4 address. New nodes also need working IPv6 on the OS, and the same NIC, VLAN, bond, route, and Kube-OVN mode as the nodes already in the cluster.

### Cause 8: Calico CAPI validation requires the configured default interface

A CAPI-created workload cluster that uses Calico can reject a node whose interface differs from the configured default, for example when the cluster is configured for `bond1` and the new node uses `eth0`. The node page then reports `找不到对应默认网卡` (the configured default network interface was not found). The validation is performed by `cluster-api-provider-alauda-apiservice`; Calico must also be configured to autodetect an interface that exists on the nodes.

## Resolution

### Cause 1: CRI directory check: /var is mounted nosuid or nodev

> **Warning:** Remounting `/var` with `suid` and `dev` removes two hardening flags and can disturb processes that have files open on that mount. Do it in a maintenance window before the node joins. Rollback: remount with the previous option list from `findmnt`. Edit `/etc/fstab` in the same change, or the next boot restores `nosuid,nodev` and the check fails again.

```bash
findmnt -no SOURCE,OPTIONS,TARGET /var
sudo mount -o remount,suid,dev /var
findmnt -no OPTIONS /var
```

Remove `nosuid` and `nodev` from the `/var` line in `/etc/fstab` (or from the unit that creates the mount); for example, reduce the options to `defaults`. Re-run the availability check; the node then moves to adding.

### Cause 2: check /etc/resolv.conf failed, the file must exist and must contain a nameserver entry

1. A symlink is not enough. Open the file the symlink points at and confirm a `nameserver` line, and test the registry from this node (a workstation that can open the registry does not satisfy the check):

   ```bash
   ls -l /etc/resolv.conf
   grep -n nameserver /etc/resolv.conf /run/systemd/resolve/resolv.conf
   curl -kI --max-time 5 "https://<platform-registry>/"
   grep -o apparmor=0 /proc/cmdline || true
   cat /sys/module/apparmor/parameters/enabled
   ```

2. Write a regular `/etc/resolv.conf` with the same `nameserver` lines as a node that already joined.

   > **Warning:** Replacing the symlink takes `/etc/resolv.conf` out of systemd-resolved's control; later DNS changes from DHCP or netplan no longer reach it. Apply only on a node whose check fails on this item. Rollback: `sudo rm /etc/resolv.conf && sudo mv /etc/resolv.conf.symlink /etc/resolv.conf`.

   ```bash
   sudo mv /etc/resolv.conf /etc/resolv.conf.symlink
   printf 'nameserver %s\n' <dns-server-1> <dns-server-2> | sudo tee /etc/resolv.conf
   grep nameserver /etc/resolv.conf
   ```

3. Disable AppArmor at the kernel level: stop and mask the service, add `apparmor=0` to both `GRUB_CMDLINE_LINUX` lines in `/etc/default/grub`, regenerate the boot configuration, and reboot the machine before it joins. The commands below are for Ubuntu (`update-grub`); on a grubby-based OS use the grubby command in "Preparing a host before adding it to an ACP cluster: node check items, disks, init script, DefaultTasksMax, root access".

   > **Warning:** The reboot interrupts everything on the host, and a typo in `/etc/default/grub` can leave it unbootable; keep the backup and do this only on a machine that has not joined yet. Rollback: restore `/root/grub.bak`, run `update-grub`, `systemctl unmask apparmor`, and reboot again.

   ```bash
   sudo systemctl stop apparmor
   sudo systemctl disable apparmor
   sudo systemctl mask apparmor
   sudo cp /etc/default/grub /root/grub.bak
   sudo vi /etc/default/grub   # append apparmor=0 inside both GRUB_CMDLINE_LINUX... lines
   sudo update-grub
   sudo reboot
   # after the reboot; the check expects N
   cat /sys/module/apparmor/parameters/enabled
   ```

4. Re-run the availability check.

### Cause 3: x509: certificate has expired or is not yet valid

1. Compare the node clock with the certificate lifetime:

   ```bash
   date -u
   timedatectl
   chronyc tracking || true
   echo | openssl s_client -connect <api-host>:6443 2>/dev/null | openssl x509 -noout -dates
   ```

2. If `date -u` is outside `notBefore` / `notAfter`, fix the time and retry. Point chrony at an NTP server this node can actually reach; see "Configuring chrony / NTP on Cluster Nodes".
3. When the check reports a time difference that you cannot find between the cluster nodes, compare the new node with the host that runs the provider Pod, at the same moment:

   ```bash
   # global cluster: which node runs the checker
   kubectl -n cpaas-system get pods -o wide | grep cluster-api-provider-alauda-apiservice
   # then, at the same moment, on that node and on the new node
   date -u +%FT%T.%N
   ```

   Synchronize that host and the new node to the same NTP source, then run the check again. During a global installation the provider runs inside the bootstrap cluster on the first node, so that node's clock is the reference.

4. If the clock is correct and every certificate you can read is still valid while `tke-platform-api` logs an expired certificate, restart `tke-platform-api` as described in "Node add check times out immediately because the cluster exec API returns HTTP 500 on ACP"; the add and the creation then succeed. If the clock is correct and `notAfter` is in the past, the platform certificate has really expired; do not mint a new cluster CA to get past it.

### Cause 4: license quota exceeded

Load a license whose quota covers the total CPU after the add, using the feature code the UI shows for that total. There is no node-add option that ignores the license.

### Cause 5: decode ca cert

1. Check the cluster's `ClusterCredential` on global:

   ```bash
   # global cluster
   kubectl get clustercredentials.platform.tkestack.io | grep <cluster-name>
   kubectl get clustercredentials.platform.tkestack.io <credential-name> -o yaml | grep -n -E 'caCert|caKey'
   ```

2. When `caKey` is missing, add it next to `caCert`, filled with the base64 of the business cluster's `/etc/kubernetes/pki/ca.key`, then add the node again.

   > **Warning:** `ca.key` is the private key of the business cluster CA. Anyone who can read the `ClusterCredential` can then issue certificates trusted by that cluster. Apply only when `decode ca cert` is the error and `caKey` is absent, and copy the key over a trusted channel. Save the object first; rollback is re-applying the saved YAML (remove `resourceVersion` first).

   ```bash
   # on a control-plane node of the business cluster
   sudo base64 -w 0 /etc/kubernetes/pki/ca.key; echo
   # global cluster
   kubectl get clustercredentials.platform.tkestack.io <credential-name> -o yaml > /tmp/cc-backup.yaml
   kubectl edit clustercredentials.platform.tkestack.io <credential-name>
   # add under caCert:  caKey: <base64-output-from-ca.key>
   ```

3. If `caKey` is present, confirm that the CA on a healthy control-plane node is a valid certificate, then retry the join. Do not rotate the cluster CA because decode failed.

   ```bash
   sudo openssl x509 -in /etc/kubernetes/pki/ca.crt -noout -subject -issuer -dates
   ```

### Cause 6: new-cluster nodes cannot reach the global registry on 11443 or global masters on 6443

1. Test from a new-cluster node:

   ```bash
   curl -k --max-time 5 https://<global-vip>:6443/healthz
   curl -k --max-time 5 -o /dev/null -w '%{http_code}\n' https://<global-domain>:11443/v2/
   getent hosts <global-domain>
   ```

2. Open the ports as permanent rules, not install-time only:
   - TCP 6443 on global must stay reachable from all workload-cluster nodes, workers included, because platform components can be scheduled on workers. Allowing only the workload masters is not supported, and there is no supported external proxy in front of the global API server.
   - TCP 11443 on global must stay reachable when the cluster pulls from the global built-in registry.
   - Global must reach TCP 6443 and 11780 on the workload-cluster control-plane nodes; for a 4.x business cluster these two are the ports needed on that side, and 11781 is not required.
   - Where the node add needs them, TCP 6443, 60080, and 443 to the global VIP.
3. When 11443 cannot be opened, deploy with an external image registry instead of the global built-in one. A local hosts entry that points the platform domain at one global master does not help.

### Cause 7: an IPv6 or dual-stack cluster add did not collect an IPv6 address

Give the new host a real IPv6 address and the same interface layout as its peers, and fill the IPv6 field in the add form. The Kube-OVN mode (overlay or underlay, and the tunnel NIC) has to match the cluster. Skipping the IPv6 field does not add an IPv4-only node to an IPv6-enabled cluster. Before a dual-stack scale-out, plan system IPv6 support, the IPv6 address, routes, NIC, VLAN, bond, and Kube-OVN mode consistent with the existing nodes. Run the `init.sh` script for the same ACP version on the new host before adding it.

```bash
ip -br addr
ip -6 route
sudo bash ./init.sh
```

### Cause 8: Calico CAPI validation requires the configured default interface

1. Confirm the checker and Calico DaemonSet, and identify the namespace that contains `calico-node`:

   ```bash
   kubectl -n cpaas-system get deployment cluster-api-provider-alauda-apiservice -o yaml
   kubectl get ds -A | grep calico-node
   ```

2. When the add-node failure is exactly `找不到对应默认网卡` and the new node has a different valid interface, skip only the network-device checker:

   > **Warning:** This changes node admission validation and the Deployment rollout can briefly interrupt the checker. Apply it only when the default-interface mismatch is confirmed. Rollback: remove the `SKIP_CHECKERS` environment variable or restore its previous value.

   ```bash
   kubectl -n cpaas-system set env deployment/cluster-api-provider-alauda-apiservice SKIP_CHECKERS=VALIDATE_NETWORK_DEVICE
   ```

3. Configure Calico to autodetect the interfaces that actually carry node addresses. Keep every interface used by existing nodes and add the new interface:

   > **Warning:** Updating `calico-node` rolls the networking DaemonSet and can temporarily interrupt Pod networking on each node as its Pod is replaced. Apply it only after confirming the interface names. Rollback: restore the previous `IP_AUTODETECTION_METHOD` value.

   ```bash
   kubectl -n <calico-namespace> set env daemonset/calico-node IP_AUTODETECTION_METHOD='interface=^(bond1|eth0)$'
   ```

4. Add the node again and confirm that the validation passes and Calico selects an address from the intended interface.

## Diagnostic Steps

```bash
# global cluster
kubectl get pods -A | grep cluster-api-provider-alauda
kubectl logs deploy/cluster-api-provider-alauda-apiservice -n cpaas-system --tail=200
```

On the candidate node:

```bash
findmnt -no OPTIONS /var
ls -l /etc/resolv.conf; grep nameserver /etc/resolv.conf
cat /sys/module/apparmor/parameters/enabled 2>/dev/null
timedatectl
ip -br addr
```

- `/var` options include `nosuid` or `nodev`: Cause 1.
- `检查DNS文件` (DNS file check) or `关闭Apparmor` (disable AppArmor), with no `nameserver` in the file that `/etc/resolv.conf` resolves to, or `enabled` not `N`: Cause 2.
- `x509: certificate has expired or is not yet valid`, or a time difference that no cluster node shows: Cause 3.
- License quota exceeded after the add: Cause 4.
- `decode ca cert` at `EnsureJoin`: Cause 5.
- `<global-domain>:11443` or `<global-master>:6443` unreachable from a new-cluster node: Cause 6.
- IPv6-enabled cluster and the add form has no IPv6 address: Cause 7.
- The CAPI checker reports `找不到对应默认网卡` while the new node uses a different valid interface, and Calico's autodetection does not include it: Cause 8.
- `访问镜像仓库地址` (registry access) while the registry port answers from the node: see "Node add check reports the platform image registry unreachable although the registry port is open on ACP".
