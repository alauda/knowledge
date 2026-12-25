---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.3.3"
---

# MinIO version displays DEVELOPMENT .GOGET after upgrading to ACP 4.3.3

## Issue

After Alauda Container Platform is upgraded to 4.3.3, the MinIO version displayed for the platform object storage reads:

```text
DEVELOPMENT .GOGET
```

instead of a release version number. The question is whether the upgrade failed or a component is broken.

## Root Cause

### Cause 1: the version was not compiled into the MinIO binary

MinIO reports the version string that was compiled into its binary at build time. The build of MinIO shipped with this platform release does not have a version injected at compile time, so the binary reports its development default, `DEVELOPMENT .GOGET`. The displayed string is expected for this build and is not an upgrade defect.

## Resolution

### Cause 1: the version was not compiled into the MinIO binary

No action is needed. Do not roll back the upgrade or reinstall MinIO because of the displayed version string. If the MinIO service itself is reachable, the displayed `DEVELOPMENT .GOGET` value needs no change.

If you need to confirm that the object storage is healthy, check that its Pods are Running:

```bash
kubectl get pods -A | grep -i minio
```

## Diagnostic Steps

1. Read the displayed MinIO version. The exact string `DEVELOPMENT .GOGET` matches this expected behavior.

2. Check that the MinIO Pods are Running:

   ```bash
   kubectl get pods -A | grep -i minio
   ```

   The version string is expected and independent of the Pod state. A Pod that is not Running is a separate MinIO problem, not caused by the version display.
