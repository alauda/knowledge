---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Gateway service fails to start with a BackendTLSPolicy v1 watch error after an upgrade on ACP

## Issue

After a platform upgrade, the gateway service does not start and keeps logging a watch error on the `v1` version of `BackendTLSPolicy`:

```text
error	watch error in cluster <cluster-name>: failed to list *v1.BackendTLSPolicy: the server could not find the requested resource (get backendtlspolicies.gateway.networking.k8s.io)
```

The gateway was deployed separately from the platform, for example Higress, and ran on the cluster before the upgrade. The API server answers the gateway's list of `backendtlspolicies.gateway.networking.k8s.io` at `v1` with "the server could not find the requested resource", so the gateway cannot finish its start-up watch.

## Root Cause

### Cause 1: the upgrade replaced the installed Gateway API CRDs, and the `BackendTLSPolicy` CRD no longer serves `v1`

Alauda Container Platform installs and maintains the standard Gateway API custom resource definitions in the `gateway.networking.k8s.io` API group. When the cluster already carried Gateway API CRDs from an earlier deployment, the upgrade overwrote those definitions with the ones that come with the platform release. The replaced `backendtlspolicies.gateway.networking.k8s.io` CRD serves only alpha versions of `BackendTLSPolicy`, so a client that lists or watches that resource at `v1` receives "the server could not find the requested resource". The gateway component watches `BackendTLSPolicy` at `v1`, so it keeps failing until the CRD serves that version again.

## Resolution

### Cause 1: the upgrade replaced the installed Gateway API CRDs, and the `BackendTLSPolicy` CRD no longer serves `v1`

1. Read the versions the CRD currently serves, and save the current CRD before changing it:

   ```bash
   kubectl get crd backendtlspolicies.gateway.networking.k8s.io -o jsonpath='{.spec.versions[*].name}{"\n"}'
   kubectl get crd backendtlspolicies.gateway.networking.k8s.io -o yaml > /tmp/backendtlspolicies.before.yaml
   ```

   A list that contains only alpha versions and no `v1` confirms this cause.

2. On a cluster that runs a platform release whose `BackendTLSPolicy` CRD serves both `v1` and the alpha versions, export the CRD:

   ```bash
   kubectl get crd backendtlspolicies.gateway.networking.k8s.io -o jsonpath='{.spec.versions[*].name}{"\n"}'
   kubectl get crd backendtlspolicies.gateway.networking.k8s.io -o yaml > /tmp/backendtlspolicies.yaml
   ```

   Use the CRD that belongs to a platform release. Do not install a separate third-party Gateway API bundle in addition to the platform ones.

3. Apply the exported CRD to the affected cluster.

   > **Warning:** Applying the CRD changes the served and storage versions of `BackendTLSPolicy` for the whole cluster. Do this only when the served version list lacks `v1` and the gateway log shows the `failed to list *v1.BackendTLSPolicy` error. Rollback: `kubectl apply -f /tmp/backendtlspolicies.before.yaml`, which brings the watch error back.

   ```bash
   kubectl apply -f /tmp/backendtlspolicies.yaml
   ```

   If the apply reports a conflict on `metadata.resourceVersion`, remove the `metadata.resourceVersion` and `metadata.uid` lines from `/tmp/backendtlspolicies.yaml` and apply it again.

4. Confirm that the CRD now serves `v1` and that the gateway log no longer repeats the error:

   ```bash
   kubectl get crd backendtlspolicies.gateway.networking.k8s.io -o jsonpath='{.spec.versions[*].name}{"\n"}'
   kubectl -n <gateway-namespace> logs <gateway-pod> --tail=50
   ```

   The gateway retries the watch; once the CRD serves `v1` the error stops and the gateway service starts.

## Diagnostic Steps

1. Read the gateway Pod log. The line `failed to list *v1.BackendTLSPolicy: the server could not find the requested resource (get backendtlspolicies.gateway.networking.k8s.io)` is this cause:

   ```bash
   kubectl -n <gateway-namespace> get pods
   kubectl -n <gateway-namespace> logs <gateway-pod> --tail=100 | grep -i BackendTLSPolicy
   ```

2. List the versions the CRD serves. Only alpha versions and no `v1` is this cause:

   ```bash
   kubectl get crd backendtlspolicies.gateway.networking.k8s.io -o jsonpath='{.spec.versions[*].name}{"\n"}'
   ```

3. Ask the API server for the `v1` resource directly. A message that the server could not find the requested resource confirms that `v1` is not served, while the CRD itself exists:

   ```bash
   kubectl get --raw /apis/gateway.networking.k8s.io/v1/backendtlspolicies | head -c 200; echo
   ```

   If the CRD is absent altogether (`kubectl get crd backendtlspolicies.gateway.networking.k8s.io` returns `NotFound`), the Gateway API CRDs are missing rather than replaced, which is a different problem.
