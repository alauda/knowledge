---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.12.x
  - 4.0.x
  - 4.1.x
  - 4.2.x
  - 4.3.x
---

# Node disk alert or DiskPressure eviction: finding what filled the node on ACP

## Issue

A node on Alauda Container Platform runs out of disk, and the application symptom is often the first thing reported:

- A node alert says disk usage is above 80% or 90% (the platform alert text is `节点磁盘空间使用率 > 80%`, "node disk usage > 80%"), and the question is which service uses the space, or whether the threshold at which the node is tainted can be changed.
- Pods on one node keep being evicted, keep restarting even after the application they depend on recovered, or stay `Pending` (for example Elasticsearch or a Redis instance) with a scheduling event that names the disk-pressure taint:

  ```text
  Warning  FailedScheduling  default-scheduler  0/13 nodes are available: 2 node(s) didn't match Pod's node affinity/selector, 3 node(s) had untolerated taint {node-role.kubernetes.io/control-plane: }, 3 node(s) had untolerated taint {node.kubernetes.io/disk-pressure: }, 5 node(s) had volume node affinity conflict.
  ```

- TopoLVM reports errors, a DaemonSet Pod stays "deploying" on one node, the node overview shows 0 for CPU, memory, and storage, or an application UI (for example a Notebook) cannot be opened.
- `kubectl describe node` shows `DiskPressure=True`.

The application symptom goes away once the full filesystem is freed or expanded. A dashboard percentage is not enough to choose a cleanup; find the filesystem and the directory first.

Related articles: [Multus plugin stuck Deleting or many Error and Evicted Pods left after a node disk filled on ACP](./Multus_plugin_stuck_Deleting_or_many_Error_and_Evicted_Pods_left_after_a_node_disk_filled_on_ACP.md) (what is left over after the disk is freed); [Pod stays Pending or keeps being recreated because its nodeSelector pins it to a node with the disk-pressure taint on ACP](./Pod_stays_Pending_or_keeps_being_recreated_because_its_nodeSelector_pins_it_to_a_node_with_the_disk-pressure_taint_on_ACP.md); [Kubelet evictionHard differs between nodes, image GC does not free the disk, or eviction never fires on ACP](./Kubelet_evictionHard_differs_between_nodes_image_GC_does_not_free_the_disk_or_eviction_never_fires_on_ACP.md). Inode exhaustion is [Inspection reports remaining inodes as 0 or inode and file-handle alerts fire on ACP nodes](./Inspection_reports_remaining_inodes_as_0_or_inode_and_file-handle_alerts_fire_on_ACP_nodes.md).

## Root Cause

### Cause 1: DiskPressure=True with reason KubeletHasDiskPressure

When free space or free inodes on the kubelet filesystem (`nodefs`, typically the filesystem of `/var/lib/kubelet`) or the image filesystem (`imagefs`, the Docker or containerd root) fall below the kubelet hard eviction thresholds, kubelet sets `DiskPressure=True` with reason `KubeletHasDiskPressure`, the node gets the taint `node.kubernetes.io/disk-pressure:NoSchedule`, and kubelet evicts Pods until the signal recovers. Events repeat `EvictionThresholdMet` with `Attempting to reclaim ephemeral-storage`. The kubelet journal shows the same from inside:

```text
"Failed to admit pod to node" pod="nativestor-system/topolvm-node-<id>" nodeCondition=["DiskPressure"]
"Eviction manager: attempting to reclaim" resourceName="ephemeral-storage"
"Eviction manager: must evict pod(s) to reclaim" resourceName="ephemeral-storage"
"Eviction manager: cannot evict a critical pod" pod="kube-system/kube-ovn-cni-<id>"
```

`Failed to admit pod to node` means kubelet rejects new Pods, including DaemonSet Pods such as `topolvm-node`, while the condition holds. Critical Pods (for example Kube-OVN and `kube-proxy`) are not evicted; everything else on the node is a candidate. Hard thresholds have no grace period.

The threshold that sets the taint is the kubelet `evictionHard` value on the node, not the 80% alert. The upstream defaults, as read from `configz` on ACP nodes:

```text
evictionHard:
  memory.available: 100Mi
  nodefs.available: 10%
  nodefs.inodesFree: 5%
  imagefs.available: 15%
  imagefs.inodesFree: 5%
  pid.available: 10%
```

