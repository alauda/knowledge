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

# kube-apiserver readiness alerts and etcd leader changes from disk or backup IO on ACP

## Issue

The control plane is unstable, and the cause is the disk under etcd rather than a bad etcd member. Typical reports:

- The platform cannot be opened and returns HTTP 500, `X-Error: 504`, or 502 on some pages; the console is slow, or a kube-apiserver unavailable alert fires.
- kube-scheduler and kube-controller-manager sit in `CrashLoopBackOff` with hundreds of restarts, or a batch of controllers restart together with `leader election lost`.
- On a master, `kubectl get node` answers `The connection to the server <VIP>:6443 was refused - did you specify the right host or port?` (or the same for `127.0.0.1:6443`).
- etcd changes leader several times in one day, and `etcdctl` or compaction never finishes. Logs repeat `leader failed to send out heartbeat on time; took too long, leader is overloaded likely from slow disk`, `apply request took too long`, `slow fdatasync`, `wal: sync duration`, `server is likely overloaded`, or `"msg":"db file is flocked by another process, or taking too long","path":"/var/lib/etcd/member/snap/db"`.
- A `/readyz` check fails with `[-]linearizable_read failed: etcdserver: leader changed` and status 503, or an upgrade fails with `etcdserver: leader changed`.
- Nodes become `NotReady`, and master CPU sits near 100% while etcd disk throughput collapses.
- The console shows a kube-apiserver readiness probe failure alert.

## Root Cause

### Cause 1: the kube-apiserver readiness probe failed while an etcd backup was running

A kube-apiserver readiness probe failure alert is timestamped on top of a scheduled etcd backup. The backup's IO makes etcd slower than the probe. The platform health check runs every second so that a bad static Pod is removed from service quickly; when a round trip takes longer than that during the backup, the probe fails even though the API server process is fine. This alert does not affect normal API server operation, platform stability, or business traffic, and it is not a reason to rebuild the member or raise the etcd quota.

### Cause 2: etcd leader changes and compaction cannot finish because the etcd disk is too slow

etcd keeps electing a new leader, and interactive `etcdctl` or compaction does not complete, because the disk under `/var/lib/etcd` cannot finish `fdatasync` in time. WAL `fdatasync` of several seconds (for example about 6.5 s against an expected 1 s) delays heartbeats to the peers and elects a new leader; kube-apiserver then times out into etcd and controllers lose their leases. Measured examples on the etcd directory:

- reads and writes around 800 KB/s, with leader changes and compaction that never finishes;
- 368 kB/s and 149 kB/s (`dd ... bs=8k count=10000 oflag=direct`) with the API server and etcd restarting repeatedly and `db file is flocked by another process, or taking too long`;
- 159 kB/s on a single-master global whose disk is shared storage used by other virtual machines, with kube-scheduler and kube-controller-manager over 450 restarts and `failed to renew lease kube-system/kube-scheduler: timed out waiting for the condition`;
- 1.1 MB/s, or 2.7 to 5.9 MB/s, on clusters with dozens of leader changes in one day, and Disk IO Time of 350 to 900 ms on the device;
- throughput that drops from about 31.5 MB/s to about 1.7 MB/s when the host is busy, IaaS disk fluctuation, or a disk whose `dmesg` is full of I/O errors.

Stopping kube-apiserver and compacting one node at a time does not remove the cause. Changing `heartbeat-interval` and `election-timeout` does not shorten a switch that already lasts more than 10 seconds, and adding CPU cores to the master does not make the console fast while the disk stays slow. On a cluster with a self-built VIP, `kubectl` can be refused on the VIP and on `127.0.0.1:6443` while the `etcd` and `alive` containers are `Up`; restarting `alive` does not help, and recovery waits on the disk.

### Cause 3: Elasticsearch, etcd, and /var/lib/containerd are on one disk

Master nodes look unhealthy, load and CPU climb, and etcd slows down. `findmnt` shows `/var/lib/etcd`, `/var/lib/containerd`, and the Elasticsearch data path on the same device, and Elasticsearch performs two to three thousand IO operations per second on it. etcd does not have a disk of its own.

### Cause 4: etcd-shark is the top CPU process and etcd-directory IO latency spikes

Nodes occasionally go `NotReady`. Host load and I/O latency under `/var/lib/etcd` jump together, and the process at the top of CPU is the `etcd-shark` scaling plugin. Uninstalling that extension plugin removes the extra IO, and a 4k direct read and write on the etcd directory then shows no abnormal fluctuation. A later storage fluctuation can bring the symptom back, so the etcd directory should still be on a dedicated high-performance disk.

