---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Pod stuck in Terminating with StopContainer DeadlineExceeded because NFS clients share one NFSv4 identity on ACP

## Issue

A Pod that mounts NFS storage does not finish deleting and stays in `Terminating`. On its node:

- `crictl rm -f <container-id>` fails, and the container is still `Running` afterwards:

  ```text
  "StopContainer from runtime service failed" err="rpc error: code = DeadlineExceeded desc = context deadline exceeded"
  ```

- The kubelet journal repeats `Container termination failed with gracePeriod`, `Kill container failed`, `StopPodSandbox from runtime service failed`, `KillContainerError` and `KillPodSandboxError` for the Pod.
- A kernel thread of the NFS client state manager for the NFS server (shown by `ps` as `[<nfs-server>-manager]`, often truncated) is in `D` (uninterruptible sleep) state.

At the same time the NFS mounts look healthy: `df -hT` lists them, and `ls` on the mounted directories returns their contents.

## Root Cause

### Cause 1: several NFS clients present the same NFSv4 client identity to the server

An NFSv4 client identifies itself to the server with a client ID string. By default the Linux client builds this string from the node's hostname, unless the `nfs` kernel module parameter `nfs4_unique_id` adds a unique value. When two or more machines mount the same NFS server with the same hostname, for example a test node and a production node in different clusters that were given the same node name, the server sees them as one client. The NFSv4 open and lease state of one machine is then treated as belonging to the other.

The state manager of the affected node is left waiting on the server while it tries to recover and reclaim its open state, and it stays in `D` state. Every operation that has to close files on that mount waits behind it. The container runtime cannot stop the container within its deadline, so `StopContainer` and `StopPodSandbox` return `DeadlineExceeded`, and the Pod never leaves `Terminating`. Simple reads such as `ls` and `df` can still succeed, which hides the problem.

## Resolution

### Cause 1: several NFS clients present the same NFSv4 client identity to the server

1. List every machine that mounts the NFS server, in all clusters and outside them, and compare their hostnames. Run on each of them:

   ```bash
   hostname
   mount -t nfs4 | grep <nfs-server>
   cat /sys/module/nfs/parameters/nfs4_unique_id
   ```

   Machines that share a hostname and have an empty or equal `nfs4_unique_id` collide.

2. Give every machine that mounts this NFS server a different `nfs4_unique_id`, both at runtime and persistently. Generate a new value for each machine; do not copy one value to several machines.

   ```bash
   ID=$(uuidgen)
   echo "$ID" > /sys/module/nfs/parameters/nfs4_unique_id
   echo "options nfs nfs4_unique_id=$ID" > /etc/modprobe.d/nfs-unique-id.conf
   cat /sys/module/nfs/parameters/nfs4_unique_id
   ```

   The file in `/etc/modprobe.d/` makes the value survive a reboot or a reload of the `nfs` module. To roll back, remove `/etc/modprobe.d/nfs-unique-id.conf` and write an empty value to the parameter. `nfs4_unique_id` is a Linux kernel NFS client parameter; it is not an ACP setting.

3. Check that the stuck Pod finishes terminating and that the state manager thread leaves `D` state:

   ```bash
   kubectl get pod -n <namespace> <pod-name> -o wide
   ps -eo pid,stat,comm | awk '$2 ~ /^D/'
   ```

4. To prevent the collision for new machines, give every node that mounts shared NFS storage a unique hostname, and set a unique `nfs4_unique_id` as part of node preparation.

## Diagnostic Steps

1. Confirm that the runtime cannot stop the container and that kubelet reports the same:

   ```bash
   crictl ps -a | grep <pod-name>
   crictl rm -f <container-id>
   journalctl -u kubelet --since "10 minutes ago" | grep -i -E "<pod-name>|DeadlineExceeded|KillPodSandbox"
   ```

   Expected for this cause: `DeadlineExceeded` from `StopContainer`, and the container stays `Running`.

2. Find processes in `D` state and read the kernel stack of the NFS state manager thread:

   ```bash
   ps aux | awk '$8 ~ /^D/'
   cat /proc/<pid>/stack
   ```

   Expected for this cause: the stack runs through the NFSv4 state recovery path, for example:

   ```text
   rpc_wait_bit_killable [sunrpc]
   nfs4_run_open_task [nfsv4]
   nfs4_open_recover_helper [nfsv4]
   nfs4_open_recover [nfsv4]
   nfs4_open_expired [nfsv4]
   nfs4_do_reclaim [nfsv4]
   nfs4_state_manager [nfsv4]
   nfs4_run_state_manager [nfsv4]
   ```

   A stack that waits in a plain read or write path with an unreachable server (`df` hangs, `ls` hangs) points at server or network reachability instead.

3. Confirm that the mounts themselves respond:

   ```bash
   df -hT | grep nfs
   ls /var/lib/kubelet/pods/<pod-uid>/volumes/kubernetes.io~nfs/<volume-name>/
   ```

   Expected for this cause: both return normally, while the container still cannot be stopped.

4. Compare hostnames and `nfs4_unique_id` across all machines that mount the same NFS server, as in Resolution step 1. A shared hostname with no unique `nfs4_unique_id` confirms this cause.
