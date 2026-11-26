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
---

# Node install steps fail after the availability check: EnsureInitOrJoin, EnsureContainerRuntime, or EnsureNodeReady

## Issue

A node passes the availability check, the platform starts installing it, and a later step in the node's execution progress fails or never finishes. This happens when a node is added to an existing cluster and when the nodes of a new cluster are installed. Typical text:

```text
kubeadm.Join error: exec cmd "/usr/bin/kubeadm join phase kubelet-start --config=/etc/kubernetes/kubeadm-config.yaml --v=5" error failed running '/usr/bin/kubeadm join phase kubelet-start --config=/etc/kubernetes/kubeadm-config.yaml --v=5' on root@<node>:22: wait: remote command exited without exit status or exit signal
/proc/sys/net/ipv6/conf/default/forwarding contents are not set to 1
"Unable to update cni config" err="no valid networks found in /etc/cni/net.d"
```

Other reports: kubelet and containerd on the node have not started yet; the add gets past the first error and then waits at `EnsureNodeReady`; cluster creation over a slow link fails when it creates the containerd runtime.

The progress lists steps such as `EnsurePrepareNode`, `EnsureCerts`, `EnsureContainerRuntime`, `EnsureKubeNode`, `EnsureControlPlaneFile`, `EnsureInternalHa`, `EnsureInitOrJoin`, `EnsurePostJoin`, `EnsureCNIScaleUp`, `EnsureCNIJoinNode`, and `EnsureNodeReady`. The first failed step and the kubelet journal on the node point at the cause.

Related articles: "Node add availability check and preflight failures on ACP" covers the checks that run before these steps; "Node added, but its containerd or kubelet configuration breaks Pods on ACP" covers a node that joined and then has broken Pods.

## Root Cause

### Cause 1: kubeadm join phase kubelet-start fails because the ports from the node to the masters are not open

Adding a node to a workload cluster fails. `EnsurePrepareNode`, `EnsureCerts`, `EnsureContainerRuntime`, `EnsureKubeNode`, `EnsureControlPlaneFile`, and `EnsureInternalHa` succeed, and `EnsureInitOrJoin` fails with reason `FailedInit` and the `kubeadm join phase kubelet-start` error above. The kubelet log on the new node shows:

```text
run.go:72 "command failed" err="failed to load kubelet config file, path: /var/lib/kubelet/config.yaml, error: failed to read kubelet config file \"/var/lib/kubelet/config.yaml\": no such file or directory"
```

The access policies for the ports that the new node needs on the workload cluster's master nodes, as listed in the platform communication matrix, are not open. In upstream kubeadm, the `kubelet-start` phase reads the kubelet configuration from the cluster's API server and writes `/var/lib/kubelet/config.yaml`; with the path to the masters blocked the file is never written, and kubelet fails on its absence.

### Cause 2: /proc/sys/net/ipv6/conf/default/forwarding contents are not set to 1

Adding a node, or creating a business cluster, fails at `EnsureInitOrJoin` with `/proc/sys/net/ipv6/conf/default/forwarding contents are not set to 1`; kubelet and containerd on the node have not started yet. `cat /proc/sys/net/ipv6/conf/default/forwarding` returns `0`. The string comes from a kubeadm preflight check. Host hardening has turned IPv6 forwarding off, for example `net.ipv6.conf.all.forwarding = 0` in `/etc/sysctl.conf` next to `net.ipv4.ip_forward = 1`. This was seen on ACP 4.1.4.

### Cause 3: an old business cluster under a newer global: kubectl missing, then EnsureNodeReady waits because /opt/cni/bin has no valid CNI plugins

On a 3.12 platform with a business cluster that has not been upgraded (3.8, Kubernetes 1.21), adding a node fails twice in sequence:

- The first attempt fails because the new node has no usable `/usr/bin/kubectl`.
- After `kubectl` is in place, every step through `EnsureKubeNode`, `EnsureJoin`, `EnsurePostJoin`, `EnsureKubeconfig`, `EnsureCNIScaleUp`, `EnsureCNIJoinNode`, and `EnsureCleanup` succeeds, and `EnsureNodeReady` stays waiting. `journalctl -u kubelet -n 50` on the node repeats:

