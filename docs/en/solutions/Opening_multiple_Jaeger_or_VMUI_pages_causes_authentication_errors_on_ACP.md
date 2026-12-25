---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Opening multiple Jaeger or VMUI pages causes authentication errors on ACP

## Issue

One Jaeger UI works when it is the only page open. Opening a Jaeger UI for a second cluster causes both Jaeger pages to report errors. Similar interference occurs when Jaeger and VMUI pages are open together: two VMUI pages work, but opening Jaeger causes all of the pages to fail.

## Root Cause

### Cause 1: OAuth2 Proxy cookies are not scoped to each Jaeger service

The OAuth2 Proxy configuration for Jaeger does not set distinct `--cookie-name` and `--cookie-path` arguments. Services under the same platform domain therefore use overlapping OAuth2 Proxy cookies. Opening another protected service replaces or sends a cookie that does not belong to the current Jaeger path, which breaks authentication on the already-open pages.

## Resolution

### Cause 1: OAuth2 Proxy cookies are not scoped to each Jaeger service

1. Identify the OAuth2 Proxy configuration Secret used by the Jaeger UI deployment in each affected cluster:

   ```bash
   kubectl get deployment -n <jaeger-namespace> <jaeger-ui-deployment> -o yaml \
     | grep -n -B3 -A3 -E 'oauth2-proxy|secretName'
   kubectl get secret -n <jaeger-namespace> <oauth2-proxy-config-secret> \
     -o go-template='{{range $k, $v := .data}}{{printf "%s\n" $k}}{{end}}'
   ```

2. Back up the Secret and decode the data key that contains the OAuth2 Proxy arguments:

   ```bash
   kubectl get secret -n <jaeger-namespace> <oauth2-proxy-config-secret> -o yaml \
     > /tmp/<oauth2-proxy-config-secret>.yaml
   kubectl get secret -n <jaeger-namespace> <oauth2-proxy-config-secret> \
     -o jsonpath='{.data.<config-key>}' | base64 -d > /tmp/jaeger-oauth2-proxy.conf
   ```

3. Add these arguments to the existing OAuth2 Proxy argument list. Use a different rendered cluster name for every cluster and set the path to that Jaeger service's base path:

   ```text
   --cookie-name=_oauth2_proxy_jaeger_<cluster-name>
   --cookie-path=<jaeger-base-path>
   ```

   In a template that defines `CLUSTER_NAME` and `JAEGER_BASEPATH`, the equivalent entries are:

   ```text
   --cookie-name=_oauth2_proxy_jaeger_${CLUSTER_NAME}
   --cookie-path=${JAEGER_BASEPATH}
   ```

4. Patch only the edited Secret key:

   > **Warning:** Changing OAuth2 Proxy cookie settings invalidates existing Jaeger login cookies and can make the Jaeger UI unavailable until its proxy reloads. Do this only when opening Jaeger or VMUI pages causes cross-page failures and the two cookie arguments are absent. Rollback: `kubectl apply -f /tmp/<oauth2-proxy-config-secret>.yaml`.

   ```bash
   CONFIG_VALUE=$(base64 -w0 /tmp/jaeger-oauth2-proxy.conf)
   kubectl patch secret -n <jaeger-namespace> <oauth2-proxy-config-secret> --type=merge \
     -p "{\"data\":{\"<config-key>\":\"${CONFIG_VALUE}\"}}"
   unset CONFIG_VALUE
   ```

5. Apply the same change in every affected business cluster. Ensure that each cluster receives a unique cookie name and the correct Jaeger base path. Let the owning controller reload the configuration; if the existing OAuth2 Proxy Pod does not reload Secret changes, restart only its owning workload:

   > **Warning:** Restarting the OAuth2 Proxy workload interrupts new Jaeger UI authentication until the replacement Pod is Ready. Do this only after the Secret contains the two arguments and the running proxy has not reloaded them. The controller recreates the Pod; rollback the Secret from its backup if the replacement does not start.

   ```bash
   kubectl rollout restart deployment -n <jaeger-namespace> <jaeger-ui-deployment>
   kubectl rollout status deployment -n <jaeger-namespace> <jaeger-ui-deployment>
   ```

6. Clear the old OAuth2 Proxy cookies for the platform domain, sign in again, and repeat the multi-page test.

## Diagnostic Steps

1. Reproduce the page interaction:

   - Open one Jaeger UI. It works.
   - Open Jaeger for a second cluster. Both pages fail; or open two working VMUI pages and then open Jaeger, after which all three fail.

2. Inspect the Jaeger OAuth2 Proxy arguments:

   ```bash
   kubectl get deployment -n <jaeger-namespace> <jaeger-ui-deployment> -o yaml \
     | grep -E -- '--cookie-name|--cookie-path'
   ```

   If the deployment reads arguments from a Secret, decode the relevant key as shown in the Resolution. This cause is confirmed when the arguments are absent and the cross-page reproduction matches.

3. After the change, verify that each cluster's rendered `--cookie-name` is unique and `--cookie-path` matches its Jaeger base path. Opening both Jaeger pages and VMUI at the same time should no longer make any of them fail.
