---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.1"
  - "4.2"
  - "4.3"
---

# Cluster creation stalls at Installing Kubernetes or Initializing: machine-id, default route, overcommit, or runtime

## Issue

The nodes of a new global or business cluster passed the availability check, and creation then stops while Kubernetes is installed, or the create page does not offer what is expected:

- The progress stays on "Installing Kubernetes" for an hour.
- The installer logs `cpaas-installer wait global cluster ready, status[Initializing]` for a long time, and `kubectl get cls` (run against the global cluster) shows the new cluster in `Initializing`.
- Nothing listens on 6443 on the first control-plane node (`ss -lntp | grep 6443` is empty), although `/etc/kubernetes/manifests/` already contains the static Pod files.
- The Pod CIDR and Service CIDR are dual-stack, but the API server address field takes only one IPv4 address, and new Services get only one ClusterIP family.
- The `cri-docker` feature switch is enabled, and the create page still offers no Docker runtime.

Related articles: "Cluster creation fails before the nodes join: setup script, SSH key, validator copy, NIC check, or CPU architecture on ACP" covers failures at the node checks; "Node install steps fail after the availability check: EnsureInitOrJoin, EnsureContainerRuntime, or EnsureNodeReady" covers join and CNI failures of individual nodes.

## Root Cause

### Cause 1: Installing Kubernetes stalls because /etc/machine-id is missing

On an ACP 4.1.3 deployment the progress stays on "Installing Kubernetes". `cluster-api-provider-alauda` cannot read `nodeInfo.machineID` for the node when it writes back the machine resource, because the node (Kylin V10 SP3) has no `/etc/machine-id` file. Nodes built from the same OS image usually share the problem.

### Cause 2: no default routes found / cannot use "0.0.0.0" as the bind address for the API Server

During a fresh ACP 4.3.2 installation, `kubectl get cls global -o yaml` contains:

```text
no default routes found in /proc/net/route or /proc/net/ipv6_route
cannot use "0.0.0.0" as the bind address for the API Server
```

The nodes have no default route, so kube-apiserver cannot choose an address to advertise, and the cluster stays `Initializing`.

### Cause 3: Failed to start ContainerManager: invalid kernel flag: vm.overcommit_memory

`ss -lntp | grep 6443` stays empty, and the kubelet log names the reason:

```text
Failed to start ContainerManager err="invalid kernel flag: vm.overcommit_memory, expected value: 1, actual value: 0"
```

With `protectKernelDefaults: true` in the kubelet configuration, kubelet only verifies the kernel flags it requires and stops when one differs; it does not change them. With `protectKernelDefaults: false` it sets them itself. Setting `vm.overcommit_memory` to `1` is enough for the initialization to finish, including on a single-node business cluster.

### Cause 4: the API server field shows only IPv4 on a dual-stack cluster

The create page has a single API server address. `controlPlaneEndpoint` is one IP or one DNS name, and it does not get an IPv6 VIP because the Pod and Service CIDRs are dual-stack. This is expected. Services created without an explicit policy come up with `ipFamilyPolicy: SingleStack` and only one ClusterIP family, which is the upstream Kubernetes default; IPv6 for Pods and Services is otherwise unaffected.

### Cause 5: the Docker runtime is not offered when creating a cluster after cri-docker was enabled

The global and business clusters use Docker, the `cri-docker` feature switch is enabled, and the create page still offers no Docker runtime, also with Kubernetes 1.25 selected. The feature switch change has not yet synchronized to the platform.

## Resolution

### Cause 1: Installing Kubernetes stalls because /etc/machine-id is missing

Apply only when the file is absent or empty on the stuck node:

```bash
ls -l /etc/machine-id
cat /etc/machine-id
sudo systemd-machine-id-setup
cat /etc/machine-id
```

`systemd-machine-id-setup` writes a new ID when none exists. The initialization then moves to the next step. Check every node built from the same OS image, not only the first one that stalled, and make sure the IDs differ between nodes.