```text
"Error syncing pod, skipping" err="network is not ready: container runtime network not ready"
"Container runtime network not ready" networkReady="NetworkReady=false"
cni.go:204] "Error validating CNI config list" configList="{... \"name\": \"k8s-pod-network\" ...
cni.go:239] "Unable to update cni config" err="no valid networks found in /etc/cni/net.d"
```

The node lacks valid CNI plugin binaries under `/opt/cni/bin`, so the CNI configuration (`k8s-pod-network`, a Calico network) cannot be validated. Both files are missing in connection with the version skew between the old business cluster and the newer platform; the exact mechanism has not been confirmed.

### Cause 4: cluster creation over a high-latency link fails when it creates the containerd runtime

Creating a cluster at a remote site from a 3.18 global, over a link with about 140 ms of latency, fails in two places: the node check times out (`ValidateMachines check time out`), and after that is worked around, the deployment fails when it creates the containerd runtime. The platform copies the runtime package to the node over SSH, and the transfer is too slow over that link.

## Resolution

### Cause 1: kubeadm join phase kubelet-start fails because the ports from the node to the masters are not open

1. Test from the new node to every master and to the cluster address:

   ```bash
   # on the new node
   for h in <master-1> <master-2> <master-3> <cluster-vip>; do
     curl -k --max-time 5 -o /dev/null -w "$h %{http_code}\n" "https://$h:6443/healthz" || echo "$h 6443 blocked"
   done
   journalctl -u kubelet -n 50 --no-pager | grep -E 'config.yaml|failed'
   ```

2. Open the ports that the communication matrix of your version lists for a node towards the masters.
3. Retry the add. Once the access policies between the new node and the master nodes are open, the join completes.

### Cause 2: /proc/sys/net/ipv6/conf/default/forwarding contents are not set to 1

1. Read the value the check reads, and find every file that sets IPv6 forwarding:

   ```bash
   cat /proc/sys/net/ipv6/conf/default/forwarding
   grep -rn 'forwarding' /etc/sysctl.conf /etc/sysctl.d/ 2>/dev/null
   ```

2. Set both `net.ipv6.conf.all.forwarding` and `net.ipv6.conf.default.forwarding` to `1` and load the file.

   > **Warning:** Only when the join fails with `/proc/sys/net/ipv6/conf/default/forwarding contents are not set to 1`. Enabling IPv6 forwarding lets the host route IPv6 packets between its interfaces, which a hardening baseline may forbid; agree the change with the owner of that baseline. Rollback: restore `/root/sysctl.conf.bak` and run `sudo sysctl -p`.

   ```bash
   sudo cp /etc/sysctl.conf /root/sysctl.conf.bak
   for k in net.ipv6.conf.all.forwarding net.ipv6.conf.default.forwarding; do
     if grep -q "^\s*$k\s*=" /etc/sysctl.conf; then
       sudo sed -i "s/^\s*$k\s*=.*/$k = 1/" /etc/sysctl.conf
     else
       echo "$k = 1" | sudo tee -a /etc/sysctl.conf
     fi
   done
   sudo sysctl -p
   cat /proc/sys/net/ipv6/conf/all/forwarding /proc/sys/net/ipv6/conf/default/forwarding
   ```

   Both values must print `1`.

3. If the `grep` in step 1 also found a forwarding line under `/etc/sysctl.d/` that sets `0`, change it there as well, or the value returns to `0` at the next boot.
4. Redeploy the node, or retry the cluster creation, from the platform.

### Cause 3: an old business cluster under a newer global: kubectl missing, then EnsureNodeReady waits because /opt/cni/bin has no valid CNI plugins

1. Compare the new node with a healthy node of the same cluster:

   ```bash
   # on the new node and on a healthy node of the same cluster
   ls -l /usr/bin/kubectl
   ls /opt/cni/bin/
   ls /etc/cni/net.d/
   journalctl -u kubelet -n 50 --no-pager | grep -E 'cni|NetworkReady'
   ```