### Cause 5: storage port errors on the virtualization platform cause leader switches and API server restarts

The business cluster responds slowly, several components fail, etcd keeps changing leader, and kube-apiserver cannot connect to etcd and restarts. The virtualization platform logs errors on a storage port. Closing that error-prone link recovers cluster performance; no etcd membership change is needed.

## Resolution

### Cause 1: the kube-apiserver readiness probe failed while an etcd backup was running

Confirm that the alert time matches a running etcd backup Pod:

```bash
kubectl get pods -A | grep -i etcd-backup
kubectl -n kube-system get pods -l component=kube-apiserver
kubectl -n kube-system get pods -l component=etcd
```

If the static Pods are `Running` and the alert window is the backup window, ignore this readiness alert. Do not compact, defragment, or delete a member because of it. If the same probe fails when no backup is running, check Causes 2 and 3.

### Cause 2: etcd leader changes and compaction cannot finish because the etcd disk is too slow

1. Measure the disk (see Diagnostic Steps) and compare it with the etcd disk requirements there. When the disk is shared storage used by other virtual machines, fix it on the storage side first; on a single-master global, adjusting the shared storage raised `dd` from 159 kB/s to 9.4 MB/s and the platform recovered without an etcd change.
2. Otherwise move `/var/lib/etcd` to a faster dedicated disk (a low-latency local SSD for the etcd WAL, for example above 2000 IOPS and 200 MB/s per device), one member at a time, and only while the other members are healthy. Take an etcd snapshot from a healthy member first, as described in "etcd reports database space exceeded, or compaction frees only tens of megabytes on ACP".
3. Create a filesystem on the new disk. Identify it with `lsblk`, and use the type of the node's existing data mounts (`df -T`); the block below is the xfs form.

   > **Warning:** `mkfs` destroys every block on `/dev/<new-disk>`. Run it only when `lsblk` shows that the device is the unused replacement, not the system disk and not the disk that currently holds `/var/lib/etcd` or Elasticsearch. This is irreversible.

   ```bash
   lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,FSTYPE,MODEL
   df -T /var/lib/etcd
   sudo mkfs.xfs /dev/<new-disk>
   ```

4. Stop etcd on this member and copy the data.

   > **Warning:** Moving the manifest stops etcd on this node. One member only, quorum must remain, in a maintenance window. Rollback before the data directory is switched: `sudo mv /tmp/etcd.yaml.diskmove /etc/kubernetes/manifests/etcd.yaml`.

   ```bash
   sudo mv /etc/kubernetes/manifests/etcd.yaml /tmp/etcd.yaml.diskmove
   # wait until kubectl -n kube-system get pod etcd-<node-name> no longer shows it
   sudo mkdir -p /mnt/etcd-new
   sudo mount /dev/<new-disk> /mnt/etcd-new
   sudo rsync -aHAX /var/lib/etcd/ /mnt/etcd-new/
   sudo du -sh /var/lib/etcd /mnt/etcd-new
   findmnt /var/lib/etcd || true
   ```

5. Switch `/var/lib/etcd` to the new disk and start etcd again.

   > **Warning:** This takes `/var/lib/etcd` off the old device. Do it only after `du` on `/mnt/etcd-new` matches `/var/lib/etcd` and on the member you just stopped. Rollback while the manifest is still aside: unmount the new disk from `/var/lib/etcd`, put the old directory or the old mount back, and move the manifest back.

   ```bash
   sudo umount /mnt/etcd-new
   mount_target=$(findmnt -n -T /var/lib/etcd -o TARGET)
   if [ "$mount_target" = "/var/lib/etcd" ]; then sudo umount /var/lib/etcd; else sudo mv /var/lib/etcd /var/lib/etcd.old-disk; fi
   sudo mkdir -p /var/lib/etcd
   uuid=$(sudo blkid -s UUID -o value /dev/<new-disk>)
   fstype=$(sudo blkid -s TYPE -o value /dev/<new-disk>)
   echo "UUID=${uuid} /var/lib/etcd ${fstype} defaults,noatime 0 2" | sudo tee -a /etc/fstab
   sudo mount /var/lib/etcd
   sudo mv /tmp/etcd.yaml.diskmove /etc/kubernetes/manifests/etcd.yaml
   ```

6. Wait until this member is healthy in `endpoint status` before moving the next master. Compaction, defragmentation, and disabling log collection on a business cluster give only limited relief while the disk waits for replacement.

