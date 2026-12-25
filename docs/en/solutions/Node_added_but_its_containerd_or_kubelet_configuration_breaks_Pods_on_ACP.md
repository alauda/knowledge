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
---

# Node added, but its containerd or kubelet configuration breaks Pods on ACP

## Issue

A node has been added and its object exists, but Pods on it do not start, while the same Pods run on the older nodes. Typical reports: scale-out is stuck at `EnsureNodeReady` with kubelet errors while the network is fine; OVN components go into `CrashLoopBackOff` after an openEuler node is added; `FailedCreatePodSandBox`; two components on the new nodes cannot pull images; image pulls fail with `x509` after containerd was edited; the new nodes have no `nerdctl`. Typical first events on the node:

```text
Failed to create pod sandbox: rpc error: code = Unknown desc = failed to create containerd task: failed to create shim task: OCI runtime create failed: runc create failed: expected cgroupsPath to be of format "slice:prefix:name" for systemd cgroups, got "/kubepods/burstable/pod<uid>/<id>" instead: unknown
failed to resolve runtime path: runtime "io.containerd.runtime.v1.linux" binary not installed "containerd-shim-v1-linux": file does not exist
x509: certificate signed by unknown authority
failed to unmount /var/lib/containerd/tmpmounts/containerd-mount<id>: ... device or resource busy: unknown
```

The common thread is a node-local configuration (containerd `config.toml`, the kubelet cgroup driver, host security software) that differs from the nodes that work.

Related articles: "Container runtime conflicts on ACP nodes: Docker, podman, docker-runc, and overwritten runtime binaries" covers Docker or podman on a containerd node; "Node install steps fail after the availability check: EnsureInitOrJoin, EnsureContainerRuntime, or EnsureNodeReady" covers a node that never finishes joining.

## Root Cause

### Cause 1: SystemdCgroup in containerd does not match the kubelet cgroup driver

The containerd runc option `SystemdCgroup` decides which cgroup driver runc uses, and it has to match the `cgroupDriver` of kubelet. When they differ, Pods on the node fail in one of two directions:

- After an openEuler node is added, `ovs-ovn`, `kube-ovn-cni`, and other OVN Pods on that node go into `CrashLoopBackOff`, and application Pods cannot be created. The OVN components are not at fault. The node's `/etc/containerd/config.toml` lacks `SystemdCgroup = true` under the runc options, so runc uses the cgroupfs driver while kubelet is configured with `cgroupDriver: systemd`.
- On ACP 3.18, after an earlier migration from Docker to containerd, newly added compute nodes stay at `EnsureNodeReady` with kubelet errors while the network is fine, and it happens again on the next scale-out. The containerd configuration of the new nodes differs from the existing nodes in the `SystemdCgroup` setting. The Pod events on the new node repeat:

  ```text
  Warning  FailedCreatePodSandBox  kubelet  Failed to create pod sandbox: rpc error: code = Unknown desc = failed to create containerd task: failed to create shim task: OCI runtime create failed: runc create failed: expected cgroupsPath to be of format "slice:prefix:name" for systemd cgroups, got "/kubepods/burstable/pod<uid>/<id>" instead: unknown
  ```

  Here runc on the new node runs with systemd cgroups, while kubelet hands it a cgroupfs-style path.

The same runc text is also produced by a new node that got containerd in a cluster whose nodes run Docker; that case is Cause 5 of "Container runtime conflicts on ACP nodes: Docker, podman, docker-runc, and overwritten runtime binaries".

### Cause 2: FailedCreatePodSandBox: runtime "io.containerd.runtime.v1.linux" binary not installed "containerd-shim-v1-linux"

Pods on one node fail with:

```text
Failed to create pod sandbox: ... failed to create containerd task: failed to start shim: failed to resolve runtime path: runtime "io.containerd.runtime.v1.linux" binary not installed "containerd-shim-v1-linux": file does not exist
```

The containerd configuration on that node differs from the configuration on healthy nodes and points the sandbox at the legacy v1 runtime, whose shim is not installed.

### Cause 3: x509: certificate signed by unknown authority after config.toml was replaced with containerd defaults

Installing a plugin (for example ConnectorsCore) fails on one node with:

```text
Failed to pull image "<registry>/3rdparty/k8scsi/csi-node-driver-registrar:<tag>": ... tls: failed to verify certificate: x509: certificate signed by unknown authority
```

Someone ran `containerd config default | sudo tee /etc/containerd/config.toml` on the node. That replaced the configuration the platform deployed, including its settings for the platform image registry.

### Cause 4: failed to unmount /var/lib/containerd/tmpmounts/...: device or resource busy because of a security agent

After nodes are added, some components cannot pull images on the new nodes, and a plugin such as the NFS CSI plugin stays installing. A manual `ctr -n k8s.io image import` on an affected node fails with:

```text
ctr: failed to extract layer sha256:<digest>: failed to unmount /var/lib/containerd/tmpmounts/containerd-mount<id>: failed to unmount target /var/lib/containerd/tmpmounts/containerd-mount<id>: device or resource busy: unknown
```

An endpoint detection and response (EDR) agent installed on those nodes (for example `edr_agent.service`) treats containerd's layer extraction and the `tmpmounts` mount and unmount as suspicious and locks the files.

### Cause 5: nerdctl is missing on nodes added by scale-out

Nodes added by scale-out have no `nerdctl`, while nodes from the first installation do. The scale-out flow does not deploy some tools, `nerdctl` among them. It does not affect normal use of the node.

## Resolution

Compare the failing node with a healthy node of the same cluster, OS, and version, called the healthy node below.