2. Copy the missing files from a healthy node of the same business cluster.

   > **Warning:** Only when the file is missing on the new node and the healthy node is in the same cluster, on the same architecture and version. A binary from another architecture or Kubernetes version does not run correctly. Back up anything already at the target path. Rollback: delete the copied files (or restore the backup) and restart kubelet.

   ```bash
   # kubectl, for the first failure
   scp root@<healthy-node>:/usr/bin/kubectl /usr/bin/kubectl
   chmod +x /usr/bin/kubectl
   kubectl version --client
   ```

   ```bash
   # CNI plugins, for EnsureNodeReady with "no valid networks found in /etc/cni/net.d"
   # on the healthy node
   tar -czf /tmp/cni-bin.tgz -C /opt/cni bin
   scp /tmp/cni-bin.tgz root@<new-node>:/tmp/
   # on the new node
   sudo cp -a /opt/cni/bin /root/cni-bin.bak 2>/dev/null || true
   sudo tar -xzf /tmp/cni-bin.tgz -C /opt/cni
   sudo systemctl restart kubelet
   journalctl -u kubelet -n 20 --no-pager | grep -i cni
   ```

3. After `/opt/cni/bin` is in place, the node reaches `Ready` and the add completes.

### Cause 4: cluster creation over a high-latency link fails when it creates the containerd runtime

Reduce the latency first if you can. Otherwise pre-copy the containerd package to the target node and keep `tke-platform-controller` from transferring it at the same time. The package name below (`containerd-linux-amd64-1.7.23-4.tar.gz`) is an example; use the file name that your version's step reports.

> **Warning:** Scaling `tke-platform-controller` to 0 stops cluster lifecycle reconciliation on global for every cluster until it is scaled up again; running workloads are not affected. Only when the create fails at the containerd runtime step over a link whose latency or bandwidth is confirmed poor. Record the replica count first; rollback is scaling back to that count.

```bash
# global cluster: record the current replica count
kubectl get deploy -A | grep tke-platform-controller
kubectl get pods -A -o wide | grep tke-platform-controller
# on the node that runs tke-platform-controller: find the package and copy it to the target node
sudo find / -name 'containerd-linux-*.tar.gz' 2>/dev/null
scp <path>/containerd-linux-amd64-1.7.23-4.tar.gz root@<target-node>:/tmp/
# global cluster
kubectl -n <namespace> scale deployment/tke-platform-controller --replicas=0
# on the target node
/bin/cp -a /tmp/containerd-linux-amd64-1.7.23-4.tar.gz /tmp/k8s/
# global cluster
kubectl -n <namespace> scale deployment/tke-platform-controller --replicas=1
```

After the cluster is built, scale `tke-platform-controller` back to the replica count you recorded (for example 2):

```bash
kubectl -n <namespace> scale deployment/tke-platform-controller --replicas=<recorded-count>
```

The node check timeout on the same link is handled separately; see Cause 2 of "Node add fails on SSH, sudo, timeouts, or the network path between global and the node on ACP".

## Diagnostic Steps

Open the node's execution progress (or read the conditions on global) and note the first step that is not successful:

```bash
# global cluster
kubectl get cls <cluster-name> -o yaml | grep -n -E 'Ensure|reason:|message:'
kubectl get machine -A | grep <node-ip>
```

On the node:

```bash
journalctl -u kubelet -n 80 --no-pager
systemctl is-active containerd kubelet
cat /proc/sys/net/ipv6/conf/default/forwarding
ls -l /usr/bin/kubectl /opt/cni/bin/ /var/lib/kubelet/config.yaml
```

- `EnsureInitOrJoin` with `kubeadm join phase kubelet-start`, a missing `/var/lib/kubelet/config.yaml`, and `6443` to the masters blocked from the node: Cause 1.
- `/proc/sys/net/ipv6/conf/default/forwarding contents are not set to 1`, and `cat` of that file prints `0`: Cause 2.
- A missing `kubectl`, or `EnsureNodeReady` with `no valid networks found in /etc/cni/net.d` and an empty or incomplete `/opt/cni/bin`: Cause 3.
- The create fails at the containerd runtime step over a link with high latency: Cause 4.
- `cgroupsPath`, `SystemdCgroup`, or runc errors on the new node's Pods after it joined: see "Node added, but its containerd or kubelet configuration breaks Pods on ACP".
