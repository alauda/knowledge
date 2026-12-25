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

# Cluster creation fails before the nodes join: setup script, SSH key, validator copy, NIC check, or CPU architecture on ACP

## Issue

Creating a global or business cluster stops before the control-plane nodes join. The setup script fails while preparing the host, the deployment platform returns a 500 error, the create task reports that `ncat` installation failed, or the availability check rejects the nodes with lines such as:

```text
节点可用性检查未通过，无法添加节点到集群下
访问Master端口：<node> 不能访问 <vip>:6443, 原因(126): bash: /usr/local/bin/validator_tmp: 无法执行二进制文件: 可执行文件格式错误
硬件架构不匹配:当前集群镜像仓库支持 amd64 架构，该节点为 arm64 架构
```

(The node availability check did not pass; access to the master port failed with `cannot execute binary file: Exec format error` from `validator_tmp`; hardware architecture mismatch: the current cluster image registry supports amd64, and this node is arm64.)

The NIC check `VALIDATE_NETWORK_DEVICE` can also fail, or the workflow hangs because hosts do not have the interface name typed in the form.

Related articles:

- "Cluster creation stalls at Installing Kubernetes or Initializing: machine-id, default route, overcommit, or runtime" covers creations that get past the node checks.
- "Node add check times out immediately because the cluster exec API returns HTTP 500 on ACP" covers an immediate "check timed out" or HTTP 500 from global.
- "Node add availability check and preflight failures on ACP" covers adding a node to a cluster that already exists.

## Root Cause

### Cause 1: the setup script fails because /etc/resolv.conf is immutable

The platform setup script stops while preparing the host, and editing the script by hand does not get it further. `lsattr /etc/resolv.conf` shows the immutable (`i`) attribute, so the script cannot write the file.

### Cause 2: the deployment platform returns a 500 error when the cluster is added with an SSH key

On ACP 4.2.5, adding a cluster with key-based SSH authentication returns a 500 error. Key-based addition is a known defect of 4.2.5.

### Cause 3: ncat installation failed, or validator_tmp: cannot execute binary file: Exec format error

The platform copies small helper binaries (`ncat`, and the validator that runs the checks as `/usr/local/bin/validator_tmp`) to each node. When that copy does not complete, the node checks fail in misleading ways:

- The create task reports that `ncat` installation failed. A packet capture on the node and on the `cluster-api-provider-alauda-apiservice` Pod shows the global side sending FIN and closing the transfer. A `TYPE_INSTALL_NCAT` skip does not bypass it. Copying the validator with `scp` from the node that hosts the provider fails as well, while `sftp` of the same bytes succeeds.
- The node add keeps failing although the network checks pass, and running `/usr/local/bin/validator_tmp` on the node fails. `file` reports the binary as `data`, and it is far smaller than a good copy (for example 6.5 MB against about 15 MB). Every check that runs the validator then reports a network failure, so the screen looks like a network problem: the registry line, `dial tcp <vip>:6443: connect: connection refused` from global, and `原因(126)` (reason 126) for the node's own ports 6443, 2379, and 2380.

The truncation is more likely across data centers or over higher-latency links. A provider image that fixes the upload is available from Alauda support.

### Cause 4: VALIDATE_NETWORK_DEVICE network card check failed

From ACP 4.1 onward the node-add phase runs `VALIDATE_NETWORK_DEVICE` and does not change the NIC. The check fails when management traffic and Pod traffic use different cards, or when the card name on the host is not the name typed in the form, for example when the precheck still demands `bond0`. The check is a gate only.

### Cause 5: one NIC name was configured for every node

The create form was given a single interface name. Hosts whose interfaces do not use that name never join, and the workflow hangs. The product can store a different interface name on each node.

### Cause 6: hardware architecture mismatch: the registry supports amd64, the node is arm64

Adding an ARM node fails the system architecture check with `硬件架构不匹配:当前集群镜像仓库支持 amd64 架构，该节点为 arm64 架构`. The global cluster was installed from the x86-only package, so its registry serves only amd64 images. The rule is:

- An amd64 single-architecture cluster accepts only amd64 nodes, and an ARM64 single-architecture cluster accepts only ARM64 nodes.
- Both architectures can join only a cluster whose architecture shows as `hybrid`, built from the heterogeneous (multi-architecture) package, with ARM64 platform component images in the registry.

Within a heterogeneous deployment, x86 masters with ARM (Kunpeng) workers are a supported layout, provided every OS meets the product baseline. A heterogeneous ACP 3.18 environment can still fail a workload cluster when one arm64 image, for example `ait/kube-node:v1.30.4`, is missing from the registry.

## Resolution

### Cause 1: the setup script fails because /etc/resolv.conf is immutable

> **Warning:** `chattr -i` removes protection that someone set on purpose, often to stop DHCP or NetworkManager from rewriting DNS settings. Run it only when `lsattr` shows `i` on `/etc/resolv.conf` and the setup script is the step that fails. Confirm the file content is what the node should use. Rollback: `sudo chattr +i /etc/resolv.conf` after the installation, if your site policy requires it.

```bash
lsattr /etc/resolv.conf
sudo chattr -i /etc/resolv.conf
lsattr /etc/resolv.conf
```

Run the unmodified setup script again; the deployment continues once the attribute is removed.

### Cause 2: the deployment platform returns a 500 error when the cluster is added with an SSH key

On 4.2.5, add the cluster with user name and password authentication instead of a key. The cluster then deploys normally.

### Cause 3: ncat installation failed, or validator_tmp: cannot execute binary file: Exec format error

1. Check the file on the node before changing anything on global:

   ```bash
   file /usr/local/bin/validator_tmp
   ls -lh /usr/local/bin/validator_tmp
   /usr/local/bin/validator_tmp mock get -u 'https://<node>:6443'
   ```

   `data` instead of an ELF executable, a size well below that of a good copy, or `cannot execute binary file: Exec format error` from the `mock get` call confirms the truncated binary.

2. Copy a complete validator onto the node with a transfer that completes (`sftp` where `scp` from the provider node does not), using the build for the node's architecture (`validator-aarch64` on ARM), verify it, and make the copy immutable so that an incomplete rewrite cannot replace it during the install.

   > **Warning:** `chattr +i` makes `/usr/local/bin/validator_tmp` immutable. A later install or upgrade cannot replace that file until the attribute is cleared, and a wrong binary pinned this way keeps breaking the check. Compare the checksum with the source file before setting it. Rollback: `sudo chattr -i /usr/local/bin/validator_tmp`.

   ```bash
   # on the node that runs cluster-api-provider-alauda-apiservice: md5sum of the source build
   # on the target node, after the copy to /usr/local/bin/validator_tmp
   sudo chmod +x /usr/local/bin/validator_tmp
   md5sum /usr/local/bin/validator_tmp
   sudo chattr +i /usr/local/bin/validator_tmp
   ```

3. Remove any `TYPE_INSTALL_NCAT` skip you added, then run the node add again. After the node is in the cluster, clear the immutable attribute.
4. If the copy cannot be completed, the checks that depend on the validator can be skipped on global until a fixed provider image is in place.

   > **Warning:** This turns off five availability checks for every later node add on this global and restarts the provider. Use it only when `validator_tmp` on the node is confirmed truncated and the manual network tests from the node pass. The value replaces any existing list. Rollback: `kubectl -n cpaas-system set env deployment/cluster-api-provider-alauda-apiservice SKIP_CHECKERS-`.

   ```bash
   kubectl -n cpaas-system set env deployment/cluster-api-provider-alauda-apiservice \
     SKIP_CHECKERS=VALIDATE_PLATFORM_URL,VALIDATE_REGISTRY_ADDR,VALIDATE_CONNECT_MASTER_PORT,VALIDATE_CONNECT_CLUSTER_ADDRESS,VALIDATE_SSH_CONNECTION
   ```

   With the skip in place, `EnsurePrepareNode` succeeds and the node is added.

### Cause 4: VALIDATE_NETWORK_DEVICE network card check failed

