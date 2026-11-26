---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.0"
  - "4.1"
  - "4.2"
  - "4.3"
---

# Node image pull fails with x509 or port 80 refused after the containerd binary or config.toml changes on ACP

## Issue

Pods on a node fail with `ErrImagePull` or `ImagePullBackOff` against the platform image registry, or platform components on the node do not start because their images cannot be pulled. The node's runtime was changed beforehand: Docker was installed, `/etc/containerd/config.toml` was edited by hand, or the node was rebooted after a kernel upgrade. Typical errors:

- `tls: failed to verify certificate: x509: cannot validate certificate for ...`, and `containerd --version` prints `containerd containerd.io 1.6.24 ...`.
- `x509: certificate signed by unknown authority` on a platform image after a Harbor `registry.mirrors` block was added to `config.toml`; platform inspection fails because nodes cannot pull from the global image registry.
- After a reboot, `Head "http://<registry>/v2/.../manifests/<tag>": dial tcp <registry-ip>:80: connect: connection refused`.

| Signature | Cause |
| --- | --- |
| `x509: cannot validate certificate for`, and the node's containerd is not the platform binary (for example `containerd containerd.io 1.6.24`) | Cause 1 |
| `config.toml` has a hand-added `registry.mirrors` block; platform image pulls fail with `x509: certificate signed by unknown authority` | Cause 2 |
| After a kernel upgrade and reboot, pulls over HTTP port 80 are refused while HTTPS on 443 works | Cause 3 |

Related articles: [nerdctl push to the platform registry fails because of a wildcard hosts.toml host or --insecure-registry on ACP](nerdctl_push_to_the_platform_registry_fails_because_of_a_wildcard_hosts.toml_host_or_--insecure-registry_on_ACP.md) covers push failures from the node.

## Root Cause

### Cause 1: a Docker install overwrote the platform containerd binaries

Installing Docker CE brings its own `containerd` package (`containerd.io`) and can overwrite the containerd binaries the platform installed in `/usr/bin`. The node then runs a containerd build that is not the platform's, and pulls from the platform registry fail with `x509: cannot validate certificate for`. The registry itself is answering: a manual pull on the node can still succeed, and `config.toml` can look normal (it still has `config_path = "/etc/containerd/certs.d"`, and extra runtimes such as `nvidia` are intact). The version line `containerd containerd.io ...` and a checksum that differs from a healthy node identify this cause. Uninstalling Docker and copying the platform binaries back restores the pulls.

If the containerd binary matches a healthy node and only `/etc/containerd/certs.d/<registry>:<port>/hosts.toml` is missing, the cause is registry trust, not the binary; see [Harbor or registry image pull fails with x509 certificate signed by unknown authority or certificate has expired](Harbor_or_registry_image_pull_fails_with_x509_certificate_signed_by_unknown_authority_or_certificate_has_expired.md).

### Cause 2: a hand edit of config.toml dropped trust in the global platform registry

A custom `[plugins."io.containerd.grpc.v1.cri".registry.mirrors]` section was added to `/etc/containerd/config.toml` (for example a Harbor mirror on an `http://` NodePort endpoint and a `docker.io` mirror), while the platform's `config_path = "/etc/containerd/certs.d"` was also present. After that, the platform registry is no longer trusted and a manual pull of a platform image fails:

```text
DEPRECATION: The 'mirrors' property of '[plugins."io.containerd.grpc.v1.cri".registry]' is deprecated since containerd v1.5 and will be removed in containerd v2.1. Use 'config_path' instead.
ctr: failed to resolve reference "<global-registry>/3rdparty/<image>:<tag>": failed to do request: Head "https://<global-registry>/v2/3rdparty/<image>/manifests/<tag>": tls: failed to verify certificate: x509: certificate signed by unknown authority
```

Upstream containerd also rejects a CRI registry configuration that sets `mirrors` together with `config_path` (`mirrors cannot be set when config_path is provided`) and then does not load the CRI plugin that kubelet uses. A `config.toml` regenerated with `containerd config default` drops `config_path` and gives the same x509 error. Restoring the platform `config.toml` brings back the pulls, and the platform components on the node start.

A per-registry `/etc/containerd/certs.d/<registry>:<port>/hosts.toml`, which the platform's `config_path` already loads, does not change `config.toml` and is the supported way to add trust for one registry.

