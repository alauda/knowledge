---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.16"
  - "4.0"
  - "4.0.2"
  - "4.2"
  - "4.3"
  - "4.3.2"
---

# Login fails with invalid authorization code or Unregistered redirect_uri on ACP

## Issue

The platform login page fails with `invalid authorization code`, `The authorization code is invalid`, or `授权码不合法` (invalid authorization code). Related forms:

- Access through an external domain fails with `Unregistered redirect_url` and a URL ending in `/console-platform`.
- In the browser developer tools, the `authorize?access_type=offline&client_id=alauda-auth...` request returns HTTP 400 with `"message": "Unregistered redirect_uri (\"https://<external-address>:2443/console-portal\")."` and `"reason": "ErrReqInvalid"`.
- A newly deployed cluster rejects `admin` with the password set at install, and a redeploy is being considered.
- The platform works by IP and fails through an Nginx proxy domain, a mapped port, or a NAT/DNAT external IP, while a domain name with its own certificate works.
- After an upgrade the error remains even when the browser history is cleared.
- The same error clears as soon as a private browser window is used.

A login page that says the authorization code has expired, an HTTP 500 before any authorization code is returned, a login loop, or an internal error are different failures; see [ACP login loops or returns to the login page because erebus or frontend is unhealthy](ACP_login_loops_or_returns_to_the_login_page_because_erebus_or_frontend_is_unhealthy.md) and [ACP login shows an internal error from a bad Dex cache, or the standby global cluster cannot log in](ACP_login_shows_an_internal_error_from_a_bad_Dex_cache_or_the_standby_global_cluster_cannot_log_in.md). A browser that reaches Dex and is then sent to a second host is covered in [OIDC clients and pages are sent to the wrong Dex issuer address on ACP](OIDC_clients_and_pages_are_sent_to_the_wrong_Dex_issuer_address_on_ACP.md).

## Root Cause

### Cause 1: the browser uses an access address that is not registered

The address the user types is a mapped external IP, a forwarded domain, or a port published in front of the platform, while the platform access addresses contain only the internal address. Dex does not accept that URL as a redirect target, so the authorization code is checked against a different address than the one that issued it, or the redirect is refused as `Unregistered redirect_url`. The same gap exists when the external address was left blank at install time: the console is reachable on the internal address only. Registering the external address as an additional platform access address (`spec.alternativeURLs` of the `prdb` resource `base` on the global cluster) fixes it without a redeploy. Registration does not create forwarding: the NAT, DNAT, or proxy mapping from the external address to the platform still has to exist. Right after the address is added, a retry can still fail for a short time.

### Cause 2: the `alauda-auth` oauth2client lists only `S256` in `codeChallengeMethods`

Typically after an upgrade, login returns `授权码不合法` and clearing the browser history changes nothing. Apollo logs no error, the frontend image is already the post-upgrade image, and there is no frontend `rpch` (ResourcePatch). The `oauth2client` object in `cpaas-system` used by the login has `codeChallengeMethods` set to `S256` only. The login flow needs the `plain` code challenge method, so the authorization code is rejected. Adding `plain` recovers login. On an upgrade from 4.0.2 to 4.3.2, adding `plain` recovered login only temporarily, and recreating the `region` component made the fix last.

### Cause 3: a stale browser cookie or session holds the previous attempt

Login returns `Invalid authorization code`, and the same account succeeds in a newly opened private window. A mapped port (for example `2443`) can show `授权码不合法` and a 400 `Unregistered redirect_uri` even when the public URL is already registered, and the private window logs in. No platform object needs to change.

### Cause 4: custom SSO calls Dex on the internal VIP

A custom SSO reaches Dex through the internal VIP, never through the mapped external IP and port the users open. The SSO `ModuleInfo` has an empty `acpUrl`. Setting the platform external access address to that mapped IP and port, and `acpUrl` to the same address, restores SSO.

### Cause 5: an `rpch` left by a hand edit of `dex-configmap` blocks `alternativeURLs`

The new address is on `alternativeURLs` and login still returns `授权码不合法`. At some earlier time `dex-configmap` in `cpaas-system` was edited by hand, and the platform saved that edit as a ResourcePatch (`rpch`, release `cpaas-system/auth-manager`, `status.phase: Active`) with a `jsonPatch` `op: replace` on `/data/config.yaml` of `dex-configmap`. That replacement hard-codes the Dex `issuer`, the `redirectURIs` of `client_id: alauda-auth`, and the `custom_redirect_url` entries with the old address, so every render of `dex-configmap` is overwritten and the new `alternativeURLs` value never reaches Dex. Deleting the `rpch`, writing `alternativeURLs` again, and waiting for the component to be rendered again restores login.