The platform defaults for the timers, also when the etcd manifest does not set them, are `heartbeat-interval=100` (ms) and `election-timeout=1000` (ms).

### Cause 3: Elasticsearch, etcd, and /var/lib/containerd are on one disk

Only when `findmnt` shows one source for `/var/lib/etcd`, `/var/lib/containerd`, and the Elasticsearch data directory: move `/var/lib/etcd` onto a new disk used only by etcd, with the procedure in Cause 2. Elasticsearch stays on the old device, and etcd `fdatasync` no longer waits behind it. When the master is a virtual machine and every virtual disk is a volume on one shared storage pool, a second virtual disk does not fully isolate etcd; keep business workloads, including Elasticsearch, off the masters.

### Cause 4: etcd-shark is the top CPU process and etcd-directory IO latency spikes

1. Confirm the plugin:

   ```bash
   kubectl get pods -A -o wide | grep etcd-shark || true
   kubectl get minfo -A | grep -i etcd-shark || true
   ```

2. Uninstall it.

   > **Warning:** Deleting the `etcd-shark` plugin object uninstalls that scaling extension. Only when the process list and the IO spike both name `etcd-shark`. Save the object first. Rollback: `kubectl apply -f /tmp/etcd-shark-plugin.yaml`.

   ```bash
   kubectl get minfo -n <namespace> <etcd-shark-minfo> -o yaml > /tmp/etcd-shark-plugin.yaml
   kubectl delete minfo -n <namespace> <etcd-shark-minfo>
   ```

3. If the 4k direct IO test on the etcd directory is bad again later, apply Cause 2.

### Cause 5: storage port errors on the virtualization platform cause leader switches and API server restarts

Collect the storage-port errors from the virtualization platform and close or repair the error-prone link there. `endpoint status` and the API server restart counts then settle without an etcd change.

## Diagnostic Steps

```bash
findmnt -no SOURCE,FSTYPE,TARGET /var/lib/etcd
findmnt -no SOURCE,FSTYPE,TARGET /var/lib/containerd
iostat -xm 1 5
kubectl -n kube-system logs etcd-<node-name> --tail=200 | grep -E "elected leader|leader changed|slow fdatasync|slow disk" || true
kubectl -n kube-system exec etcd-<healthy-node> -- etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint status -w table
ps -eo pid,pcpu,comm,args --sort=-pcpu | head -20
dmesg -T | grep -iE 'I/O error|blk_update_request' | tail -n 30 || true
```

Leader-change counts are also in `etcd_server_leader_changes_seen_total` in the platform monitoring, and on the `cluster/etcd Metrics` dashboard as "Leader Changes in 1 day". Do not move a disk on the counter alone.

Direct IO sample on the etcd directory:

> **Warning:** The `dd` write issues direct IO on the filesystem that holds `/var/lib/etcd` and can itself delay Raft. Run it only to confirm a slow-disk signature already hinted by the etcd log, in a maintenance window, and delete the test file afterwards. Do not point `of=` at a device node.

```bash
sudo dd if=/dev/zero of=/var/lib/etcd/test bs=8k count=10000 oflag=direct
sudo dd if=/var/lib/etcd/test of=/dev/null bs=8k count=10000 iflag=direct
sudo rm -f /var/lib/etcd/test
```

etcd disk requirements:

| Measure | Minimum | Recommended |
|---|---|---|
| Sequential write IOPS | 50 | 500 |
| Disk bandwidth | 10 MB/s | 100 MB/s |
| Sequential 8 kB writes with `fdatasync` | 50 writes in 10 ms | 500 writes in 2 ms |

- A readiness alert that lines up with an `etcd-backup` Pod, with both static Pods `Running`: Cause 1.
- `slow fdatasync` or `leader is overloaded likely from slow disk`, and a dedicated etcd device far below the minimum: Cause 2.
- The same `findmnt` source for `/var/lib/etcd` and the Elasticsearch data path: Cause 3.
- `etcd-shark` at the top of CPU with an IO spike under `/var/lib/etcd`: Cause 4.
- Storage-port errors on the virtualization platform: Cause 5.
- Local `https://127.0.0.1:6443/healthz` answers and etcd is stable, but the VIP does not: see "API VIP unreachable, load balancer health checks off, or one kube-apiserver behind the VIP hangs on ACP".
- `database space exceeded`, or compaction frees little: see "etcd reports database space exceeded, or compaction frees only tens of megabytes on ACP".
