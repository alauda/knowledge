---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion:
  - "3.12"
  - "3.16"
  - "3.18"
---

# Harbor migration stops with `manifest unknown` for the `harbor-migrator` image on ACP

## Issue

During a platform upgrade, Harbor does not start and the Harbor migration Pod reports `ImagePullBackOff`. Its event contains an error similar to `manifest for <registry>/<project>/harbor-migrator:v3.9-2-ge888f0a not found` or `manifest unknown`.

## Root Cause

### Cause 1: the migration image tag is not present in the image registry

The Harbor migration cannot start because the tag requested by the migration workload has no image manifest in the registry. The migration remains blocked until an available migration image is uploaded and selected for the Harbor upgrade.

## Resolution

### Cause 1: the migration image tag is not present in the image registry

1. Confirm that the failure is an unavailable manifest rather than a registry connection or credential failure:

   ```bash
   kubectl -n <harbor-namespace> get pods -o wide | grep -E 'migrate|harbor'
   kubectl -n <harbor-namespace> describe pod <migration-pod> | sed -n '/Events:/,$p'
   ```

   The event must identify the `harbor-migrator` image and contain `manifest unknown` or `manifest ... not found`.

2. Obtain the replacement migration image from an image registry for which you have authorization. The confirmed replacement tag is:

   ```text
   harbor-migrator:v3.9.2-ge888f0a
   ```

3. Upload the replacement image to the registry used by the Harbor migration, then configure the Harbor instance to use that image. Check that the image and tag are present before starting the migration:

   ```bash
   docker manifest inspect <registry>/<project>/harbor-migrator:v3.9.2-ge888f0a
   ```

   If the registry requires authentication, log in with an account authorized to read and write the project before uploading or inspecting the image.

4. Run the Harbor instance upgrade so that the migration workload is recreated with the available image.

   > **Warning:** Upgrading Harbor interrupts Harbor management and image operations while the migration runs. Perform this only when the requested manifest is confirmed missing and the replacement image is present. Back up the Harbor resource and record its current version and image values first. Rollback: restore the saved Harbor resource values only if the Harbor operator's upgrade procedure permits reverting them; do not delete the migration Job or its data.

5. After the Harbor migration completes, continue with the Harbor upgrade and then the platform upgrade required by the target upgrade path. Confirm each operation is complete before starting the next one.

## Diagnostic Steps

1. Check the migration Pod's image and event:

   ```bash
   kubectl -n <harbor-namespace> get pod <migration-pod> -o jsonpath='{.spec.containers[*].image}{"\n"}'
   kubectl -n <harbor-namespace> get events --sort-by=.lastTimestamp | grep -E 'migrat|manifest|ImagePull'
   ```

   `manifest unknown` or `manifest ... not found` for `harbor-migrator` selects Cause 1.

2. Separate a missing tag from access and network errors. A successful manifest lookup confirms the replacement image is available; `unauthorized`, `no basic auth credentials`, a TLS error, or a timeout indicates a registry access problem instead and must be fixed first:

   ```bash
   docker manifest inspect <registry>/<project>/harbor-migrator:v3.9.2-ge888f0a
   ```

3. Verify that the migration Pod no longer requests the unavailable tag after the Harbor upgrade is started:

   ```bash
   kubectl -n <harbor-namespace> get pod -o custom-columns=NAME:.metadata.name,IMAGE:.spec.containers[*].image,STATUS:.status.phase | grep -E 'migrat|harbor'
   ```