## Resolution

### Cause 1: the browser uses an access address that is not registered

1. On the global cluster, compare the address in the browser with the addresses the platform and Dex accept:

   ```bash
   kubectl get prdb base -o yaml | grep -n -A10 alternativeURLs
   kubectl -n cpaas-system get cm dex-configmap -o yaml
   ```

2. Log in through an address that is already registered (for example the internal IP) and add the external IP or domain in **Platform Management** > **Platform Settings** > **Platform Parameters** > **Update Platform Access Address**, as an additional access address. The same field can be edited on the object:

   > **Warning:** `prdb base` drives the platform access addresses rendered into the Dex configuration; a malformed entry can break login on every address. Precondition: the failing address is confirmed missing from `alternativeURLs`. Back up the object first. Rollback: `kubectl apply -f /tmp/prdb-base.bak.yaml`.

   ```bash
   kubectl get prdb base -o yaml > /tmp/prdb-base.bak.yaml
   kubectl edit prdb base
   ```

   ```yaml
   spec:
     alternativeURLs:
       - https://<existing-address>
       - https://198.51.100.20:2443
   ```

   Keep the existing entries and add the exact scheme, host, and port that the browser uses.

3. Retry login on the external address in a new browser session. Allow a short wait before concluding that the registration did not help. If the address is already on `alternativeURLs` and login still fails, continue with Cause 5 before editing Dex by hand.

### Cause 2: the `alauda-auth` oauth2client lists only `S256` in `codeChallengeMethods`

1. Find the platform client and read its methods:

   ```bash
   kubectl get oauth2clients.dex.coreos.com -n cpaas-system \
     -o jsonpath='{range .items[?(@.id=="alauda-auth")]}{.metadata.name}{"\n"}{end}'
   kubectl get oauth2client -n cpaas-system <oauth2client-name> -o yaml | grep -n -A3 codeChallengeMethods
   ```

   Builds that still keep clients in `dex-configmap` use `staticClients` there instead of the custom resource.

2. Add `plain` as a second entry and keep `S256`.

   > **Warning:** Editing the `alauda-auth` oauth2client changes the platform login client; a wrong edit rejects every login that uses it. Precondition: `codeChallengeMethods` lists `S256` without `plain`. Back up the object first; the backup contains the client secret. Rollback: `kubectl apply -f /tmp/oauth2client.bak.yaml`.

   ```bash
   kubectl get oauth2client -n cpaas-system <oauth2client-name> -o yaml > /tmp/oauth2client.bak.yaml
   kubectl edit oauth2client -n cpaas-system <oauth2client-name>
   ```

   ```yaml
   codeChallengeMethods:
     - S256
     - plain
   ```

3. Log in again. Clearing the cache is not the step that fixes this cause.

4. If the error returns after an upgrade (for example from 4.0.2 to 4.3.2), recreate the `region` component. Check the frontend version first:

   ```bash
   kubectl get ars -n cpaas-system frontend -o yaml | grep -i version
   ```

   > **Warning:** Deleting the `region` ARS in `cpaas-system` rebuilds that component. When the frontend is older than 4.3, the delete also removes the frontend Deployment and the console stays down until the `base` ARE is re-triggered. Business workloads are not deleted. Precondition: `plain` is present and the error came back after an upgrade. Back up the ARS first. Rollback: `kubectl apply -f /tmp/region-ars.bak.yaml`.

   ```bash
   kubectl get ars -n cpaas-system region -o yaml > /tmp/region-ars.bak.yaml
   kubectl delete ars -n cpaas-system region
   ```

   With a 4.3 frontend, wait until the `region` component returns and log in again. With an older frontend, re-trigger the `base` ARE by adding a harmless key (for example `a: b`) under `spec.values`, then wait until the frontend Pods are Running:

   > **Warning:** The console stays unavailable until the frontend is back. Precondition: the frontend is older than 4.3 and the `region` delete removed the frontend Deployment. Rollback: remove the added key, or apply the backup taken before the edit.

   ```bash
   kubectl get are base -n cpaas-system -o yaml > /tmp/are-base.bak.yaml
   kubectl edit are base -n cpaas-system
   kubectl get pod -A | grep frontend
   ```

### Cause 3: a stale browser cookie or session holds the previous attempt

