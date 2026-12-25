---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.12.x
  - 3.16.x
  - 3.18.x
  - 4.0.x
  - 4.1.x
  - 4.2.x
  - 4.3.x
---

# Kubelet evictionHard differs between nodes, image GC does not free the disk, or eviction never fires on ACP

## Issue

Questions about kubelet eviction and image garbage collection on Alauda Container Platform nodes, rather than a request to delete a directory. Typical reports:

- After an upgrade (for example from 3.12 to 3.16), two nodes have different `/var/lib/kubelet/config.yaml`: one has no `evictionHard`, another has `evictionHard` but no `imagefs.available` or `imagefs.inodesFree`, and nobody edited the files.
- `/var/lib` stays above 90% and image garbage collection does not bring it down; on a 3.x worker the image cleanup thresholds cannot be found.
- Can a node keep only the last few versions of an image, or only a limited number of exited containers?
- `/var` on a node is 100% full, the application containers are broken, and no Pod was evicted and the node never reported `DiskPressure`. The kubelet log repeats `failed to get imageFs info: non-existent label "docker-images"`.

Read `/var/lib/kubelet/config.yaml` and the live `configz` before changing a threshold. For a node that is already under `DiskPressure` and evicting Pods, see [Node disk alert or DiskPressure eviction: finding what filled the node on ACP](./Node_disk_alert_or_DiskPressure_eviction_finding_what_filled_the_node_on_ACP.md).

## Root Cause

### Cause 1: evictionHard is missing, or set without imagefs, after an upgrade

The hard eviction settings live in `/var/lib/kubelet/config.yaml` on each node. The node upgrade logic is the script `upgrade-node.sh` in ConfigMap `kube-node-upgrade-scripts` in `cpaas-system` on the global cluster. It appends to or edits existing fields; it does not replace the file. In the 4.1 copy of the script, it runs with `set +e` and, against `/var/lib/kubelet/config.yaml`:

- appends `tlsCertFile: /etc/kubernetes/pki/kubelet.crt` and `tlsPrivateKeyFile: /etc/kubernetes/pki/kubelet.key` if they are missing;
- sets `serializeImagePulls: false`;
- deletes `IPv6DualStack` lines;
- inserts `imagefs.available: 15%` and `imagefs.inodesFree: 5%` after the `pid.available: 10%` line, only when `evictionHard` already exists and the two keys are absent.

So a node without `evictionHard` stays on the Kubernetes defaults, and a node whose `evictionHard` has no `pid.available: 10%` line gets nothing inserted. The script of another version may not contain the insert at all, and with `set +e` a failed insert is not reported, so `imagefs` can stay absent.

Kubernetes behavior that decides the effect:

- If `evictionHard` is not set, the kubelet applies the default hard eviction thresholds.
- If `evictionHard` is set but incomplete, that block replaces the defaults. Only the listed signals are enforced; an unlisted signal, including `imagefs`, does not fall back to its default.

A hand edit of `/var/lib/kubelet/config.yaml` is a node-local change, not a setting the platform manages. Fields that the upgrade script sets itself, such as `serializeImagePulls`, take the script's value after an upgrade.

### Cause 2: no image GC thresholds on ACP 3.x, or GC already ran and the disk is still full

On an ACP 3.18.2 worker, `/var/lib/kubelet/config.yaml` has `imageMinimumGCAge: 0s` and `imageMaximumGCAge: 0s` and, under `evictionHard`, `imagefs.available: 15%`, `imagefs.inodesFree: 5%`, `nodefs.available: 10%`, `nodefs.inodesFree: 5%`, `memory.available: 100Mi`, and `pid.available: 10%`. It does not contain `imageGCHighThresholdPercent` or `imageGCLowThresholdPercent`. ACP 3.x does not ship a default image cleanup policy; ACP 4.x applies the image GC policy uniformly.

A different case looks like "GC never started": `/var/lib` stays above 90% while the kubelet log shows that `containergc` and `imagegc` have run. The node simply holds more Pods and images than that pass can remove. The same applies to a single-node cluster with many large images where `/var` is not its own disk: repeated image cleanup barely moves `df`. Garbage collection cannot create capacity that the image set does not leave; the volume behind `/var/lib` has to grow, or `/var` needs its own disk.

### Cause 3: there is no setting to keep only the last N image versions or N exited containers