### Cause 3: after a kernel upgrade and reboot, HTTP port 80 pulls are refused

After the nodes are rebooted, images cannot be pulled. kubelet logs show:

```text
ErrImagePull: failed to pull and unpack image "<registry>/<project>/<image>:<tag>": failed to resolve reference "<registry>/<project>/<image>:<tag>": failed to do request: Head "http://<registry>/v2/<project>/<image>/manifests/<tag>": dial tcp <registry-ip>:80: connect: connection refused
```

followed by `Error syncing pod, skipping` with `failed to "StartContainer" ... with ErrImagePull`. A kernel minor-version upgrade had been applied before the reboot (for example on openEuler 20.03 SP4, aarch64). The upgrade is suspected of changing the host's security or network-stack policy so that pulls over HTTP port 80 are refused; this has not been confirmed. Pulling over HTTPS on port 443, by adding `:443` to the registry domain in the image reference, restores the pulls.

## Resolution

### Cause 1

1. On the failing node, compare the containerd binary with a healthy node of the same platform version and CPU architecture, and check whether Docker is installed:

   ```bash
   containerd --version
   systemctl is-active docker || true
   rpm -qa 2>/dev/null | grep -Ei '^(docker|containerd\.io)' || dpkg -l 2>/dev/null | grep -Ei 'docker|containerd\.io'
   sha256sum /usr/bin/containerd /usr/bin/kubelet /usr/bin/runc
   ```

   Continue only when the checksums differ from the healthy node and Docker is present. If they match, see the x509 article linked above.

2. Drain the node, keep copies of the current binaries, stop the runtime, and uninstall Docker. Uninstall before copying: removing the Docker packages deletes the files they own, which can include `/usr/bin/containerd` and `/usr/bin/runc`. Stop kubelet and containerd first, because overwriting a running `containerd` executable fails with `Text file busy`.

   > **Warning:** Impact: no container can be created, started, or stopped on the node until kubelet and containerd run again, and stopping Docker stops every container that runs under `dockerd`. With the containerd unit's `KillMode=process` (check `systemctl show containerd -p KillMode`), containers already running under `containerd-shim` keep running; with `control-group` or `mixed`, stopping containerd stops them too. Precondition: only when the checksums differ and Docker is installed; the node is drained; do it in a maintenance window. Rollback: copy the saved files from `/root/bin-backup` back to `/usr/bin` and start the services.

   ```bash
   kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
   mkdir -p /root/bin-backup
   cp -a /usr/bin/containerd /usr/bin/kubelet /usr/bin/runc /root/bin-backup/
   systemctl stop kubelet containerd
   systemctl disable --now docker docker.socket || true
   rpm -qf /usr/bin/containerd /usr/bin/runc
   ```

   Remove the Docker packages with the package tool that installed them (for example `yum remove <docker-packages>` for the packages that the healthy node does not have).

3. From a healthy node, copy the platform binaries to the drained node:

   ```bash
   for i in ctd-decoder containerd-shim-runc-v2 ctr containerd-shim crictl containerd-shim-runc-v1 critest containerd-stress runc containerd kubelet kubectl
   do
     scp /usr/bin/$i root@<node>:/usr/bin
   done
   ```

4. On the node, confirm that the checksums match the healthy node and that no Docker copy is left earlier in `PATH`, then start the runtime and uncordon:

   ```bash
   sha256sum /usr/bin/containerd /usr/bin/kubelet /usr/bin/runc
   which -a runc containerd
   systemctl start containerd
   systemctl start kubelet
   kubectl uncordon <node>
   crictl pull <registry-host>:<port>/<project>/<repository>:<tag>
   ```

   `which -a` must not list a copy in `/usr/local/bin`; if it does, see [Docker installed on a containerd node replaced the runtime binaries on ACP](Docker_installed_on_a_containerd_node_replaced_the_runtime_binaries_on_ACP.md). The success check is a `crictl pull` (the path kubelet uses) of the image that failed with `x509: cannot validate certificate for`.

### Cause 2