1. Confirm that the address is really registered:

   ```bash
   kubectl -n cpaas-system get cm dex-configmap -o yaml | grep -n '<external-address>'
   kubectl get prdb base -o yaml | grep -n -A10 alternativeURLs
   ```

2. Open a private window, or clear the site cookies for the platform address, and log in once. If a private window still returns `invalid authorization code`, go back to Cause 1 and Cause 2.

### Cause 4: custom SSO calls Dex on the internal VIP

1. Find the SSO `ModuleInfo` and read `acpUrl`:

   ```bash
   kubectl get moduleinfo -A
   kubectl get moduleinfo <sso-moduleinfo> -o yaml > /tmp/sso-moduleinfo.bak.yaml
   ```

2. Set the platform external access address to the mapped external IP and port (Cause 1), and set `acpUrl` on the SSO `ModuleInfo` to the same address.

   > **Warning:** This moves SSO callbacks onto the mapped IP and port; clients that still use the internal VIP follow the new address. Precondition: SSO calls Dex on the internal VIP and `acpUrl` is empty. Rollback: `kubectl apply -f /tmp/sso-moduleinfo.bak.yaml` and restore the previous access address.

   ```bash
   kubectl edit moduleinfo <sso-moduleinfo>
   ```

### Cause 5: an `rpch` left by a hand edit of `dex-configmap` blocks `alternativeURLs`

1. Find the `rpch` that targets `dex-configmap`:

   ```bash
   kubectl get rpch -A
   kubectl get rpch -A -o yaml | grep -n -B8 -A4 'dex-configmap'
   kubectl get ars -n cpaas-system
   ```

   The matching `rpch` replaces `/data/config.yaml` of `dex-configmap`, and its embedded `issuer` and `redirectURIs` still show the old address.

2. Back it up and delete it.

   > **Warning:** Deleting the `rpch` drops the override saved from the hand edit of `dex-configmap`; addresses that existed only in that edit disappear until they are on `alternativeURLs`. Precondition: the `rpch` corresponds to that hand edit. Rollback: remove `metadata.resourceVersion` and `metadata.uid` from the backup, then `kubectl apply -f /tmp/rpch-dex.bak.yaml`; that also brings back the old address in `dex-configmap`.

   ```bash
   kubectl get rpch -n <namespace> <rpch-name> -o yaml > /tmp/rpch-dex.bak.yaml
   kubectl delete rpch -n <namespace> <rpch-name>
   ```

3. Add the new address to `alternativeURLs` again (Cause 1), wait until the ARS Pods are Ready, and retry login in a new browser session. `dex-configmap` now carries the new address:

   ```bash
   kubectl -n cpaas-system get cm dex-configmap -o yaml | grep -n -E 'issuer|redirectURIs|custom_redirect_url' -A3
   ```

## Diagnostic Steps

Run these on the global cluster:

```bash
kubectl get prdb base -o yaml | grep -n -A10 alternativeURLs
kubectl get rpch -A | grep -i -E 'dex|auth'
kubectl get oauth2clients.dex.coreos.com -n cpaas-system -o yaml | grep -n -A3 codeChallengeMethods
kubectl -n cpaas-system get pods -o name | grep -Ei 'apollo|dex'
kubectl -n cpaas-system logs <apollo-pod> --tail=80
```

| What you see | Cause |
| --- | --- |
| The browser host (external IP, domain, mapped port, DNAT address) is not in `alternativeURLs`, including a new deployment whose external address was left blank | Cause 1 |
| `authorize` returns 400 `Unregistered redirect_uri` and the URL is missing from `alternativeURLs` and `dex-configmap` | Cause 1; if present, Cause 3 or Cause 5 |
| History cleared, Apollo quiet, frontend current, `codeChallengeMethods` lists `S256` without `plain` | Cause 2 |
| A private window logs in and the normal window does not | Cause 3 |
| SSO calls Dex on the internal VIP and `ModuleInfo` `acpUrl` is empty | Cause 4 |
| The new address is on `alternativeURLs`, `dex-configmap` was edited by hand, and an `rpch` for it remains | Cause 5 |

A newly added access address that is redirected elsewhere or reports that the domain is not allowed, without any authorization-code text, is covered in [Platform access fails or navigation entries disappear after a load balancer, DNS, or access address change on ACP](Platform_access_fails_or_navigation_entries_disappear_after_a_load_balancer_DNS_or_access_address_change_on_ACP.md).