Kubernetes cannot be configured to keep only a few versions of an image on a node, and there is no built-in way to read the image versions on a node and keep only the newest. Image GC removes unused images by age and filesystem usage, not "the last N tags" of a repository. Kubernetes also has no setting for how many exited containers a node keeps, and no schedule that removes them by count. Exited containers stay until something removes them.

### Cause 4: Kubernetes 1.23 with dockershim, the docker-images label is missing, and eviction never fires

`/var` on the node is 100% used, the application containers on the node are broken, and yet no Pod was evicted and the node never reported `DiskPressure`. `systemctl show -p ActiveEnterTimestamp kubelet docker` shows kubelet started before docker, and the kubelet log repeats:

```text
"Failed to get pod stats" err="failed to get imageFs info: non-existent label \"docker-images\""
"Image garbage collection failed multiple times in a row" err="failed to get imageFs info: non-existent label \"docker-images\""
```

Kubelet came up before docker and could not reach it, so the `docker-images` label was never registered in kubelet's cAdvisor. On Kubernetes 1.23 with dockershim, kubelet uses the cAdvisor stats provider for docker and reads imagefs data from that label, which is registered once at kubelet startup. Without it, the eviction manager fails at the first data-collection step of every cycle and returns early, and image GC fails the same way. Neither recovers until kubelet is restarted. Kubernetes 1.24 and later removed dockershim; the CRI stats provider queries imagefs information on every cycle, so a failed query recovers on the next round.

## Resolution

### Cause 1: evictionHard is missing, or set without imagefs, after an upgrade

1. Compare the node file with the running values and with a healthy node of the same platform version. `configz` shows what the running kubelet uses; the file is what the next restart loads:

   ```bash
   grep -n -A20 evictionHard /var/lib/kubelet/config.yaml
   kubectl get --raw "/api/v1/nodes/<node>/proxy/configz" | jq '.kubeletconfig.evictionHard'
   ```

2. Read the upgrade script of your version and check whether it inserts `imagefs.available` and `imagefs.inodesFree`, and after which line:

   ```bash
   kubectl get cm -n cpaas-system kube-node-upgrade-scripts -o jsonpath='{.data.upgrade-node\.sh}' \
     | grep -n -E 'set \+e|evictionHard|imagefs|pid.available|serializeImagePulls|tlsCertFile'
   ```

   If the script has the insert and the node still lacks the keys, the insert failed on that node.

3. Add the missing keys only when the node has an `evictionHard` block without `imagefs`, or has no `evictionHard` and you have decided the Kubernetes defaults are not what this node should run. A node without `evictionHard` is already on the defaults; a partial block would drop every signal you forget to list.

   > **Warning:** A partial `evictionHard` replaces every default; if you write the key and omit `imagefs`, image-filesystem eviction stops on the node. Restarting kubelet interrupts Pod starts and probes until it is active again. Precondition: the file is copied, the lines match a healthy node of the same platform version, and the node can take a kubelet restart. Rollback: copy the saved file back and restart kubelet.

   ```bash
   cp -a /var/lib/kubelet/config.yaml /var/lib/kubelet/config.yaml.bak
   vi /var/lib/kubelet/config.yaml
   ```

   A complete block, as found on a 3.18 node:

   ```yaml
   evictionHard:
     memory.available: 100Mi
     nodefs.available: 10%
     nodefs.inodesFree: 5%
     imagefs.available: 15%
     imagefs.inodesFree: 5%
     pid.available: 10%
   ```

   ```bash
   systemctl restart kubelet
   kubectl get --raw "/api/v1/nodes/<node>/proxy/configz" | jq '.kubeletconfig.evictionHard'
   ```

   `configz` must list every signal you intended, including `imagefs`.

4. Before the next upgrade, read `upgrade-node.sh` of the target version again and check the file afterwards; add any missing entry by hand.

### Cause 2: no image GC thresholds on ACP 3.x, or GC already ran and the disk is still full

