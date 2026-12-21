---
products:
   - Alauda Container Platform
kind:
   - Solution
---

# Export platform_info.cfc Without Enabling the License UI or Feature Gate

## Issue

In international (license-exempt) Alauda Container Platform (ACP) deployments, the license management page is hidden by default because license enforcement is disabled. However, importing an environment into Alauda Cloud still requires the platform information file (`platform_info.cfc`).

Enabling the license UI currently requires turning on the Feature Gate page, which exposes immature features that should not be enabled for production customers. There is also no built-in CLI subcommand yet in `ac` or `kubectl` to export this file directly.

## Environment

- Alauda Container Platform (ACP) 4.4 / 4.5 (international license-exempt packages)
- Applicable as well to other ACP 4.x releases where a direct HTTP export is needed

## Resolution

Call the `GET /lic/v2/metadata` endpoint on the `global` cluster platform entry point directly with a valid platform Bearer token:

```bash
curl -k -H "Authorization: Bearer <TOKEN>" \
  "https://<global-platform-url>/lic/v2/metadata" \
  -o platform_info.cfc
```

### Parameters

- `<TOKEN>`: A valid platform Bearer token for the `global` cluster with permission to access the metadata endpoint.
- `<global-platform-url>`: The HTTPS access URL of the `global` cluster platform (without a trailing slash).

### Verification

Confirm that the exported file is a non-empty PEM certificate request:

```bash
file platform_info.cfc
```

Expected output:

```text
platform_info.cfc: PEM certificate request
```

You can then upload `platform_info.cfc` to Alauda Cloud to import the environment and submit support tickets.

### Note on Kubernetes Service Proxy (`ac get --raw` / `kubectl get --raw`)

Do not use `ac get --raw` or `kubectl get --raw` through the Kubernetes `services/proxy` path (`/api/v1/namespaces/cpaas-system/services/http:base-api:80/proxy/lic/v2/metadata`). That path fails because:

- `kube-apiserver` strips the `Authorization` header when forwarding `services/proxy` requests, so the backend returns `No Authorization Bearer Token provided`.
- Non-administrator users typically do not have RBAC permission for `services/proxy`.

## Root Cause

The backend endpoint `GET /lic/v2/metadata` is always available and does not check license exemption or Feature Gate flags. Only the console UI entry point is hidden in license-exempt packages. Because the endpoint authenticates using the incoming HTTP `Authorization: Bearer` header, calling it directly through the platform URL with a Bearer token succeeds without changing any cluster configuration or exposing the Feature Gate page.
