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
  - "4.5.1"
---

# Node upgrade stuck on a broken node runtime: runc, docker-runc, nvidia runtime, or a Docker version loop on ACP

## Issue

A node upgrade does not finish because the container runtime on one node does not work. Typical reports:

- The node-upgrade Pod stays `Creating`, and `cri-upgrade` is the only unhealthy container.
- The upgrade reports an MD5 mismatch on `runc` or `containerd`, or the containerd stage hangs and no Pod can be created on the node; `runc -v` prints `Segmentation fault`.
- After a kernel reboot the node is `Ready`, kubelet is logging errors, and Pods in `cpaas-system` never start.
- After an OVN upgrade, `ovn-controller` logs `ovs_thread(ovn-controller)|EMER|pthread_create failed: Operation not permitted`.
- New Pods fail before they run with `init seccomp caused permission denied` on the pause container.
- After a reboot Docker crash-loops because it cannot execute `/usr/bin/nvidia-container-runtime`.
- The cluster page keeps showing the cluster as upgrading while Docker on a host restarts again and again and the `upgrade-cri` Pod is recreated in a loop.
- After the `global` cluster upgrade to ACP 4.5.1, one node still reports the old containerd version in the platform, although `containerd --version` on the node shows the upgraded version, and the node's `upgrade-cri` Pod does not finish.

Related articles: "Node upgrade stalls at the Kubernetes stage: NotReady node, Calico, batch job, or apiserver manifest backup on ACP" covers failures after the runtime works; "Container runtime conflicts on ACP nodes: Docker, podman, docker-runc, and overwritten runtime binaries" covers runtime conflicts outside an upgrade.

## Root Cause

### Cause 1: runtime binaries on the node do not match a healthy node

`runc`, `containerd`, or the docker binaries on the failing node are corrupt or are not the bytes shipped to the other nodes. `md5sum` differs, or `runc -v` differs or prints `Segmentation fault`, while the package version string can still look the same. Restarting docker and kubelet does not help. The same mismatch shows up as:

- the upgrade Pod remaining `Creating` with only `cri-upgrade` abnormal;
- a node that is `Ready` after a kernel reboot, with kubelet errors and `cpaas-system` Pods that never start;
- the containerd stage hanging on a node, after which no Pod can be created; `runc -h`, `-v`, and `--version` all return `Segmentation fault` for `/usr/bin/runc`;
- an MD5 check on `runc` or `containerd` that fails during the upgrade, typically after the copy of the binary to the node was interrupted.

Repair needs a login on that node, so have working node credentials before a production upgrade.

### Cause 2: docker installed on the node replaced runc, and ovn-controller cannot start threads

`ovs` / `ovn-controller` repeats `pthread_create failed: Operation not permitted`, while cgroup and process-count limits are not exhausted. This node's `runc` version is not the version on the other nodes, and docker is installed on this node; that installation replaced `runc`.

### Cause 3: docker-runc from an OS upgrade breaks the pause container with init seccomp

The pause container fails with `init seccomp caused permission denied`. The node OS was upgraded, and a `docker-runc` binary is now on the path. Removing that binary lets pause and the other containers start.

### Cause 4: daemon.json still points at a missing nvidia-container-runtime

After an upgrade to 4.0.12, a reboot leaves docker crash-looping. `/usr/bin/nvidia-container-runtime` does not exist, and `/etc/docker/daemon.json` still sets `runtimes.nvidia.path` to that path; the docker log says the file cannot be executed. After docker itself starts, kubelet still fails because the connection to `/run/cri-dockerd.sock` is refused until `cri-docker` is restarted.

### Cause 5: Docker restarts in a loop because upmachine and upmachinepool name a different Docker version

The cluster stays in the upgrading state, Docker on one host restarts over and over, and the `upgrade-cri` Pod is recreated each time. On the global cluster, the Docker version in `spec` of the `upmachine` and `upmachinepool` objects for that host is not the Docker version installed on the host. The upgrade keeps trying to converge the host to the version in those objects, so it repeats the Docker upgrade and restarts Docker on every pass. If the platform components are also largely abnormal, repair them first; the Docker loop continues until both objects name the host's real version.

### Cause 6: a containerd process started from a command line or a script is running on the node

A containerd process that was started from the command line or a script, not by the platform's `containerd` systemd service, was running on the node during the upgrade. On that node `containerd --version` already reported the upgraded version, but the platform still showed the old containerd version for the node and the node's `upgrade-cri` Pod stayed stuck.

## Resolution

Run host commands on the failing node. Compare binaries and file metadata with a node that is already on the target version and is running Pods, called the healthy node below.

### Cause 1: runtime binaries on the node do not match a healthy node

1. On both nodes:

   ```bash
   for b in runc containerd containerd-shim containerd-shim-runc-v2 ctr docker docker-init docker-proxy dockerd; do
     if command -v "$b" >/dev/null 2>&1; then md5sum "$(command -v "$b")"; else echo "missing $b"; fi
   done
   runc -v
   ```