1. On ACP 3.x there are two options: upgrade to 4.x, which applies the image GC policy uniformly, or set `imageGCHighThresholdPercent` and `imageGCLowThresholdPercent` in `/var/lib/kubelet/config.yaml` on every existing and newly added node and restart kubelet, as described in [Tuning kubelet image garbage collection thresholds on ACP nodes](./Tuning_kubelet_image_garbage_collection_thresholds_on_ACP_nodes.md).
2. For an immediate cleanup without a kubelet restart, prune unused images when the installed `crictl` supports it (`crictl rmi --help` lists `--prune`):

   > **Warning:** `crictl rmi --prune` removes every image that no container references; later Pods must pull them again. Precondition: the registry is reachable. Rollback: none; the images are pulled again when needed.

   ```bash
   crictl rmi --prune
   df -h /var/lib
   ```

3. If the kubelet log already shows that `containergc` and `imagegc` ran and usage is still above the threshold, another prune does not help. Expand the volume behind `/var/lib` (for example from 100G to 300G), or give `/var` its own disk. That is an infrastructure change, not a kubelet flag.

Before adding thresholds for a report like "the runtime disk reached 99% and eviction did not fire", confirm on the node whether `DiskPressure` was set and Pods were evicted; often eviction did run.

### Cause 3: there is no setting to keep only the last N image versions or N exited containers

Use the controls that exist: image GC and a manual prune for images (Cause 2), and a manual cleanup of exited containers after listing them, on the runtime the node actually uses.

> **Warning:** Removing exited containers deletes their logs and writable layers. Precondition: the list contains only containers you no longer need, and logs you still want are collected. Rollback: none.

```bash
crictl ps -a --state exited
crictl rm $(crictl ps -a --state exited -q)
```

On a docker node, use `docker ps -a -f status=exited` and `docker container prune`.

### Cause 4: Kubernetes 1.23 with dockershim, the docker-images label is missing, and eviction never fires

1. Confirm the signature:

   ```bash
   kubectl version
   df -h /var
   systemctl show -p ActiveEnterTimestamp kubelet docker
   journalctl -u kubelet --since "1 hour ago" | grep -c 'non-existent label "docker-images"'
   ```

   A kubelet `ActiveEnterTimestamp` earlier than docker's, with a non-zero count, confirms this cause.

2. Restart kubelet.

   > **Warning:** Restarting kubelet interrupts Pod admission and probe handling on this node until it is active again; running containers keep running. Once the label is registered, kubelet resumes eviction at once, so Pods on the full `/var` can be evicted right after the restart. Precondition: the signature above is confirmed, and you accept that eviction now starts (free space first if a specific Pod has to survive). Rollback: none needed.

   ```bash
   systemctl restart kubelet
   journalctl -u kubelet --since "2 minutes ago" | grep -E 'docker-images|Eviction manager' | tail
   ```

3. Free space on `/var`. To keep kubelet from starting before docker after a reboot, check the unit ordering (`systemctl cat kubelet | grep -E 'After|Requires'`). Kubernetes 1.24 and later, where kubelet uses the CRI stats provider, do not have this failure.

## Diagnostic Steps

1. On each node that disagrees, print the eviction and image GC keys from the file and from the running kubelet:

   ```bash
   grep -n -E 'evictionHard|imagefs|imageGC|imageMinimumGCAge|imageMaximumGCAge' /var/lib/kubelet/config.yaml
   kubectl get --raw "/api/v1/nodes/<node>/proxy/configz" \
     | jq '.kubeletconfig | {evictionHard, imageGCHighThresholdPercent, imageGCLowThresholdPercent, imageMinimumGCAge, imageMaximumGCAge}'
   ```

   No `evictionHard` in the file: the node runs the defaults (Cause 1). `evictionHard` without `imagefs`: imagefs eviction is off (Cause 1). No `imageGCHighThresholdPercent` on 3.x: Cause 2, not a broken GC process.

2. If usage is high, check whether GC already ran before restarting kubelet to "turn it on":

   ```bash
   journalctl -u kubelet --since "6 hours ago" | grep -Ei 'imagegc|containergc|garbage collection' | tail
   ```

   A completed pass with usage still high is the expansion case of Cause 2.

3. For an upgrade question, read the script instead of assuming the file is replaced:

   ```bash
   kubectl get cm -n cpaas-system kube-node-upgrade-scripts -o jsonpath='{.data}' | head
   ```

4. "Keep only N tags" or "clean exited containers on a schedule": Cause 3.
5. A full filesystem with no eviction and no `DiskPressure` on a Kubernetes 1.23 docker node, with the `docker-images` label error in the kubelet log: Cause 4.
