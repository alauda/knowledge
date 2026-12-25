---
kind:
  - How To
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.x
  - 4.x
---

# Shutting down or rebooting ACP nodes for maintenance

## Issue

Typical questions before planned work on nodes:

- "We need to reboot some worker nodes. Can we just reboot the servers?"
- "A server's RAID card or memory failed and must be shut down for replacement. What must the platform side do?"
- "One global (management) server needs a memory replacement. What is the shutdown plan, how do we back up etcd, and what do we check after the restart?"
- "A node of the logging cluster hosts Kafka, ZooKeeper and Elasticsearch and will be shut down for repair. Do the logging components need any preparation?"
- "We will upgrade the kernel, or the OS (for example Kylin SP2 to SP3). What must be done before the reboot?"
- "The IaaS will migrate all VMs for a hardware expansion, with short interruptions on every node. Will the cluster be affected?"
- "After patching we rebooted the nodes; the Pods on each node were evicted and recreated elsewhere, so replicas are now unevenly spread. Does the platform taint the node during a reboot, and can the eviction time be controlled?"
- "All three masters of a test environment restarted at the same time. Nodes look normal; is anything else needed?"
- "The core and aggregation switches will drop the underlay for about 10 minutes. Should we shut the master VMs down or snapshot them?"
- "To save UPS power during an outage, can we shut down two of the three masters and run on one?"
- "How does etcd run on a master, and how do we restart it on one master?"
- "One master needs a maintenance window of about 20 minutes without a reboot. Can we stop its container runtime?"

These procedures take nodes down one at a time while the rest of the cluster keeps running. Shutting down every node of the platform at once (a planned power outage of the whole site) is not covered here.

Related articles: *Node capacity, pod limit or data disk after resizing or replacing node hardware on ACP* (capacity that does not update after a resize, `maxPods`, and replacing a data disk), and *Safely resizing CPU and memory on Alauda Container Platform nodes*.

## Root Cause

These are planned operations, not faults. The procedures exist for three reasons:

- **Pods move only if they are evicted first.** If a node is rebooted without preparation, its Pods stay bound to it and are unavailable until it returns. Pods pinned to the node (`nodeSelector`, local volumes) never move and are unavailable while it is down.
- **Control-plane and global nodes hold etcd and platform components.** Losing one member of a 3-node etcd keeps quorum, but the data has to be protected against a second failure during the work.
- **Node failures are handled with taints.** About 40 seconds after a node stops reporting, kube-controller-manager adds the `node.kubernetes.io/not-ready` or `node.kubernetes.io/unreachable` taint with effect `NoExecute`. The platform does not add any taint of its own during a reboot.

### Cause 1: A worker node is rebooted or shut down

The node's business Pods have to be evicted first so they run elsewhere during the work. Without preparation, Pods are deleted when their toleration for the `NoExecute` taint expires (300 seconds by default in upstream Kubernetes, unless the Pod sets its own) and replaced on other nodes; they are not moved back afterwards, which leaves replicas unevenly spread. Replacement Pods that cannot be placed show `FailedScheduling ... node(s) had untolerated taint {node.kubernetes.io/unreachable: }`.

### Cause 2: A control-plane node or a global-cluster node is shut down

etcd runs on the control-plane nodes. With 3 control-plane nodes, one can be down while etcd keeps quorum; an etcd backup protects against a second failure. While a global node is down, platform pages, log and monitoring collection, and components fixed to that node can be affected; business services already running in business clusters are generally not affected.

### Cause 3: A node of the logging cluster (Kafka, ZooKeeper, Elasticsearch) is shut down

The logging components on that node have to be stopped before the node goes down, whether the Elasticsearch instance on it is a data node or a master node.

### Cause 4: Kernel or OS upgrade with reboots

Each node is rebooted, so the worker procedure applies node by node, after an etcd backup. There is no platform-specific OS upgrade procedure; the OS upgrade is carried out by the user, and the target OS version must be one the platform supports.

A new kernel takes effect only after a reboot. On the global cluster, rebooting one control-plane node at a time generally does not affect workloads already running in workload clusters; the platform UI, log and monitoring collection, and components bound to that node are affected while it is down (Cause 2). Two masters must never be rebooted at the same time.

### Cause 5: IaaS hardware expansion or VM migration

Whether preparation is needed depends on whether the cluster runs business workloads at all. Decide this from what is deployed, not from the cluster's name or type: a new business cluster can still hold only platform base components.

