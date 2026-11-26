---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.16"
  - "3.18"
  - "4.0"
  - "4.2"
  - "4.3"
---

# Node upgrade stalls at the Kubernetes stage: NotReady node, Calico, batch job, or apiserver manifest backup on ACP

## Issue

The container runtime on the nodes works, but a node or cluster upgrade still does not complete. Typical reports:

- During the Kubernetes or Docker upgrade the node flips to `NotReady`, and workload Pods on it are recreated.
- Calico does not become Ready on an upgraded node, and `calico-node-hostpath-init` fails on a `chown`.
- After the upgrade, Pods on some nodes can no longer reach the API server, while the hosts can.
- On a large cluster, one failed node makes the batch retry, the node backup directory fills until kubelet starts evicting Pods, and the batch job is still present after every node already shows the new version.
- The business-cluster upgrade times out while upgrading a Kubernetes control-plane node, or it stops and never moves on to the Kubernetes upgrade, and the upgrade-related Pod logs show an error.

Related article: "Node upgrade stuck on a broken node runtime: runc, docker-runc, nvidia runtime, or a Docker version loop on ACP" covers corrupt or replaced runtime binaries and Docker restart loops.

## Root Cause

### Cause 1: the node is NotReady while the kubelet configuration is being rewritten

While Kubernetes and Docker are upgrading, the node becomes `NotReady`, and Pods that were running there are recreated. The upgrade is changing the kubelet configuration; for that interval the node cannot reach the API server, so its condition goes `NotReady`. That interval is expected and is not by itself a failed runtime installation.

### Cause 2: Calico init cannot chown its host paths

`calico-node-hostpath-init` runs `chown -R $NODE_USER_ID /var/lib/calico /var/log/calico /var/run/calico` with `NODE_USER_ID` `697`, and that chown fails. On a healthy node `/var/run/calico` is owned by `697:root`. `/run/xtables.lock` on the failing node does not have the owner and mode of the same file on a healthy node. Calico does not normally rewrite `/run/xtables.lock`; something else on the host left it with the wrong permissions, and Calico's start fails until that file matches a healthy node.

### Cause 3: legacy iptables rules on the host break Calico networking, and Pods cannot reach the API server

After the upgrade, Pods cannot open the API server while the host can, and the failure is limited to the Calico Pod network on some nodes. The hosts run Tlinux 3.1, and rules in the legacy iptables tables written by the host OS break the Pod traffic. Flushing the legacy iptables tables on the affected node restores Pod-to-API traffic.

### Cause 4: the node batch retried until the backup directory filled, and the batch job never exited

On a cluster with more than 100 nodes, one node fails its upgrade, and the batch keeps retrying that failure. Each retry writes another backup, and the backup directory grows until kubelet evicts Pods for disk pressure. Separately, after every node in the batch already runs the target version, the BroadcastJob (`bcj`) that drives the batch is still in the cluster until it is deleted. Both are known behaviors of older releases.

### Cause 5: a backup copy of the apiserver manifest is left in /etc/kubernetes/manifests

The upgrade times out on a Kubernetes control-plane node, or the business-cluster upgrade stops before the Kubernetes stage. On the control-plane node, `/etc/kubernetes/manifests/` contains `apiserver.yaml.bak` next to the real manifests. kubelet reads every non-hidden file in the static Pod directory as a Pod manifest regardless of its extension, so the backup is a second, stale definition of the API server. Moving that file out of the directory and restarting the API server lets the upgrade complete.

## Resolution

Compare the failing node with a node that is already on the target version and is running Pods, called the healthy node below.

### Cause 1: the node is NotReady while the kubelet configuration is being rewritten

No runtime file has to be replaced. Watch the node return to `Ready` when the kubelet change finishes:

```bash
kubectl get node <node-name> -o wide -w
systemctl is-active kubelet
```

If the node is still `NotReady` after the upgrade unit has exited, and kubelet logs a missing binary, a bad `daemon.json`, or `connection refused` on `/run/cri-dockerd.sock`, see "Node upgrade stuck on a broken node runtime: runc, docker-runc, nvidia runtime, or a Docker version loop on ACP".

### Cause 2: Calico init cannot chown its host paths

1. On the healthy node, record the owner and mode of `/var/run/calico` and `/run/xtables.lock`. The expected owner of `/var/run/calico` is `697:root`, which matches `NODE_USER_ID` in `calico-node-hostpath-init`; use the healthy node's values if they differ.

   ```bash
   stat -c '%u:%g %a %n' /var/run/calico /run/xtables.lock
   ```

2. Apply the same owner and mode on the failing node.

   > **Warning:** A wrong owner on `/run/xtables.lock` makes iptables clients fail or lets another user take the lock; a wrong owner on `/var/run/calico` makes the next Calico start fail its chown again. Only when `calico-node-hostpath-init` is failing that chown and these two paths differ from the healthy node. Rollback: reapply the owner and mode saved in `/var/tmp/calico-perms.before`.

   ```bash
   stat -c '%u:%g %a %n' /var/run/calico /run/xtables.lock | tee /var/tmp/calico-perms.before
   chown 697:root /var/run/calico
   chown <healthy-uid>:<healthy-gid> /run/xtables.lock
   chmod <healthy-mode> /run/xtables.lock
   ```