1. Compare `/etc/containerd/config.toml` with the same file on a node that still pulls from the global registry, and read the containerd log:

   ```bash
   grep -n -i harbor /etc/containerd/config.toml
   grep -n 'registry.mirrors\|config_path' /etc/containerd/config.toml
   journalctl -u containerd --since "1 hour ago" | grep -iE 'failed to load plugin|mirrors cannot be set' || true
   crictl pull <global-registry>/3rdparty/<image>:<tag>
   ```

   Use `crictl pull` for the decisive check: it goes through the CRI plugin that kubelet uses. `ctr images pull` does not read `/etc/containerd/certs.d` unless it is given `--hosts-dir /etc/containerd/certs.d`, so an x509 from `ctr` alone does not prove the CRI configuration is wrong.

2. Only when the file contains a hand-added registry block and platform images no longer pull, restore the platform `config.toml`. Take the copy (here `/root/config.toml.platform`) from a healthy node of the same role and platform version. Do not generate a replacement with `containerd config default`.

   > **Warning:** Impact: while containerd restarts, kubelet cannot create, start, or stop containers, and the node can report `NotReady`. Running containers keep running only when the unit's `KillMode` is `process` (check `systemctl show containerd -p KillMode`). Precondition: the node is drained, the current `config.toml` and `/etc/containerd/certs.d` are copied aside, and the replacement comes from a node that pulls from the global registry. Rollback: restore the copies and restart containerd again.

   ```bash
   cp -a /etc/containerd/config.toml /root/config.toml.bak
   cp -a /etc/containerd/certs.d /root/certs.d.bak
   kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
   cp /root/config.toml.platform /etc/containerd/config.toml
   systemctl restart containerd
   kubectl uncordon <node>
   ```

3. Platform components on the node start once they can pull. To trust an additional registry, follow "How to trust an insecure image registry?" in the ACP documentation for managed clusters; on containerd with `config_path`, that adds a `hosts.toml` under `/etc/containerd/certs.d` instead of `registry.mirrors` blocks.

### Cause 3

1. Confirm the kernel change and that HTTP port 80 is refused while HTTPS on 443 answers:

   ```bash
   journalctl -u kubelet --since "1 hour ago" | grep -E 'dial tcp .*:80: connect: connection refused' | tail -5
   uname -a
   curl -sv --connect-timeout 10 http://<registry-domain>/v2/
   curl -sv --connect-timeout 10 https://<registry-domain>/v2/
   ```

2. Pull over HTTPS with the port in the reference:

   ```bash
   crictl pull <registry-domain>:443/<project>/<repository>:<tag>
   ```

3. After that pull succeeds, change the affected workload images to the `<registry-domain>:443/...` form (retag the images in that form where they are built), so later pulls use the same path. A workload that keeps the reference without the port keeps using the refused HTTP path.

   > **Warning:** Impact: changing the image reference rolls out new Pods of the workload. Precondition: the `crictl pull` of step 2 succeeded on the affected nodes. Rollback: set the previous image reference again.

   ```bash
   kubectl set image deploy/<deploy> -n <namespace> <container>=<registry-domain>:443/<project>/<repository>:<tag>
   ```

## Diagnostic Steps

1. Record the exact error line, whether Docker is installed, and whether a healthy node pulls the same reference:

   ```bash
   containerd --version
   systemctl is-active docker || true
   crictl pull <registry-host>:<port>/<project>/<repository>:<tag>
   ```

2. `x509: cannot validate certificate for` with a containerd binary whose version line starts with `containerd containerd.io` or whose checksum differs from a healthy node selects Cause 1. An x509 with a matching binary and a missing `hosts.toml` is the x509 article linked under Cause 1.

3. A hand-added `registry.mirrors` block in `config.toml`, or a `mirrors cannot be set when config_path is provided` line in the containerd log, together with failing platform pulls, selects Cause 2.

4. A reboot after a kernel minor upgrade, with `dial tcp <registry-ip>:80: connect: connection refused` on an `http://` manifest request and `curl https://<registry-domain>/v2/` answering, selects Cause 3.

5. A pull that ends in `i/o timeout` rather than a certificate or connection-refused error is a network path problem; see [Image registry or Harbor unreachable or slow because of firewall rules, blocked ports, or the network path](Image_registry_or_Harbor_unreachable_or_slow_because_of_firewall_rules_blocked_ports_or_the_network_path.md). If the overwritten node is a control-plane node and etcd or kube-apiserver crash-loops, see [etcd and kube-apiserver do not start on a master after runc or containerd is replaced on ACP](etcd_and_kube-apiserver_do_not_start_on_a_master_after_runc_or_containerd_is_replaced_on_ACP.md).
