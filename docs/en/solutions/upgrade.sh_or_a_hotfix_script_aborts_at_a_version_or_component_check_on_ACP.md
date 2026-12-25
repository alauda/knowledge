---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.18"
  - "4.1"
  - "4.2"
---

# upgrade.sh or a hotfix script aborts at a version or component check on ACP

## Issue

`upgrade.sh` stops before it upgrades anything, with one of these outputs:

```text
check upgradable [doing]
check upgradable: failed, current version is not in the upgrade versions
```

```text
check cluster modules status [failed]
cluster <cluster-name>'s ClusterModule deploy status is Deploying, please fix it first.
Upgrade checks failed, please check the outputs and fix the issues first!
```

Other forms: `bash upgrade.sh --skip-sync-image` hangs and does not proceed, or the hotfix script for a 3.18.2 hotfix fails as soon as it runs because the skopeo tool image it uses is not available.

The `check upgradable` failure can come from an interrupted earlier run (Cause 2) or from a package whose list of source versions does not include the current version (Cause 3). The `ClusterModule ... Deploying` failure can come from a primary and standby global pair upgraded in a different order (Cause 1) or from Pods stuck on one node (Cause 5).

## Root Cause

### Cause 1: the primary global script exits because workload base components are processing after the standby was upgraded first

The standby global cluster was upgraded successfully before the primary. The two global clusters are now on different versions, and that leaves the base component on the workload clusters in `processing`. `kubectl get minfo -A | grep -v Running` lists module `base` for several workload clusters with STATUS `Processing` and the same TARGET_VERSION and CURRENT_VERSION, while every `global` module, including `base`, is `Running`. The other pre-checks complete.

In `main()` of `upgrade.sh`, when `FORCE_UPGRADE` is not `true`, the script runs `upgrade-checks.sh`; on failure it prints `Upgrade checks failed, please check the outputs and fix the issues first!` and runs `exit 1`. The `ClusterModule ... Deploying` state of the workload clusters makes that check fail on the primary.

### Cause 2: check upgradable fails because an interrupted run already moved the version

On the standby cluster, `bash upgrade.sh --skip-sync-image` was started before the images had been pushed with `bash upgrade.sh --only-sync-image=true`, and it was stopped with Ctrl+C partway through. That partial run had already advanced the cluster's recorded version. The later `bash upgrade.sh --only-sync-image=true` then fails `check upgradable` with `current version is not in the upgrade versions`, and the `minfo` objects that the interrupted run touched are left behind.

### Cause 3: check upgradable fails because the package does not list its own version as a source

When a single-architecture platform is migrated to hybrid, the hybrid Core Package of the same version is extracted and `bash upgrade.sh --only-sync-image=true` is run to upload the images. On ACP 4.2.5 the check fails with `current version is not in the upgrade versions`, because the `FROM_VERSIONS` array of the 4.2.5 hybrid package's upgrade script lists `4.0.0`–`4.0.10`, `4.1.0`–`4.1.5`, and `4.2.0`–`4.2.4`, but not `4.2.5`. No earlier run was interrupted. A newer package is not needed.

### Cause 4: the hotfix script fails because the skopeo tool image it needs is not available

The hotfix script for 3.18.2 fails when it runs. The hotfix procedure copies the images in its installation package with skopeo, and it runs skopeo from the tool image `ops/operation-tools`. That image is not available in the platform registry.

### Cause 5: the ClusterModule stays Deploying because one node has no /etc/resolv.conf

A 4.1.3 to 4.1.4 upgrade stops with `ClusterModule deploy status is Deploying, please fix it first.`, with no standby-first state. Pods on one node stay in processing indefinitely, so the module they belong to never finishes deploying and the ClusterModule stays `Deploying`. That node has no `/etc/resolv.conf` file; kubelet builds the DNS configuration of each Pod from the node's `/etc/resolv.conf`.

### Cause 6: upgrade.sh hangs because a user-installed docker replaced runc

`bash upgrade.sh --skip-sync-image` hangs and does not proceed. A docker that was installed on a node by hand has overwritten `runc` on that node.

## Resolution

Keep an unmodified copy of every script you edit, edit only the line the cause names, and restore the original script before any later upgrade.

### Cause 1: the primary global script exits because workload base components are processing after the standby was upgraded first

