---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.2.x
---

# Hybrid Core Package image sync fails with current version is not in the upgrade versions when migrating to hybrid on ACP

## Issue

A platform that was installed from a single-architecture (x86 or ARM) Core Package is being migrated to hybrid. Following the documented procedure, the hybrid Core Package of the same version as the platform (for example `4.2.5`) is extracted on a control plane node of the `global` cluster, and the image sync is started:

```bash
bash upgrade.sh --only-sync-image=true
```

The script stops before it syncs any image:

```text
check upgradable [doing]
check upgradable: failed, current version is not in the upgrade versions
```

## Root Cause

### Cause 1: the package's upgrade-source list does not contain its own version

`upgrade.sh` is the upgrade script of the Core Package, and the single-to-hybrid migration reuses it with `--only-sync-image=true` to push the multi-architecture images. Before it does anything, the script checks that the platform's current version is in its list of versions it can upgrade from (`FROM_VERSIONS`). That list holds the versions below the package version; in the `4.2.5` hybrid package it lists `4.0.0` to `4.0.10`, `4.1.0` to `4.1.5` and `4.2.0` to `4.2.4`, and not `4.2.5`. A platform that already runs `4.2.5` therefore fails the check, and because the script runs with `set -e`, it exits.

The check protects real upgrades. An image sync with `--only-sync-image=true` does not upgrade anything, so for a package of the same version as the platform the check can be bypassed. A newer package (for example `4.2.6`) is not needed for the migration.

## Resolution

### Cause 1

1. Confirm that the platform version is the same as the version of the hybrid package (the version in the package file name, for example `installer-core-v4.2.5-hybrid`):

   ```bash
   kubectl get productbases.product.alauda.io base -o jsonpath='{.spec.version}{"\n"}'
   ```

2. In the extracted package, back up the script and look at the version list and the check:

   ```bash
   cp -a upgrade.sh upgrade.sh.bak
   grep -n -A20 'FROM_VERSIONS' upgrade.sh | head -40
   grep -n -i 'upgradable' upgrade.sh
   ```

3. Bypass the check for this run, in one of two ways: add the current version (for example `4.2.5`) to the `FROM_VERSIONS` list, or comment out the exit of the upgradability check.

   > **Warning:** With the check bypassed, the script no longer verifies that the platform can be upgraded with this package. Only run it with `--only-sync-image=true`, and only when step 1 shows that the platform version equals the package version. Never use the edited script for an upgrade. Rollback: `cp -a upgrade.sh.bak upgrade.sh`.

4. Run the image sync again:

   ```bash
   bash upgrade.sh --only-sync-image=true
   ```

   Expected: the images and the plugin packages are uploaded with `[done]`, and the output ends with `upload plugins [done]` and `only sync image is true, skip other steps`.

5. Restore the original script, and finish the migration as documented: check whether the `global` cluster carries the label `cpaas.io/node-arch-constraint`, and remove it if it does.

   ```bash
   cp -a upgrade.sh.bak upgrade.sh
   kubectl get cluster.platform.tkestack.io global -o yaml | grep cpaas.io/node-arch-constraint
   ```

## Diagnostic Steps

1. Compare the platform version (Resolution, step 1) with the `FROM_VERSIONS` list of the package (Resolution, step 2).
   - The platform version equals the package version and is missing from the list: this cause. Bypassing the check for the image sync is safe.
   - The platform version is below the package version and is missing from the list: the package cannot upgrade from this version. Do not bypass the check; use a hybrid package of the platform's current version for the migration.
   - The platform version is higher than expected, for example after an earlier `bash upgrade.sh --skip-sync-image` run was interrupted: the recorded version has already moved. Do not edit the script for the migration before the interrupted upgrade is understood.

2. Check that the package is a hybrid Core Package, not a single-architecture one: the file name ends with `-hybrid`.
