---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.16.x
---

# Argo CD Redis HA HAProxy is OOMKilled at startup at any memory limit because containerd has LimitNOFILE infinity on ACP

## Issue

After the container runtime of the nodes was switched from Docker to containerd, the `haproxy` container of the Argo CD Redis HA deployment is `OOMKilled` as soon as it starts and keeps restarting. Raising its memory limit does not help: it is still killed at 512Mi, at 8Gi and at 16Gi.

The kernel log of the node shows a memory cgroup OOM with `haproxy` as the victim, a huge virtual size, and anonymous memory that fills the whole limit:

```text
constraint=CONSTRAINT_MEMCG
memory: usage 2097152kB, limit 2097152kB
Killed process <pid> (haproxy)
total-vm:922804608kB, anon-rss:2093696kB, file-rss:4800kB
```

HAProxy is killed even when it is started with an empty configuration (`haproxy -f <empty.cfg>`), while a configuration check only (`haproxy -c -f <file>`) succeeds. Traffic, the number of Redis connections and the size of the configuration are therefore not the cause.

## Root Cause

### Cause 1: the containerd service has LimitNOFILE=infinity, so the container gets a huge open-files limit

On the affected nodes, the containerd systemd unit sets `LimitNOFILE=infinity`, while the nodes that work run containerd (or Docker) with `LimitNOFILE=1048576`. Containers created by that containerd get an extremely large open-files limit: inside the `haproxy` container both the soft and the hard `nofile` limit are `1073741816`.

When `maxconn` is not set explicitly, HAProxy derives its connection limit from the open-files limit (`ulimit -n`) and sizes its file-descriptor structures from it during startup. With a limit of about one billion, the startup allocates a very large address space (the `total-vm` of about 880 GiB above) and fills the memory cgroup with anonymous memory, so the kernel kills the process at any realistic memory limit. A configuration check does not run this initialization, which is why `-c` succeeds.

Switching to containerd does not cause this by itself; the cause is the `LimitNOFILE` value of the containerd service on the affected nodes. `infinity` in the unit and `1073741816` in the container are two views of the same problem: compare the unit, the running containerd process and the container separately.

## Resolution

### Cause 1

1. On an affected node and on a working node, compare the containerd unit and the limit of the running process:

   ```bash
   systemctl cat containerd | grep -n -i limitnofile
   systemctl show containerd -p MainPID -p LimitNOFILE -p LimitNOFILESoft
   grep 'Max open files' /proc/$(systemctl show containerd -p MainPID --value)/limits
   ```

   This cause is confirmed when the affected node shows `LimitNOFILE=infinity` (or a value of about one billion), and the working node shows `1048576`.

2. Save the current unit, then set `LimitNOFILE` to the value of the working nodes. Use a drop-in, or change the existing line in the unit file that sets `infinity` (for example `/etc/systemd/system/containerd.service`):

   ```bash
   systemctl cat containerd > /root/containerd.unit.before
   sudo systemctl edit containerd
   ```

   Content of the drop-in:

   ```ini
   [Service]
   LimitNOFILE=1048576:1048576
   ```

3. Apply the change.

   > **Warning:** Restarting containerd and kubelet briefly interrupts container management on the node (Pod creation, probes and logs), and running workloads on that node can be affected. Do it in a maintenance window, one node at a time, and only on nodes where step 1 showed `infinity` for containerd. `systemctl daemon-reload` alone does not change the limit of the running process. Rollback: remove the drop-in (`sudo rm /etc/systemd/system/containerd.service.d/override.conf`) or restore the line from `/root/containerd.unit.before`, then run the same commands again.

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart containerd
   sudo systemctl restart kubelet
   systemctl show containerd -p LimitNOFILE -p LimitNOFILESoft
   ```

   Expected: `LimitNOFILE=1048576` and `LimitNOFILESoft=1048576`.

4. Existing containers keep the limit they were created with. Recreate the Argo CD Redis HA HAProxy Pods on the fixed node so they get the new limit:

   > **Warning:** Deleting the HAProxy Pods interrupts access to Argo CD's Redis until the new Pods are Ready. Only after step 3 shows the new limit. The Deployment recreates the Pods; there is nothing to roll back.

   ```bash
   kubectl get pod -A -o wide | grep -i haproxy
   kubectl -n <argocd-namespace> delete pod <redis-ha-haproxy-pod>
   ```

5. Check the limit inside the new container (step 2 of Diagnostic Steps). It must no longer be `1073741816`. HAProxy then starts with the real configuration, its memory stays stable, the Pod becomes Ready and Argo CD reaches Redis again. If containerd shows the new value but a new container still gets the huge limit, the runtime spec sets the limit explicitly; check the containerd runtime configuration (`containerd config dump`).

Do not work around this by raising the memory limit further, and do not lower `fs.nr_open` first: if the runtime still requests a hard limit above a lowered `fs.nr_open`, new containers can fail to start. `/etc/security/limits.conf` applies to login sessions through `pam_limits`, not to Kubernetes containers.

Setting an explicit `global maxconn` (and, where the HAProxy version supports it, `fd-hard-limit`) makes HAProxy independent of the open-files limit. The HAProxy configuration of Argo CD Redis HA is generated by the operator: the init step copies it from `/readonly/haproxy.cfg` to `/data/haproxy.cfg`, so editing the file inside the container is lost on the next restart or reconcile. Fix the node limit as above instead.

## Diagnostic Steps

1. Confirm a memory cgroup OOM at startup, not a slow growth under load:

   ```bash
   kubectl -n <argocd-namespace> describe pod <redis-ha-haproxy-pod> | grep -A5 'Last State'
   dmesg -T | grep -E 'CONSTRAINT_MEMCG|Killed process .*\(haproxy\)' | tail
   ```

   Expected for this cause: `Reason: OOMKilled` right after each start, `Killed process ... (haproxy)` with a `total-vm` of hundreds of GiB and an `anon-rss` equal to the limit.

2. Read the open-files limit of the HAProxy container on the node. The container restarts too fast for `kubectl exec`, so read it from the node:

   ```bash
   crictl ps -a --name haproxy
   crictl inspect <container-id> | grep -m1 '"pid"'
   grep 'Max open files' /proc/<pid>/limits
   ```

   Expected for this cause: soft and hard limit `1073741816`. On a working node: `1048576`. For a container that keeps running, `kubectl exec <pod> -c haproxy -- sh -c 'ulimit -Sn; ulimit -Hn'` shows the same values.

3. Optionally, prove the trigger in an isolated test container that uses the same HAProxy image, not in the running Pod. Lower both the soft and the hard limit for this one process:

   ```bash
   ( ulimit -Sn 65536 && ulimit -Hn 65536 && exec haproxy -db -f /tmp/empty-haproxy.cfg )
   ```

   With the lower limit, HAProxy no longer runs out of memory and exits because the empty configuration has no listener. That exit is the expected result of the test; it does not mean that Redis HA is repaired.

4. If the limit in the container is normal (for example `1048576`) and HAProxy is still killed, this cause does not apply. Check whether the memory grows with traffic and the real memory needs of the workload instead.