With images on `/`, `imagefs.available: 15%` means eviction starts at about 85% used; otherwise `nodefs.available: 10%` (about 90% used) applies. `evictionSoft` and `evictionSoftGracePeriod` are absent unless an administrator added them. When `findmnt` shows `/var/lib/kubelet` and the runtime root on the same device, one full disk trips both signals, and image garbage collection cannot meet the `imagefs` floor if non-image data on that device filled it.

Eviction can hide behind another fault: Pods that first restarted on a database connection error can keep restarting after the database recovers because the nearly full root filesystem keeps kubelet evicting them. A small root filesystem (for example about 30Gi with containerd on it) can lose its business Pods to eviction, which surfaces as missing Pod metrics or a failed scale-up.

### Cause 2: df Use% is high and du names one directory

`df -h` on the alerted mount is high, `df -i` still has free inodes, and `du -x -d 1` names a single top directory. Common ACP directories:

| Path | Contents |
|---|---|
| `/cpaas/data/elasticsearch` | Platform log store (Elasticsearch indices); usually almost all of `/cpaas` on a log node |
| `/cpaas/data/kafka0`, `/cpaas/data/zookeeper` | Log pipeline Kafka data and ZooKeeper state |
| `/cpaas/log`, `/cpaas/audit`, `/cpaas/event` | Log collector local queue |
| `/cpaas-backup` | Local etcd backups |
| `/var/lib/docker/overlay2`, `/var/lib/containerd` | Images and container writable layers |
| `/var/lib/kubelet/pods/<uid>/volumes/` | Pod volumes, usually PVCs, not node image cache |

On a workload cluster node, `/cpaas` mainly holds that cluster's monitoring and log data. Log retention is set in the console under **Platform Management** > **App Marketplace Management** > **Cluster Plugins**, on the installed log storage plugin (Elasticsearch or ClickHouse).

The top directory is not always a platform path. It can be an application log directory on the root filesystem (for example `/data/log`), a `/data` directory that is not its own mount, image and CLI tarballs (`*.tar`) left in a home directory, a large file uploaded to `/`, installation packages and their extracted files (the platform does not need installation packages that were already used and does not restore deleted ones), historical `atop` data under `/var/log/atop`, or a host directory that business containers write into through a `hostPath` volume. For these, the owner of the directory decides what can go.

A `hostPath` writer can also take the node offline. A Pod with a toleration `operator: Exists` and no `key` matches every taint, including `node.kubernetes.io/disk-pressure`, so the taint does not keep that Pod off the node it is filling.

## Resolution

Free the filesystem that `findmnt` binds to the crossed signal before restarting kubelet or deleting Pods. Restarting kubelet deletes no data. Never `rm -rf /var/lib/containerd` or `/var/lib/kubelet` to clear `DiskPressure`.

### Cause 1: DiskPressure=True with reason KubeletHasDiskPressure

1. Read the thresholds the running kubelet uses:

   ```bash
   kubectl get --raw "/api/v1/nodes/<node>/proxy/configz" \
     | jq '.kubeletconfig | {evictionHard, evictionSoft, evictionSoftGracePeriod, evictionPressureTransitionPeriod}'
   ```

2. Free space on that filesystem (Cause 2) until available bytes and inodes are back above the thresholds. If `nodefs` and `imagefs` share one device, reclaim either images or the non-image directory `du` names; if they are different devices, only the device of the crossed signal matters.
3. The condition clears by itself after `evictionPressureTransitionPeriod` once the signal recovers; do not patch the condition or remove the taint by hand. Keep node disk usage below the eviction line afterwards (below about 85% when images share `/`) and shorten log retention if log data is what grows.
4. Do not start a large export (for example a Prometheus TSDB dump) while `DiskPressure` is true; wait until both source and destination have headroom.

### Cause 2: df Use% is high and du names one directory

Do not delete the top directory until you know what it is. Route by path:

- `/var/lib/docker`, `/var/lib/containerd`: image and container cleanup; see [Container image garbage collection on ACP nodes](./Container_image_garbage_collection_on_ACP_nodes.md).
- `/cpaas` Elasticsearch data: [/cpaas filled by Elasticsearch audit indices or leftover Elasticsearch data on ACP](./cpaas_filled_by_Elasticsearch_audit_indices_or_leftover_Elasticsearch_data_on_ACP.md), or [/cpaas/data full with ZooKeeper down or Elasticsearch on the root disk on ACP](./cpaas_data_full_with_ZooKeeper_down_or_Elasticsearch_on_the_root_disk_on_ACP.md) when ZooKeeper does not start or Elasticsearch shares the root disk.
- `/cpaas-backup`: etcd backup retention; see Cause 3 of [etcd backup dates missing in the console, backup tab gone, duplicate copies, or retention to change on ACP](./etcd_backup_dates_missing_in_the_console_backup_tab_gone_duplicate_copies_or_retention_to_change_on_ACP.md).
- `/var/lib/kubelet/pods/<uid>/volumes/kubernetes.io~csi/`: expand or clean that PVC; it is not node scratch space.
- An application or site directory (`/data`, `/data/log`, a `hostPath` directory, a home directory, `/var/log/atop`): find who writes it (below), then clean it with the owner's agreement or move the files to a filesystem with a different `SOURCE` in `findmnt`. If `/data` is not its own mount, it shares `/`.

To find Pods that write into a host directory, list every `hostPath` volume and match the path `du` named:

```bash
kubectl get pod -A -o json \
  | jq -r '.items[] | .metadata.namespace as $ns | .metadata.name as $p | .spec.nodeName as $n | (.spec.volumes // [])[] | select(.hostPath) | "\($n) \($ns)/\($p) \(.hostPath.path)"' \
  | grep '<host-dir>'
ls -lt <host-dir> | head
```

To see whether that Pod tolerates every taint:

```bash
kubectl get pod -n <namespace> <pod> -o jsonpath='{range .spec.tolerations[*]}{.key}{" "}{.operator}{" "}{.effect}{" "}{.tolerationSeconds}{"\n"}{end}'
```

A line with an empty key and `Exists` is the match-all toleration; narrowing it is the workload owner's decision.

> **Warning:** Deleting files in a host directory that a running container writes to removes that application's data and may break it, and files the application keeps open stay allocated until it closes them. Precondition: `du` named this directory, the owner confirmed which files are disposable (rotated logs, test output), and you have the list of files. Rollback: none; copy the files elsewhere first if in doubt.

```bash
find <host-dir> -xdev -type f -mtime +7 -print
find <host-dir> -xdev -type f -mtime +7 -delete
```

Adjust `-mtime` to the retention the owner agreed. For `atop` history, the retention is set in the `atop` service configuration of the OS distribution; trimming old files under `/var/log/atop` frees the space immediately.

## Diagnostic Steps

1. Bind the alert to one node, one mount, and one time:

   ```bash
   kubectl get node <node> -o jsonpath='{range .status.conditions[*]}{.type}{" "}{.status}{" "}{.reason}{" "}{.message}{"\n"}{end}'
   kubectl describe node <node> | sed -n '/Taints:/,/Unschedulable:/p'
   findmnt -T /var/lib/kubelet -o TARGET,SOURCE,FSTYPE
   findmnt -T /var/lib/containerd -o TARGET,SOURCE,FSTYPE
   df -hT / /var /var/lib /cpaas
   df -i / /var /var/lib /cpaas
   ```

   Skip a path that does not exist. The same `SOURCE` for `/var/lib/kubelet` and the runtime root means `nodefs` and `imagefs` are one pressure domain. Expected for Cause 1: `DiskPressure True KubeletHasDiskPressure`.

2. If `DiskPressure` is `True`, list evictions and admission failures:

   ```bash
   kubectl get events -A --field-selector reason=Evicted --sort-by='.lastTimestamp'
   kubectl get events -A --field-selector reason=FailedScheduling | grep disk-pressure
   journalctl -u kubelet --since "1 hour ago" | grep -E 'Failed to admit pod|Eviction manager' | tail -n 20
   ```

3. Rank directories on the full mount, staying on one filesystem, and walk into the largest entry until the owner is obvious:

   ```bash
   du -x -d 1 -h <mount> | sort -h | tail -n 20
   cd <largest-dir> && du -sh * | grep G
   ```

4. If `df -i` rather than `df -h` is exhausted, use the inode article linked in the Issue.
5. If `df` and `du` disagree by more than a few percent, look for deleted files that a process still holds open (`lsof +L1`) and for data hidden under a mount point before deleting more files.
6. If the filesystem is full and `DiskPressure` never became `True`, see Cause 4 of the kubelet eviction article linked in the Issue.