### Cause 1: SystemdCgroup in containerd does not match the kubelet cgroup driver

1. Compare the runc options with the healthy node and with the kubelet cgroup driver:

   ```bash
   grep -n -A3 'runtimes.runc.options' /etc/containerd/config.toml
   grep -n cgroupDriver /var/lib/kubelet/config.yaml
   ```

2. Make the new node's `SystemdCgroup` value the same as on the healthy nodes. Either edit the section, or copy the healthy node's `config.toml` as in Cause 2.

   > **Warning:** Restarting containerd interrupts container management on that node for a few seconds, and Pods that start during the restart fail and retry. Do it on the new node before it carries workloads, or in a maintenance window. Apply only when this node's `SystemdCgroup` value differs from the healthy nodes of the same cluster. Back up the file first; rollback is restoring it and restarting containerd again.

   ```bash
   sudo cp /etc/containerd/config.toml /etc/containerd/config.toml.bak
   sudo vi /etc/containerd/config.toml
   sudo systemctl restart containerd
   kubectl -n kube-system get pods -o wide | grep <node-name> | grep -E 'ovs-ovn|kube-ovn-cni'
   ```

   For the openEuler case, the section to add is (use the value the healthy nodes have):

   ```toml
   [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
     SystemdCgroup = true
   ```

3. The OVN components recover after the restart. If they stay in `CrashLoopBackOff`, delete the Pods once so they start under the corrected runtime.

### Cause 2: FailedCreatePodSandBox: runtime "io.containerd.runtime.v1.linux" binary not installed "containerd-shim-v1-linux"

1. Copy the healthy node's `/etc/containerd/config.toml` to `/tmp/config.toml.good` on the failing node, then compare:

   ```bash
   grep -n -E 'runtime_type|runtime.v1.linux|default_runtime_name' /etc/containerd/config.toml
   diff /tmp/config.toml.good /etc/containerd/config.toml
   ```

2. Bring the file in line with the healthy node.

   > **Warning:** Replacing `/etc/containerd/config.toml` and restarting containerd affects every Pod on the node: running containers keep running, but new sandboxes and image pulls fail until containerd is back. Apply only when the diff shows the v1 runtime or another divergence from healthy nodes of the same OS and version. Keep the old file; rollback is restoring it and restarting containerd.

   ```bash
   sudo cp /etc/containerd/config.toml /etc/containerd/config.toml.bak
   sudo cp /tmp/config.toml.good /etc/containerd/config.toml
   sudo systemctl restart containerd
   kubectl get pods -A -o wide --field-selector spec.nodeName=<node-name> | grep -v Running
   ```

### Cause 3: x509: certificate signed by unknown authority after config.toml was replaced with containerd defaults

1. Confirm that the platform's registry settings are gone from the file:

   ```bash
   grep -n -E 'config_path|registry' /etc/containerd/config.toml
   diff /tmp/config.toml.good /etc/containerd/config.toml
   ```

2. Restore the configuration the platform deployed, from a backup of that node or from a healthy node of the same OS and version, with the same backup, copy, and restart steps (and the same warning) as in Cause 2.
3. Image pulls from the platform registry work again once the platform's configuration is back.

### Cause 4: failed to unmount /var/lib/containerd/tmpmounts/...: device or resource busy because of a security agent

1. Look for security software on the new nodes:

   ```bash
   systemctl list-units --type=service | grep -i -E 'edr|agent|av'
   sudo journalctl -u containerd -n 100 --no-pager | grep -i -E 'unmount|busy'
   ```

2. Security software that conflicts with Kubernetes generally has to be uninstalled from the node. If it is mandatory, stop it, let the Pods start, and enable it again, accepting that later Pod restarts can fail the same way.

   > **Warning:** Stopping the EDR agent removes that host protection while it is stopped. Agree it with the security owner, do it only on nodes that show the `device or resource busy` extraction error, and start it again afterwards.

   ```bash
   sudo systemctl stop edr_agent.service
   kubectl delete pod -n <namespace> <pod-that-failed-to-pull>
   sudo systemctl start edr_agent.service
   ```

### Cause 5: nerdctl is missing on nodes added by scale-out

Copy the binary from a node of the initial installation with the same architecture:

```bash
# on a node that has it
scp /usr/bin/nerdctl root@<new-node>:/usr/bin/nerdctl
# on the new node
nerdctl --version
```

## Diagnostic Steps

Read the first sandbox or pull error on the node, then compare the node-local configuration with a healthy node of the same OS and version:

```bash
kubectl get pods -A -o wide --field-selector spec.nodeName=<node-name> | grep -v Running
kubectl describe pod -n <namespace> <pod-on-new-node> | sed -n '/Events/,$p'
# on the new node and on a healthy node
sudo containerd config dump | grep -E 'SystemdCgroup|runtime_type|config_path'
grep -E 'cgroupDriver' /var/lib/kubelet/config.yaml
md5sum /etc/containerd/config.toml
```

- `expected cgroupsPath to be of format "slice:prefix:name"`, or OVN Pods crashing only on the new node, and `SystemdCgroup` differs from the healthy node: Cause 1. If the cluster's existing nodes run Docker and the new node got containerd, see Cause 5 of "Container runtime conflicts on ACP nodes: Docker, podman, docker-runc, and overwritten runtime binaries" instead.
- `io.containerd.runtime.v1.linux` / `containerd-shim-v1-linux`: Cause 2.
- `x509: certificate signed by unknown authority` on one node only, after a `config.toml` change, while other nodes pull the same image: Cause 3.
- `device or resource busy` while extracting a layer, with a security agent running on the node: Cause 4.
- No `nerdctl` on scale-out nodes: Cause 5.