2. Back up the binaries on the failing node, copy the healthy node's binaries to `/var/tmp/runtime-from-healthy/` under the same file names, install them, and restart the runtime.

   > **Warning:** Replacing `dockerd` and restarting it stops every container that runs under it unless Docker `live-restore` is enabled. Restarting `containerd` does not stop running containers with the default `KillMode=process` (check `systemctl show containerd -p KillMode`), but new sandboxes, image pulls, `exec`/`logs`, and status reporting on this node are interrupted until it is back. Only when the checksum or `runc -v` output differs from the healthy node and one of the signatures above is present. Drain the node first when workloads must leave before the restart. Rollback: copy `/var/tmp/runtime-bin.bak` back to `/usr/bin` and restart the same units.

   ```bash
   mkdir -p /var/tmp/runtime-bin.bak
   for b in containerd containerd-shim containerd-shim-runc-v2 ctr docker docker-init docker-proxy dockerd runc; do
     if [ -e "/usr/bin/$b" ]; then cp -a "/usr/bin/$b" "/var/tmp/runtime-bin.bak/$b"; fi
   done
   for b in containerd containerd-shim containerd-shim-runc-v2 ctr docker docker-init docker-proxy dockerd runc; do
     if [ -e "/var/tmp/runtime-from-healthy/$b" ]; then
       install -m "$(stat -c %a "/var/tmp/runtime-from-healthy/$b")" "/var/tmp/runtime-from-healthy/$b" "/usr/bin/$b"
     fi
   done
   systemctl restart containerd kubelet   # add docker on a docker node
   ```

   Skip a binary the healthy node does not have, and restart only the units this node actually uses.

3. Pod creation on the node recovers, and the upgrade continues.

### Cause 2: docker installed on the node replaced runc, and ovn-controller cannot start threads

> **Warning:** Removing docker stops every container that was running under docker on this node. Only when `ovn-controller` logs `pthread_create failed: Operation not permitted`, `runc -v` differs from the other nodes, and docker is installed here on a node that should use the cluster runtime. Rollback: reinstall the same docker packages and restore `/usr/bin/runc` from the backup.

```bash
mkdir -p /var/tmp/runtime-bin.bak
cp -a "$(command -v runc)" /var/tmp/runtime-bin.bak/runc
# Remove the docker packages with the same package manager that installed them.
# Then copy runc from a healthy node that does not have docker:
install -m "$(stat -c %a /var/tmp/runtime-from-healthy/runc)" /var/tmp/runtime-from-healthy/runc /usr/bin/runc
systemctl restart containerd kubelet
```

`ovn-controller` stops emitting `pthread_create failed`.

### Cause 3: docker-runc from an OS upgrade breaks the pause container with init seccomp

> **Warning:** Any runtime path that calls `docker-runc` by name fails until the file is restored. Only when the pause container says `init seccomp caused permission denied` and `command -v docker-runc` finds a binary that appeared with the OS upgrade. Rollback: copy `/var/tmp/docker-runc.bak` back to the path you recorded.

```bash
command -v docker-runc
cp -a "$(command -v docker-runc)" /var/tmp/docker-runc.bak
rm -f "$(command -v docker-runc)"
```

Delete one stuck Pod on the node and confirm that it leaves `ContainerCreating`.

### Cause 4: daemon.json still points at a missing nvidia-container-runtime

> **Warning:** `systemctl restart docker` stops every container on the node, and `cri-docker` and kubelet restart as well, so the node is `NotReady` until they are back. Only when `/usr/bin/nvidia-container-runtime` is absent, `daemon.json` sets `runtimes.nvidia.path` to that path, and the docker log says the file cannot be executed. Rollback: `cp -a /etc/docker/daemon.json.bak /etc/docker/daemon.json && systemctl restart docker`.

```bash
test ! -x /usr/bin/nvidia-container-runtime && echo "binary missing"
cp -a /etc/docker/daemon.json /etc/docker/daemon.json.bak
python3 - << 'PY'
import json
p = "/etc/docker/daemon.json"
with open(p) as f:
    cfg = json.load(f)
rt = cfg.get("runtimes") or {}
nv = rt.get("nvidia") if isinstance(rt, dict) else None
if not isinstance(nv, dict) or nv.get("path") != "/usr/bin/nvidia-container-runtime":
    raise SystemExit("nvidia runtime path is not the missing binary; file left unchanged")
rt.pop("nvidia", None)
if rt:
    cfg["runtimes"] = rt
else:
    cfg.pop("runtimes", None)
with open(p, "w") as f:
    json.dump(cfg, f, indent=2)
    f.write("\n")
PY
systemctl restart docker
systemctl restart cri-docker
systemctl restart kubelet
```

kubelet connects to `/run/cri-dockerd.sock` once `cri-docker` is active.

### Cause 5: Docker restarts in a loop because upmachine and upmachinepool name a different Docker version

1. On the host whose Docker keeps restarting, record the installed Docker version:

   ```bash
   docker version --format '{{.Server.Version}}'
   rpm -qa 2>/dev/null | grep -i docker || dpkg -l 2>/dev/null | grep -i docker
   ```

