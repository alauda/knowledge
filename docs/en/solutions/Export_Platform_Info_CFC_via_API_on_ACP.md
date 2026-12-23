---
products:
   - Alauda Container Platform
kind:
   - Solution
id: KB261200039
---

# Export Platform Information (platform_info.cfc) via API

## Issue

When importing an Alauda Container Platform (ACP) environment into the Alauda Customer Portal (for example, to submit support tickets), the platform information file (`platform_info.cfc`) is required.

In environments where the console license page is hidden or inaccessible (such as international license-exempt deployments), or when you prefer to automate the export without using the Web Console, you can export `platform_info.cfc` directly through the platform API.

## Environment

- Alauda Container Platform (ACP) 4.3 / 4.4 / 4.5

## Resolution

### Prerequisites

- Network access to the HTTPS access URL of the `global` cluster platform.
- A valid platform Bearer token for the `global` cluster (for example, created in the platform Web Console under **Profile** → **API Tokens**).

### Steps

Call `GET /lic/v2/metadata` on the `global` cluster platform entry point with the Bearer token:

```bash
curl -k -H "Authorization: Bearer <TOKEN>" \
  "https://<global-platform-url>/lic/v2/metadata" \
  -o platform_info.cfc
```

- `<TOKEN>`: Valid platform Bearer token for the `global` cluster.
- `<global-platform-url>`: HTTPS access URL of the `global` cluster platform (without a trailing slash).

### Verification

Confirm that the exported file is a valid PEM certificate request:

```bash
file platform_info.cfc
```

Expected output:

```text
platform_info.cfc: PEM certificate request
```

You can then upload `platform_info.cfc` to the Alauda Customer Portal to import the environment.

## Root Cause

The `GET /lic/v2/metadata` endpoint is available on ACP 4.3 / 4.4 / 4.5 regardless of whether the console license page is enabled or hidden, and accepts a platform Bearer token directly to return `platform_info.cfc`.