1. Prefer fixing the input: type each host's real interface name (Cause 5). When the check still blocks adding a node to an existing cluster, skip it on the provider on global.

   > **Warning:** `SKIP_CHECKERS=VALIDATE_NETWORK_DEVICE` disables the NIC-name gate for every later add, and changing the environment restarts the provider Deployment. A node can then join on an interface the CNI is not using, and its Pods have no working tunnel. Set it only together with the Kube-OVN annotation in step 2. The value replaces any existing `SKIP_CHECKERS` list, so include the names already set, comma-separated. Rollback: `kubectl -n cpaas-system set env deployment/cluster-api-provider-alauda-apiservice SKIP_CHECKERS-`.

   ```bash
   kubectl get deploy -A | grep -E 'tke-platform-api|cluster-api-provider-alauda-apiservice'
   kubectl -n cpaas-system set env deployment/cluster-api-provider-alauda-apiservice --list | grep SKIP_CHECKERS || true
   kubectl -n cpaas-system set env deployment/cluster-api-provider-alauda-apiservice SKIP_CHECKERS=VALIDATE_NETWORK_DEVICE
   ```

2. For Kube-OVN, after the node object exists, pin the tunnel card:

   ```bash
   kubectl annotate node <node-name> ovn.kubernetes.io/tunnel_interface=<nic-name> --overwrite
   ```

   Calico clusters do not use that annotation; set the Calico interface autodetection instead.

3. When the check blocks the creation of a new cluster, the skip is a setting of the `alauda-manager` component on global, not the variable above; contact Alauda support with the check output.

### Cause 5: one NIC name was configured for every node

Either recreate the cluster and type each host's real interface name on that node's row, or rename the host interface to the single name already saved and recreate. A form value of `bond0` on a host that only has `eth0` does not pass.

```bash
ip -br link
ip -br addr
```

Use the name that holds the node IP you typed into the form. When the form has an `Overlay` network interface field, put the same name there; on ACP 4.3.1 a configuration that reported an invalid network interface is accepted after that.

### Cause 6: hardware architecture mismatch: the registry supports amd64, the node is arm64

1. Check which package the platform was installed from, and whether the registry holds arm64 images for the components the add needs:

   ```bash
   # from a machine with access to the platform registry
   skopeo inspect --raw docker://<registry-host>/ait/kube-node:<version> | grep -o '"architecture": *"[a-z0-9]*"'
   ```

2. On an x86-only installation, do not add ARM nodes until the platform has been moved to a heterogeneous setup with dual-architecture images, as described in the download documentation of your version.
3. On a heterogeneous installation with an arm64 image missing, upload the heterogeneous package images to the registry again. Check the free space of the extraction directory first; extraction fails when the disk is too small.

   ```bash
   df -h <directory-for-the-package>
   ```

## Diagnostic Steps

On the global cluster, read the phase text before changing nodes:

```bash
kubectl get cls
kubectl get cls <cluster-name> -o yaml | grep -n -E 'Ensure|phase:|reason:|message:'
kubectl get pods -A | grep cluster-api-provider-alauda
kubectl logs deploy/cluster-api-provider-alauda-apiservice -n cpaas-system --tail=200
```

On the node being installed:

```bash
lsattr /etc/resolv.conf
file /usr/local/bin/validator_tmp
ip -br link
uname -m
```

- The setup script stops, and `lsattr` shows `i` on `/etc/resolv.conf`: Cause 1.
- HTTP 500 when the cluster is added with an SSH key on 4.2.5: Cause 2.
- `ncat` installation failed, `Exec format error` or `原因(126)` in any check line, or `file` reports `data` for `validator_tmp`: Cause 3.
- `VALIDATE_NETWORK_DEVICE` fails: Cause 4. Hosts with a different interface name than the form never join: Cause 5.
- `硬件架构不匹配` (hardware architecture mismatch): Cause 6.
- Every node step shows success and the cluster stays at `EnsureWaitClusterModuleReady`: see "Cluster creation stuck at EnsureWaitClusterModuleReady, ChartDownloading, or plugins that never become ready on ACP".