2. On the global cluster, find the `upmachine` and `upmachinepool` objects for that host and read the Docker version in their `spec`. Drop `-n <namespace>` if `kubectl api-resources` shows the kind is not namespaced.

   ```bash
   kubectl api-resources | grep -i upmachine
   kubectl get upmachine -A -o wide | grep <node-ip-or-name>
   kubectl get upmachinepool -A
   kubectl get upmachine -n <namespace> <upmachine-name> -o yaml | grep -i -n docker
   kubectl get upmachinepool -n <namespace> <upmachinepool-name> -o yaml | grep -i -n docker
   ```

3. Set the Docker version under `spec` in both objects to the version installed on the host (for example `25.0.5-3`).

   > **Warning:** The upgrade controller takes the edited value as the desired Docker version for this host; a wrong value starts a new Docker upgrade and another restart loop. Only when Docker is restarting repeatedly, `upgrade-cri` is being recreated, and the Docker version in both objects differs from the version installed on the host. Save both objects first. Rollback: `kubectl apply -f` the saved files.

   ```bash
   kubectl get upmachine -n <namespace> <upmachine-name> -o yaml > /tmp/upmachine-<upmachine-name>.bak.yaml
   kubectl get upmachinepool -n <namespace> <upmachinepool-name> -o yaml > /tmp/upmachinepool-<upmachinepool-name>.bak.yaml
   kubectl edit upmachine -n <namespace> <upmachine-name>
   kubectl edit upmachinepool -n <namespace> <upmachinepool-name>
   ```

4. Docker stops restarting once both objects carry the installed version. Watch that `upgrade-cri` is no longer recreated:

   ```bash
   kubectl get pods -A -w | grep upgrade-cri
   ```

### Cause 6: a containerd process started from a command line or a script is running on the node

1. On the node, compare the `containerd` service with the containerd processes that are running:

   ```bash
   systemctl status containerd --no-pager
   systemctl show containerd -p MainPID -p ActiveState
   ps -eo pid,ppid,lstart,cmd | grep '[c]ontainerd'
   ```

   A containerd process whose PID is not the `MainPID` of the service and whose command line was started from a shell or a script is the non-platform process.

2. Delete that non-platform containerd process.

   > **Warning:** Killing a containerd process interrupts container management on the node; new containers, image pulls, `exec`, `logs`, and status reporting on this node fail until containerd is running again. Do this only when the process is confirmed not to be the `containerd` service (`MainPID` differs) and was started from a command line or a script. The platform `containerd` service is not affected; do not stop it.

   ```bash
   kill <pid>
   ```

3. Confirm that the platform containerd service is `active (running)`:

   ```bash
   systemctl status containerd --no-pager
   ```

   Expected: `Active: active (running)`.

4. Only after containerd is active, delete the stuck `upgrade-cri` Pod so the upgrade continues.

   > **Warning:** Deleting the Pod removes the stuck CRI upgrade run for this node and lets the node upgrade continue. Do this only when `systemctl status containerd` shows `active (running)` on the node and the Pod for that node is still not finished. Rollback: the controller that created the Pod recreates it if the stage is still needed.

   ```bash
   kubectl get pods -n kube-system -o wide | grep upgrade-cri
   kubectl -n kube-system delete pod global-pool-master-<node-ip>-upgrade-cri
   ```

5. Watch the node report the target runtime version and the upgrade continue:

   ```bash
   kubectl get nodes -o wide
   ```

## Diagnostic Steps

On the failing node, collect the runtime and kubelet state before changing files:

```bash
kubectl get node <node-name> -o wide
systemctl --no-pager --full status kubelet docker containerd cri-docker
journalctl -u kubelet -u docker -u containerd --since '2 hours ago' | tail -n 80
runc -v
command -v docker docker-runc
```

| What you see | Cause |
| --- | --- |
| `md5sum` or `runc -v` differs or segfaults, an upgrade MD5 check on `runc` / `containerd` fails, upgrade Pod `Creating`, or `cri-upgrade` unhealthy | 1 |
| `pthread_create failed: Operation not permitted` from `ovn-controller`, and docker is installed | 2 |
| `init seccomp caused permission denied`, and `docker-runc` exists | 3 |
| docker log cannot execute `/usr/bin/nvidia-container-runtime`, then `/run/cri-dockerd.sock` refused | 4 |
| Docker restarting in a loop, `upgrade-cri` recreated, and the `upmachine` / `upmachinepool` Docker version differs from the host | 5 |
| The platform still shows the old containerd version on one node while `containerd --version` on the node shows the new one, and a containerd process started from a command line or a script is running | 6 |

A node that returns to `Ready` with new Pods `Running` is recovered. If the node is `NotReady` only while kubelet configuration is being changed, or Calico or the control-plane stage fails, see "Node upgrade stalls at the Kubernetes stage: NotReady node, Calico, batch job, or apiserver manifest backup on ACP".
