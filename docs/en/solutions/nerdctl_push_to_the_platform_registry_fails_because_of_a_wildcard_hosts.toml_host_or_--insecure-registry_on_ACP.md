---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.0"
  - "4.1"
  - "4.2"
  - "4.3"
---

# nerdctl push to the platform registry fails because of a wildcard hosts.toml host or --insecure-registry on ACP

## Issue

An image that exists on a node cannot be pushed from that node to the platform image registry (for example the global registry on port `11443`) with `nerdctl` or `ctr`:

- `nerdctl push` prints `host will try HTTPS first since it is configured for HTTP with a TLS configuration` and fails with `dial tcp: lookup *: no such host`. `ctr` fails differently on the same image.
- `nerdctl login <registry>:11443` prints `Login Succeeded`, but `nerdctl push <registry>:11443/<project>/<image>:<tag> --insecure-registry` fails.

| Signature | Cause |
| --- | --- |
| `nerdctl push` fails with `Head "https://*/v2/...": dial tcp: lookup *: no such host` | Cause 1 |
| `nerdctl push ... --insecure-registry` fails after a successful login; the same push without the flag succeeds | Cause 2 |

Related articles: [Node image pull fails with x509 or port 80 refused after the containerd binary or config.toml changes on ACP](Node_image_pull_fails_with_x509_or_port_80_refused_after_the_containerd_binary_or_config.toml_changes_on_ACP.md) covers pull failures caused by the node runtime.

## Root Cause

### Cause 1: a wildcard host in hosts.toml rewrites the registry address during the push

`nerdctl` reads the registry host configuration in `/etc/containerd/certs.d/<registry>:<port>/hosts.toml`. When that file contains `server = "http://<registry>:11443"` and a host table `[host."http://*"]` (with `capabilities = ["pull", "resolve", "push"]` and `skip_verify = true`), the `*` in the host table makes `nerdctl` replace the registry address with `*` during the push. The image is present locally (`nerdctl images` and `ctr images ls` list it), yet the pushes fail:

- `nerdctl push <registry>:11443/<project>/<image>:<tag>`, with or without `--insecure-registry`, prints `host will try HTTPS first since it is configured for HTTP with a TLS configuration`, then `FATA[0000] failed to do request: Head "https://*/v2/<project>/<image>/blobs/sha256:...": dial tcp: lookup *: no such host`.
- `nerdctl push ... --plain-http` fails with `FATA[0000] unknown flag: --plain-http`; that flag belongs to `ctr`, not `nerdctl`.
- `ctr -n k8s.io image push <registry>:11443/<project>/<image>:<tag> --plain-http` fails with `ctr: unable to resolve image to manifest: image "...": not found`, after a deprecation warning for the `configs` property of `[plugins."io.containerd.grpc.v1.cri".registry]`. `ctr` resolves the exact local reference, and `not found` means that reference is not in the `k8s.io` namespace.

Pointing both `server` and the host table at `https://<registry>:11443` stops the rewrite. A push can then still fail with an authentication error, which is a separate problem with the account.

### Cause 2: the push command carries `--insecure-registry`

On ACP 4.3 (ARM), `nerdctl login <registry>:11443 -u admin` prints `skipping verifying HTTPS certs` and `Login Succeeded`, and `nerdctl push <registry>:11443/<project>/<image>:<tag> --insecure-registry`, with the flag after the image reference, fails. The same push without `--insecure-registry` succeeds and prints `pushing as a reduced-platform image (application/vnd.docker.distribution.manifest...` and a digest. The failure is tied to the flag on that push command; the mechanism has not been determined.

## Resolution

### Cause 1

1. Read the host configuration `nerdctl` uses for the push target. The directory name must be the host and port in the push command:

   ```bash
   find /etc/containerd/certs.d -name hosts.toml -print
   sed -n '1,40p' /etc/containerd/certs.d/<registry-host>:<port>/hosts.toml
   ```

2. Only when the file names a server other than the push target, or has a wildcard host table such as `[host."http://*"]`, correct it. Copy the directory aside first.

   > **Warning:** Impact: `hosts.toml` is also used by containerd for pulls from this registry on the node, so a wrong edit breaks pulls of that registry's images. Precondition: the wildcard or mismatched host is confirmed in step 1. Rollback: restore the copy with `rm -rf /etc/containerd/certs.d && cp -a /root/certs.d.bak /etc/containerd/certs.d`.

   ```bash
   cp -a /etc/containerd/certs.d /root/certs.d.bak
   ```

   For the platform registry on `11443`, the corrected file is:

   ```toml
   server = "https://<registry-host>:11443"

   [host."https://<registry-host>:11443"]
     capabilities = ["pull", "resolve", "push"]
     skip_verify = true
   ```

   `skip_verify = true` turns off certificate verification for this host only. If the registry CA is available on the node, use `ca = "<path-to-ca.crt>"` instead.

3. Push again. containerd 1.5 and later reads `hosts.toml` on each pull or push, and `nerdctl` reads it itself, so no containerd restart is needed for this file alone.

   ```bash
   nerdctl push <registry-host>:11443/<project>/<repository>:<tag>
   ```

4. For `ctr`, compare the exact reference with the images in the `k8s.io` namespace before pushing:

   ```bash
   ctr -n k8s.io images ls | grep <image>
   ```

5. If the address is no longer rewritten and the push fails with `insufficient_scope` or `authentication required`, the account cannot push; see [Registry push fails with insufficient_scope or authentication required on ACP](Registry_push_fails_with_insufficient_scope_or_authentication_required_on_ACP.md).

### Cause 2

Log in, then push without the flag:

```bash
nerdctl login <registry-host>:11443 -u admin
nerdctl push <registry-host>:11443/<project>/<repository>:<tag>
```

A digest at the end of the output is the success check. If the push without the flag fails with a certificate or scheme error, read `/etc/containerd/certs.d/<registry-host>:11443/hosts.toml` as in Cause 1. If it fails with `insufficient_scope` or `denied`, the account is the problem; see the article linked in Cause 1, step 5.

## Diagnostic Steps

1. Confirm that the image is present locally under the reference being pushed:

   ```bash
   nerdctl images | grep <image>
   ctr -n k8s.io images ls | grep <image>
   ```

2. `nerdctl` and `ctr` failing differently, with `lookup *: no such host` after `host will try HTTPS first`, points at a wildcard host table in `hosts.toml` (Cause 1). Read `hosts.toml` before changing accounts.

3. A `nerdctl push` to `<registry>:11443` that carries `--insecure-registry` after a successful `nerdctl login` selects Cause 2. Retry once without the flag before reading `hosts.toml`.

4. `unknown flag: --plain-http` from `nerdctl` is a wrong flag, not a registry fault; `nerdctl` does not have it.

5. A `docker` or `nerdctl` push that fails with `http: server gave HTTP response to HTTPS client` is a scheme mismatch; see [Harbor push or pull fails because the client uses the wrong scheme: HTTP response to HTTPS client, or port 443 refused](Harbor_push_or_pull_fails_because_the_client_uses_the_wrong_scheme_HTTP_response_to_HTTPS_client_or_port_443_refused.md).