3. Delete the stuck `calico-node` Pod so that the init container runs again.

### Cause 3: legacy iptables rules on the host break Calico networking, and Pods cannot reach the API server

1. Confirm that the host reaches the API server, that a Pod on this node does not, and that Calico on this node is the broken hop.
2. Save and flush the legacy iptables tables on the affected node.

   > **Warning:** The four `iptables-legacy -F` commands delete every rule in the filter, raw, mangle, and nat tables. Host firewall policy and the current Calico and kube-proxy rules are gone until those components write new ones. Only when Pods on this node cannot reach the API server, Calico on this node is the broken hop, and the host is the Tlinux 3.1 case. Use a maintenance window. Rollback: `iptables-legacy-restore < /var/tmp/iptables-legacy.before`, but only before Calico has rewritten the tables; restoring after that puts the broken set back.

   ```bash
   iptables-legacy-save > /var/tmp/iptables-legacy.before
   iptables-legacy -F
   iptables-legacy -F -t raw
   iptables-legacy -F -t mangle
   iptables-legacy -F -t nat
   ```

3. From a Pod on that node, open the API server address again.

### Cause 4: the node batch retried until the backup directory filled, and the batch job never exited

1. Fix the first failing node before the batch retries again (see the related article for runtime failures). Free its disk by removing the backups of the failed attempts from the upgrade backup directory, keeping one known-good backup, so that kubelet stops evicting for disk pressure.
2. After `kubectl get nodes -o wide` shows the target kubelet version on every node in the batch, delete the `bcj` that is still present.

   > **Warning:** Deleting the `bcj` stops the node-upgrade batch; a node that has not reached the target version is not upgraded by that job. Only when every node in the batch already reports the target version and the `bcj` has not completed. Save it first. Rollback: rerun the node upgrade for any node that is not on the target version, or `kubectl apply -f` the saved object.

   ```bash
   kubectl get nodes -o wide
   kubectl get bcj -A
   kubectl get bcj -n <namespace> <bcj-name> -o yaml > /tmp/bcj-<bcj-name>.bak.yaml
   kubectl delete bcj -n <namespace> <bcj-name>
   ```

### Cause 5: a backup copy of the apiserver manifest is left in /etc/kubernetes/manifests

1. On every control-plane node of the cluster being upgraded, list the static Pod directory and read the upgrade-related Pod log:

   ```bash
   ls -la /etc/kubernetes/manifests/
   kubectl get pods -A | grep -i upgrade
   kubectl logs -n <namespace> <upgrade-pod> --tail=100
   ```

2. Move the backup out of the directory and restart the API server on that node.

   > **Warning:** Restarting kube-apiserver on this node makes that API server unavailable until the container is running again; on a cluster with a single control-plane node, the whole API is unavailable for that interval. Only when `/etc/kubernetes/manifests/` contains `apiserver.yaml.bak` and the upgrade is stuck or timing out at the Kubernetes control-plane stage. Move the file instead of deleting it, and do one control-plane node at a time. Rollback: move the file back into the directory, which also brings back the stale definition.

   ```bash
   mkdir -p /root/manifests-backup
   mv /etc/kubernetes/manifests/apiserver.yaml.bak /root/manifests-backup/
   # containerd nodes:
   crictl ps --name kube-apiserver -q | xargs -r crictl stop
   # docker nodes:
   docker ps -q --filter name=kube-apiserver | xargs -r docker restart
   ```

3. kubelet starts the API server again from the remaining manifest. Confirm that it is back, then let the upgrade retry:

   ```bash
   crictl ps --name kube-apiserver 2>/dev/null || docker ps --filter name=kube-apiserver
   kubectl get pods -n kube-system -l component=kube-apiserver -o wide
   ```

   If the same upgrade also stopped before the Kubernetes stage because an operator package was missing, upload that package as well.

## Diagnostic Steps

```bash
kubectl get node <node-name> -o wide
kubectl describe node <node-name> | sed -n '/Conditions:/,/Addresses:/p'
kubectl -n kube-system get pods -o wide | grep -E 'calico|apiserver'
kubectl get bcj -A
ls -la /etc/kubernetes/manifests/
```

| What you see | Cause |
| --- | --- |
| `NotReady` only while the kubelet configuration change is still running | 1 |
| `calico-node-hostpath-init` chown fails, `/var/run/calico` or `/run/xtables.lock` differs from a healthy node | 2 |
| Pods on a node cannot reach the API server, Calico broken on that node, Tlinux 3.1 hosts | 3 |
| Backup directory filled by batch retries, or the `bcj` remains after all nodes are upgraded | 4 |
| Control-plane Kubernetes upgrade times out or never starts, and `apiserver.yaml.bak` is in `/etc/kubernetes/manifests/` | 5 |