Live migration of VMs has caused disconnections, so global-cluster VMs are better powered off and migrated cold. A MAC address change during the move does not affect ACP when the IPs stay the same and connectivity after the move matches the previous connectivity.

### Cause 6: A short underlay network cut of about 10 minutes

Device replacement drops the host and underlay networks for about 10 minutes, with no IP or gateway-rule change. If the masters cannot reach each other, etcd can lose quorum for that window, and API calls and resource changes can time out; running Pods are affected only if their path uses that network. Shutting the master VMs down, or taking VM snapshots instead of an etcd backup, is not recommended. MinIO on TopoLVM local disks can be unreachable while its nodes cannot talk to each other, and it normally reconnects after the network returns. Automatic recovery of every component the moment the network returns is not guaranteed.

### Cause 7: Shutting down two of three masters is not supported

A highly available control plane tolerates the loss of only one master at a time. With two of three etcd members down, the remaining member has no quorum, and the API stops accepting changes. Running a cluster on one master during a power outage, by shutting down the other two, is therefore not supported.

### Cause 8: Restarting etcd on one master

etcd runs one leader and several followers. On a master, etcd is the static Pod defined by `/etc/kubernetes/manifests/etcd.yaml`. It can be restarted on one master by deleting the etcd container (kubelet starts a new one), or by moving `etcd.yaml` out of the manifests directory for a while and then moving it back.

### Cause 9: Stopping the container runtime on one master for a short window

With three masters, stopping one for a short window leaves quorum if the other two stay up. The procedure is: drain the node, stop kubelet, remove the containers, stop the runtime (docker or containerd, matching the node), do the maintenance, then start the runtime and kubelet and confirm the Pods.

## Resolution

### Cause 1: A worker node is rebooted or shut down

Work on **one node at a time**; start the next node only when the previous one is `Ready` and its Pods are running.

1. Check that the remaining nodes can absorb the node's Pods:

```bash
kubectl describe nodes | grep -A8 'Allocated resources'
kubectl get pdb -A
```

2. Mark the node unschedulable and evict its Pods. In the console this is the node's **Evict Pods** action; from the CLI:

> **Warning:** Eviction restarts every non-DaemonSet Pod of the node on other nodes, and `--delete-emptydir-data` deletes their `emptyDir` data. Single-replica services are briefly unavailable, and Pods pinned to this node stay down until it returns. Precondition: the other nodes have room, and PodDisruptionBudgets allow the eviction. Roll back with `kubectl uncordon <node-name>`; evicted Pods do not move back by themselves.

```bash
kubectl cordon <node-name>
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data --timeout=10m
```

3. Reboot, or shut down and do the hardware work (RAID controller, memory, VM specification):

```bash
systemctl reboot        # or: shutdown -h now
```

4. When the node is back and `Ready`, re-enable scheduling and check for Pods that are not running:

```bash
kubectl get node <node-name>
kubectl uncordon <node-name>
kubectl get pods -A -o wide | grep -viE 'Running|Completed'
```

Platform components on a worker need no extra handling; they recover by themselves after the restart. Rebooting directly without cordon and eviction is not recommended on clusters that carry business workloads.

**Keeping Pods on a node through a short reboot.** To keep Pods bound to the node for up to 15 minutes while it reboots, so that only their restart count increases, set both tolerations in each workload's Pod template:

```yaml
spec:
  tolerations:
  - key: "node.kubernetes.io/not-ready"
    operator: "Exists"
    effect: "NoExecute"
    tolerationSeconds: 900
  - key: "node.kubernetes.io/unreachable"
    operator: "Exists"
    effect: "NoExecute"
    tolerationSeconds: 900
```

> **Warning:** Changing the Pod template rolls out new Pods for the workload. A longer toleration also delays replacement when a node really fails: its Pods stay unavailable for up to `tolerationSeconds` before they are recreated elsewhere. Agree the value with the application owner and apply it in a change window. Roll back by removing the tolerations or restoring the previous value.

```bash
kubectl get pod <pod-name> -n <namespace> -o jsonpath='{range .spec.tolerations[*]}{.key}{" "}{.effect}{" "}{.tolerationSeconds}{"\n"}{end}'
```

On clusters whose node configuration is managed by Machine Configuration, a node left cordoned also keeps its machine configuration pool from reporting all machines ready: a node counts as ready only when it is `NodeReady=True` and not unschedulable. For example, a cordoned master with its configuration applied shows `MachineCount = 3`, `UpdatedMachineCount = 3`, `ReadyMachineCount = 2`, with no errors in the controller logs. That is expected; uncordon the node when its maintenance is over:

```bash
kubectl get nodes | grep SchedulingDisabled
kubectl uncordon <node-name>
```

### Cause 2: A control-plane node or a global-cluster node is shut down

1. Confirm that the cluster has 3 control-plane nodes, and shut down only one at a time.
2. Back up etcd first. Use the platform's etcd backup feature if it is configured (see the etcd backup documentation for your ACP version), and take a manual snapshot from the etcd static Pod. Read the certificate paths and data directory from the Pod spec instead of guessing them:

```bash
kubectl -n kube-system get pods -l component=etcd -o wide
kubectl -n kube-system get pod etcd-<node-name> -o yaml | grep -E -- '--(cert-file|key-file|trusted-ca-file|data-dir)='
kubectl -n kube-system exec etcd-<node-name> -- etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=<trusted-ca-file> --cert=<cert-file> --key=<key-file> \
  snapshot save <data-dir>/snapshot-before-maintenance.db
```

Copy the snapshot file off the node (it is under the data directory on the host) and confirm its size is not zero.

3. Shut the node down normally:

```bash
shutdown -h now
```

4. After the repair and power-on, check that the node is `Ready` and the platform Pods on it are healthy, then handle any component that does not recover. On a node that runs Ceph, also check that Ceph has returned to normal.

```bash
kubectl get nodes
kubectl -n kube-system get pods -o wide | grep <node-name>
kubectl get pods -A -o wide | grep <node-name> | grep -viE 'Running|Completed'
```

### Cause 3: A node of the logging cluster (Kafka, ZooKeeper, Elasticsearch) is shut down

Stop the logging components first, then shut the node down for repair. Cordon and drain are the worker procedure for business workloads, not part of this step. To confirm the Elasticsearch role or cluster health before the shutdown, use read-only checks only. After the repair and power-on, confirm the node is `Ready` and the logging components on it are running again:

```bash
kubectl get node <node-name>
kubectl get pods -A -o wide | grep <node-name> | grep -viE 'Running|Completed'
```

### Cause 4: Kernel or OS upgrade with reboots

Back up etcd first (Cause 2). Then:

**Business can be stopped:**

1. Stop the business containers.
2. Upgrade and reboot the compute nodes one by one, confirming each node is normal before the next.
3. Upgrade the control-plane nodes one by one.
4. Start the business.

**Business cannot be stopped:**

1. For each compute node: cordon it, evict the business Pods (Cause 1), and confirm the business has recovered on other nodes.
2. Upgrade the kernel and reboot. Confirm the node has rejoined normally, then uncordon it.
3. Repeat for the other compute nodes, then upgrade the control-plane nodes one by one.

Schedule an OS version upgrade in a coordinated maintenance window, with the same node-by-node approach.

For the control-plane nodes of the global cluster:

- Validate the kernel upgrade in a test environment first, and keep the original kernel installed as the rollback option.
- Check cluster and workload health before each node: all control-plane nodes and etcd Pods healthy.

  ```bash
  kubectl get nodes -l node-role.kubernetes.io/control-plane= -o wide
  kubectl -n kube-system get pods -l component=etcd -o wide
  ```

- Start with a control-plane node that is already `SchedulingDisabled`, if there is one. Do the next node only after the previous one is `Ready` and scheduling is restored.
- After each reboot, verify node status, platform components, the container network, storage, and workload access before moving on.

### Cause 5: IaaS hardware expansion or VM migration

Ask the cluster owner, and list what runs outside the platform's own namespaces (read-only):

```bash
kubectl get ns
kubectl get deploy,sts -A
```

- **No business workloads** (only platform base components): there is no significant risk. The expansion and VM migration can go ahead directly, and the hosts can simply be rebooted. Wait a while after the reboot, then list the Pods that are not running:

```bash
kubectl get po -A | grep -vi run
```

- **Business workloads**: migrate or restart nodes one at a time with the Cause 1 procedure, for example shutting each node down, giving it a new VM specification or moving it to another resource pool, and restarting it, with each node `Ready` before the next.

After any VM migration, check the container runtime on each node; a migration can corrupt the runtime data directory and runtime binaries.

For global-cluster VMs, back up etcd (Cause 2), power the VMs off, and migrate them cold, keeping their IPs. After the control-plane nodes are back, compare the raft applied index of the etcd members; matching or very close values mean the members have caught up:

```bash
kubectl -n kube-system exec etcd-<node-name> -- etcdctl \
  --endpoints=https://<master-1>:2379,https://<master-2>:2379,https://<master-3>:2379 \
  --cacert=<trusted-ca-file> --cert=<cert-file> --key=<key-file> \
  endpoint status -w table
```

### Cause 6: A short underlay network cut of about 10 minutes

1. Do not shut the master VMs down, and do not take VM snapshots as a substitute for the etcd backup. Confirm that the latest etcd backup succeeded (Cause 2).
2. Pause releases, scaling, and other cluster changes for the window. Leave MinIO running; owners of applications that call MinIO can stop those applications for the window.
3. After the network returns, check in this order: master-to-master connectivity and etcd `endpoint status`; API server, node `Ready`, and platform Pods; underlay and cross-node Pod traffic; each MinIO instance; business access.

### Cause 7: Shutting down two of three masters is not supported

Keep at least two of the three masters of each cluster powered on for the whole outage. Shut down at most one master per cluster, with the Cause 2 procedure (etcd backup first, then a normal shutdown).

```bash
kubectl get nodes -l node-role.kubernetes.io/control-plane= -o wide
kubectl -n kube-system get pods -l component=etcd -o wide
```

### Cause 8: Restarting etcd on one master

> **Warning:** Both methods stop etcd on this master until the new container is running. Do it only when the other members are healthy in `endpoint status`, on one master at a time. Keep the moved manifest outside `/etc/kubernetes/manifests/`; a second copy left in that directory is loaded as another static Pod. Rollback for the manifest move is moving the file back; for the container delete, kubelet recreates the container itself.

Delete the etcd container (containerd node; on a docker node use `docker ps | grep k8s_etcd` and `docker rm -f <container-id>`):

```bash
sudo crictl ps --name etcd
sudo crictl rm -f <etcd-container-id>
```

Or move the manifest out, wait until the etcd container is gone, then move it back:

```bash
sudo mv /etc/kubernetes/manifests/etcd.yaml /tmp/etcd.yaml
sudo crictl ps --name etcd
sudo mv /tmp/etcd.yaml /etc/kubernetes/manifests/etcd.yaml
kubectl -n kube-system get pod etcd-<node-name> -w
```

Wait until `etcd-<node-name>` is `Running` and healthy before restarting etcd on the next master.

### Cause 9: Stopping the container runtime on one master for a short window

1. Confirm three healthy masters and a window that does not overlap another master's downtime, and drain the node (Cause 1).
2. Stop kubelet, the containers, and the runtime that the node uses (`systemctl cat containerd` or `systemctl cat docker` shows which).

   > **Warning:** This stops every container on this master, including etcd and kube-apiserver, until the runtime and kubelet are started again. One master only, the other two healthy, in a maintenance window. Rollback: start the runtime, then kubelet. Do not run this on two masters.

   ```bash
   sudo systemctl stop kubelet
   # containerd node
   sudo crictl ps -aq | xargs -r sudo crictl rm -f
   sudo systemctl stop containerd
   # docker node
   # sudo docker ps -aq | xargs -r sudo docker rm -f
   # sudo systemctl stop docker
   ```

3. After the maintenance, start the runtime, then kubelet, and check the Pods on the node:

   ```bash
   sudo systemctl start containerd   # or docker
   sudo systemctl start kubelet
   kubectl get pods -A -o wide --field-selector spec.nodeName=<node-name>
   kubectl uncordon <node-name>
   ```

## Diagnostic Steps

Before maintenance:

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide --field-selector spec.nodeName=<node-name>
kubectl get pdb -A
kubectl -n kube-system get pods -l component=etcd -o wide
```

Pods with a local PV, or a `nodeSelector` or `nodeName` for this node, will not move; plan their downtime. Fewer than 3 etcd members means no control-plane node can be shut down safely, and with 3 members never more than one at a time (Cause 7).

After maintenance:

```bash
kubectl get node <node-name>
kubectl get pods -A | grep -vi run
```

After an unplanned restart of all masters at once, the same check is the first step. Periodic job Pods in `cpaas-system` (names such as `<name>-<number>-<suffix>`) in state `0/1 Completed` with 0 restarts are normal; with no remaining alerts, no further action is needed.

If a node gets stuck during `shutdown`, power it on again, check that the system time is right with `date`, and collect the shutdown logs for analysis:

```bash
journalctl --since "<YYYY-MM-DD>" > ~/shutdown-log.log
ls -lh ~/shutdown-log.log
```