1. Confirm the state: the standby global cluster is already on the target version, the primary is not, and the workload base component is `processing`.

   ```bash
   kubectl get cvsh -n cpaas-system
   kubectl get ars -A | grep -i base
   kubectl get minfo -A | grep -v Running
   ```

2. Comment out the `exit 1` that follows the `Upgrade checks failed` message in `main()`, and run the upgrade again.

   > **Warning:** `upgrade.sh` no longer stops on the check, so the primary global upgrade runs while workload base components are still `processing`. Only when the standby global cluster was upgraded first and this state is the only reason `upgrade.sh` exits on the primary. The same `Deploying` message without a standby-first upgrade, with Pods stuck on one node, is Cause 5; fix the node instead. Rollback: `cp -a upgrade.sh.bak upgrade.sh`.

   ```bash
   cp -a upgrade.sh upgrade.sh.bak
   grep -n -A4 'upgrade-checks.sh' upgrade.sh
   # comment out only the exit 1 right after print_error "Upgrade checks failed, ..."
   bash upgrade.sh --skip-sync-image
   ```

3. After both global clusters are on the same version, check that the workload base component leaves `processing`.

### Cause 2: check upgradable fails because an interrupted run already moved the version

1. Comment out the `check_upgradable` call in `function main()` (it comes right after `parse_args "$@"`, `check_args`, and `make_executable`, and before `load_global_vip_addr`), then push the images. With `--only-sync-image=true`, `main()` prints `only sync image is true, skip other steps` and exits after the image sync.

   > **Warning:** The script no longer verifies that the cluster's current version is a valid source for this package; running a package against the wrong version can apply an unsupported upgrade. Only on the cluster where `bash upgrade.sh --skip-sync-image` was interrupted before the images were synced, and only with the package that interrupted run used. Rollback: restore the backup copy of the script.

   ```bash
   cp -a upgrade.sh upgrade.sh.bak
   grep -n -i 'check_upgradable' upgrade.sh
   bash upgrade.sh --only-sync-image=true
   ```

2. The interrupted run left the `base`, `base-central`, and `cluster-manager` entries of the script's `minfos` array behind. Read their `minfo` names and target versions from your script and compare them with the cluster:

   ```bash
   grep -n -A6 'minfos=' upgrade.sh
   grep -n -E '^(base_version|base_central_version|cluster_manager_version)=' upgrade.sh
   kubectl get minfo <minfo-name> -o yaml | grep -n -i version
   ```

   Those `minfo` objects have to be upgraded to the versions the script names before the upgrade can continue. Contact Alauda support for the procedure on your version before editing them.

### Cause 3: check upgradable fails because the package does not list its own version as a source

1. Confirm the current version and that it is missing from the list:

   ```bash
   kubectl get productbases.product.alauda.io base -o jsonpath='{.spec.version}{"\n"}'
   grep -n -A8 'FROM_VERSIONS' upgrade.sh
   ```

2. Because this run only syncs images, add the current version to `FROM_VERSIONS` (or comment out the exit on the failed check), then run the image sync again.

   > **Warning:** Only for `--only-sync-image=true` with the package of the cluster's current version. Do not use the edited script for a real upgrade. Rollback: `cp -a upgrade.sh.bak upgrade.sh`.

   ```bash
   cp -a upgrade.sh upgrade.sh.bak
   vi upgrade.sh   # add the current version, for example "4.2.5", to FROM_VERSIONS
   bash upgrade.sh --only-sync-image=true
   ```

   The plugin packages upload with `[done]`, and the output ends with `upload plugins [done]` and `only sync image is true, skip other steps`. See "Hybrid Core Package image sync fails with current version is not in the upgrade versions when migrating to hybrid on ACP" for the full migration context.

### Cause 4: the hotfix script fails because the skopeo tool image it needs is not available

1. Read the hotfix document for the image and tag the script needs, confirm the script was given that tag, and check that the image exists in the platform registry:

   ```bash
   crictl pull <registry-address>/ops/operation-tools:<tag>
   ```