### Cause 2: no default routes found / cannot use "0.0.0.0" as the bind address for the API Server

Give every node a default route through its node network gateway, then let the installation continue.

> **Warning:** Adding a default route changes where all off-subnet traffic leaves the host. A wrong gateway or interface can cut your SSH session if you are connected from another subnet. Apply it from a console or from the same subnet. Rollback: `sudo ip route del default via <gateway>`. Also add the route to the persistent network configuration (NetworkManager connection or ifcfg file), or it is gone after a reboot.

```bash
ip route show default
ip -6 route show default
sudo ip route add default via <gateway> dev <nic>
ip route show default
# global cluster, or the installer's bootstrap cluster during a global installation
kubectl get cls global -o yaml | grep -n -E 'default route|bind address|phase:'
```

The installation progresses once default routes exist on all nodes.

### Cause 3: Failed to start ContainerManager: invalid kernel flag: vm.overcommit_memory

Confirm the kubelet message first, then set the flag persistently. If the message names a different flag, set the value it expects in the same way.

> **Warning:** `vm.overcommit_memory=1` lets processes allocate more virtual memory than RAM plus swap, which changes when the OOM killer runs. Apply it on the cluster nodes before or during creation. Rollback: `sudo sysctl -w vm.overcommit_memory=<previous>` and delete the line you added from `/etc/sysctl.conf`.

```bash
journalctl -u kubelet --no-pager | grep -m3 'invalid kernel flag'
sysctl -n vm.overcommit_memory
echo 'vm.overcommit_memory = 1' | sudo tee -a /etc/sysctl.conf
sudo sysctl -w vm.overcommit_memory=1
ss -lntp | grep 6443
crictl ps -a
```

Set the value on every node of the cluster, because `protectKernelDefaults: true` makes kubelet refuse to start rather than fix it. If 6443 is still closed after the change, the static Pod is crashing for another reason; read `journalctl -u kubelet -n 80 --no-pager` before changing sysctl a second time.

### Cause 4: the API server field shows only IPv4 on a dual-stack cluster

No change to the cluster is needed. To give a Service both families, set the policy on that Service:

```yaml
ipFamilyPolicy: RequireDualStack
ipFamilies:
  - IPv4
  - IPv6
```

The order of `ipFamilies` only orders `clusterIPs`. Which family a client uses still depends on the resolver and the routing on that client.

### Cause 5: the Docker runtime is not offered when creating a cluster after cri-docker was enabled

Wait for the switch to synchronize, then open the cluster creation page again. The Docker option appears after a while with no other change. If it still does not appear, check that the switch is still enabled and contact Alauda support with a screenshot of the create page.

## Diagnostic Steps

On the global cluster, read the phase text:

```bash
kubectl get cls
kubectl get cls <cluster-name> -o yaml | grep -n -E 'Ensure|phase:|reason:|message:'
kubectl get machine -A
```

`cls` and `machine` are short names; if one is missing, `kubectl api-resources` shows the real name.

On the node being installed:

```bash
ls -l /etc/machine-id
ip route show default
sysctl -n vm.overcommit_memory
journalctl -u kubelet -n 80 --no-pager | grep -E 'invalid kernel flag|machine'
```

- "Installing Kubernetes" for a long time and `/etc/machine-id` missing or empty: Cause 1.
- `no default routes found` or `cannot use "0.0.0.0" as the bind address` in the cluster object, and `ip route show default` prints nothing: Cause 2.
- 6443 not listening and `invalid kernel flag: vm.overcommit_memory` in the kubelet log: Cause 3.
- A dual-stack cluster with one IPv4 API address and `SingleStack` Services: Cause 4.
- No Docker runtime option after the `cri-docker` switch was enabled: Cause 5.
- Every node step shows success and the cluster stays at `EnsureWaitClusterModuleReady`: see "Cluster creation stuck at EnsureWaitClusterModuleReady, ChartDownloading, or plugins that never become ready on ACP".