2. Make skopeo available, as the hotfix procedure's `安装skopeo工具` (install the skopeo tool) section describes:
   - Push the `ops/operation-tools` image to the on-site registry. If the site cannot reach the Alauda registry, Alauda support supplies the image.
   - Or install the skopeo binary on the host (the procedure uses the `skopeo-binary` release `v1.6.2` for `amd64`), and replace the `docker run ... ops/operation-tools` part of each skopeo command in the procedure with the host `skopeo` binary:

     ```bash
     curl -fL -o /usr/bin/skopeo <skopeo-binary-v1.6.2-linux-amd64-download-url>
     chmod +x /usr/bin/skopeo
     skopeo --version
     ```

3. Run the hotfix script again.

### Cause 5: the ClusterModule stays Deploying because one node has no /etc/resolv.conf

1. Find Pods that are not running and the node they are on, then check that every node has the file:

   ```bash
   kubectl get pods -A -o wide | grep -Ev 'Running|Completed'
   kubectl describe pod -n <namespace> <stuck-pod> | sed -n '/Events:/,$p'
   for n in <node-1> <node-2> <node-3>; do ssh "$n" 'hostname; ls -l /etc/resolv.conf'; done
   ```

2. Restore the file on the node that lacks it, with the same content as a healthy node of the same cluster. If the healthy node's file is a symlink (for example to a file managed by systemd-resolved or NetworkManager), recreate the same link instead of copying a file.

   ```bash
   scp <healthy-node>:/etc/resolv.conf /etc/resolv.conf
   cat /etc/resolv.conf
   ```

3. The stuck Pods start, the ClusterModule leaves `Deploying`, and the upgrade can be run again:

   ```bash
   bash upgrade.sh --skip-sync-image
   ```

### Cause 6: upgrade.sh hangs because a user-installed docker replaced runc

1. Check every node for a docker installation and a `runc` that differs from the other nodes:

   ```bash
   for n in <node-1> <node-2> <node-3>; do ssh "$n" 'hostname; command -v docker; runc -v | head -n 1; md5sum "$(command -v runc)"'; done
   ```

2. Remove docker and restore `runc` on the affected node, as described in Cause 2 of "Node upgrade stuck on a broken node runtime: runc, docker-runc, nvidia runtime, or a Docker version loop on ACP".
3. Only if `upgrade.sh` still does not proceed, disable the check block and run it again.

   > **Warning:** `upgrade.sh` then skips every check in `upgrade-checks.sh`, not one check, so a cluster or component that is not ready is upgraded anyway. Only after docker has been removed and `runc` on every node matches, and only when `upgrade.sh --skip-sync-image` still hangs at that block. Rollback: `cp -a upgrade.sh.bak upgrade.sh`.

   ```bash
   cp -a upgrade.sh upgrade.sh.bak
   grep -n -B2 -A6 'upgrade-checks.sh' upgrade.sh
   ```

   Comment out the whole block shown by `grep`, from `if [ "${FORCE_UPGRADE}" != "true" ]; then` to its closing `fi`, then run `bash upgrade.sh --skip-sync-image` again; the upgrade completes.

## Diagnostic Steps

1. Record which global cluster you are on (primary or standby), which `upgrade.sh` flags were run on each, in what order, whether a run was interrupted, and whether the package is the same version as the cluster (a hybrid migration).
2. Read the last lines the script printed and find the check that failed:

   ```bash
   grep -n -E 'check |exit 1|FROM_VERSIONS' upgrade.sh
   kubectl get cvsh -n cpaas-system
   kubectl get minfo -A | grep -v Running
   ```

3. Match the output:

| What you see | Cause |
| --- | --- |
| Primary global `upgrade.sh` exits with `ClusterModule deploy status is Deploying` after the standby was upgraded, workload `base` `minfo` `Processing` | 1 |
| `check upgradable: failed, current version is not in the upgrade versions` after an interrupted `--skip-sync-image` run | 2 |
| `check upgradable: failed, current version is not in the upgrade versions` with a same-version (hybrid) package, no interrupted run, and the current version missing from `FROM_VERSIONS` | 3 |
| Hotfix script fails, skopeo tool image `ops/operation-tools` not in the registry | 4 |
| `ClusterModule deploy status is Deploying` with no standby-first state, Pods on one node stuck, and that node has no `/etc/resolv.conf` | 5 |
| `upgrade.sh --skip-sync-image` hangs, docker installed on a node, and its `runc` differs from the others | 6 |
