---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.2"
  - "4.3"
---

# Envoy Gateway rejects underscore headers, forwards the backend Server header, or rewrites encoded slashes on ACP

Related articles: [Envoy Gateway returns 504, cuts requests at 15 seconds, or loses large request bodies on ACP](Envoy_Gateway_returns_504_cuts_requests_at_15_seconds_or_loses_large_request_bodies_on_ACP.md), [How to Migrate Ingress to Gateway API with Envoy Gateway on ACP](How_to_Migrate_Ingress_to_Gateway_API_with_Envoy_Gateway_on_ACP.md).

## Issue

Clients reach Envoy Gateway, but a request is rejected, altered, or fails a security check:

- A request header whose name contains an underscore, such as `X_Custom_Header`, is rejected: HTTP/1 returns `400` and HTTP/2 resets the stream. `curl -H "a_b: c"` to the backend Service returns `200`, and the same call through Envoy Gateway returns `400`. A `ClientTrafficPolicy` that should allow underscores was applied and the `400` stays.
- The external response includes a backend banner such as `Server: nginx/1.29.8`, and security requires it not to leave the cluster.
- A redirect breaks because a path such as `/redirect/https%3A%2F%2Fapp.example.com` arrives at the backend as `https:/app.example.com`: the encoded `%2F` was decoded and the double slash merged.

A policy edited inline in the UI can disappear after **Update**. Create `ClientTrafficPolicy` objects on their own.

## Root Cause

### Cause 1: withUnderscoresAction rejects header names that contain underscores

The default `withUnderscoresAction` of Envoy Gateway is `RejectRequest`, so a request with `_` in a header name gets `400` (HTTP/1) or a stream reset (HTTP/2). The header is rejected before route matching, so changing the HTTPRoute does not admit it.

A policy that is applied but not attached leaves the `400` in place. A policy that used the singular `targetRef` with empty `namespace` and `name`, with `withUnderscoresAction: Allow` directly under `spec`, did not work on a cluster where the field lives under `spec.headers`. The policy that cleared the `400` was created in the namespace of the target Gateway, named that Gateway in `spec.targetRefs` (`group: gateway.networking.k8s.io`, `kind: Gateway`), and set `spec.headers.withUnderscoresAction: Allow`. The policy belongs in the Gateway's namespace, not in the namespace where the Envoy Pods run (for example `envoy-gateway-operator`).

### Cause 2: the backend Server header is forwarded

Envoy Gateway forwards the backend's `Server` header; the banner is not added by the gateway. A separately created `ClientTrafficPolicy` that removes the header through `lateResponseHeaders` clears it.

### Cause 3: Envoy decodes escaped slashes and merges them

Envoy path normalization decodes escaped slashes in the URI and then merges the resulting `//`, so the backend no longer receives the intended path. A `ClientTrafficPolicy` with `path.escapedSlashesAction: KeepUnchanged` and `path.disableMergeSlashes: true` fixes it. A first version of such a policy that also carried a `settings` field was rejected with a compatibility error, because the policy affected several HTTP listeners sharing one port; with `settings` removed and only `path` kept, it saved and the redirect worked.

## Resolution

First list the fields that the CRDs on this cluster have, and use those names; UI forms do not expose every CRD field:

```bash
kubectl explain clienttrafficpolicy.spec --recursive | grep -Ei 'targetRef|sectionName|header|underscore|path|escaped|merge'
```

### Cause 1: withUnderscoresAction rejects header names that contain underscores

Only when the failing header name contains an underscore and the response is `400` or an HTTP/2 stream reset.

> **Warning:** `Allow` admits underscore header names to the backend for every listener the policy targets. Precondition: a captured request shows the underscore header and the backend needs it. Roll back by deleting the policy or setting the value back to `RejectRequest`.

```yaml
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: ClientTrafficPolicy
metadata:
  name: allow-underscore-headers
  namespace: <gateway-namespace>
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: <gateway-name>
  headers:
    withUnderscoresAction: Allow
```

Add `sectionName: <listener-name>` under the `targetRefs` entry only when a single listener must allow the header. Use the older form below only when `kubectl explain clienttrafficpolicy.spec.withUnderscoresAction` succeeds and `kubectl explain clienttrafficpolicy.spec.headers.withUnderscoresAction` does not:

```yaml
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: ClientTrafficPolicy
metadata:
  name: allow-underscores
  namespace: <gateway-namespace>
spec:
  targetRef:
    group: gateway.networking.k8s.io
    kind: Gateway
    name: <gateway-name>
  withUnderscoresAction: Allow
```

`DropHeader` removes the header and still accepts the request. Confirm the policy is attached before retrying: its `status` must list the Gateway as an ancestor with `Accepted` set to `True`. An empty `status`, or an empty target name, means it is not attached.

```bash
kubectl get clienttrafficpolicy -n <gateway-namespace>
kubectl get clienttrafficpolicy allow-underscore-headers -n <gateway-namespace> -o yaml
```

### Cause 2: the backend Server header is forwarded

Only when the external response carries the backend `Server` banner and a direct backend response has the same one, and `kubectl explain clienttrafficpolicy.spec.headers.lateResponseHeaders` succeeds.

> **Warning:** `lateResponseHeaders.remove` strips the header from every response on the targeted Gateway or listener. Roll back by deleting the policy. If the Gateway already has a `ClientTrafficPolicy` for the same target, add the `headers` block to it instead of creating a second one.

```yaml
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: ClientTrafficPolicy
metadata:
  name: strip-server-header
  namespace: <gateway-namespace>
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: <gateway-name>
  headers:
    lateResponseHeaders:
      remove:
        - server
```

A response dump should no longer contain the `Server:` line.

### Cause 3: Envoy decodes escaped slashes and merges them

Only when a captured request path contains `%2F` and the backend receives it decoded with the slashes merged.

> **Warning:** `KeepUnchanged` and `disableMergeSlashes: true` change path normalization for every request on the targeted Gateway or listener and on every HTTP listener that shares the port. Routes then match the raw path, so a path rule that relied on normalization (for example to block `//admin` or `%2Fadmin`) can stop matching those variants. Review the path-based rules on that port first. Save existing policies; roll back by deleting the new policy or re-applying the saved file.

```bash
kubectl get clienttrafficpolicy -n <gateway-namespace> -o yaml > /tmp/ctp-before.yaml
```

```yaml
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: ClientTrafficPolicy
metadata:
  name: keep-escaped-slashes
  namespace: <gateway-namespace>
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: <gateway-name>
  path:
    escapedSlashesAction: KeepUnchanged
    disableMergeSlashes: true
```

If apply or the UI reports a compatibility error about several HTTP listeners on one port, remove any `settings` field from the policy and keep only `path`. If the Gateway already has a `ClientTrafficPolicy`, add the `path` block to it.

## Diagnostic Steps

1. Capture the status and headers through the gateway, with and without the underscore header:

   ```bash
   curl -sv -o /dev/null -D /tmp/gw.hdr -H 'Host: app.example.com' -H 'X_Custom_Header: 1' --max-time 20 "https://192.0.2.20/<path>"
   curl -sv -o /dev/null -H 'Host: app.example.com' --max-time 20 "https://192.0.2.20/<path>"
   grep -i '^server:' /tmp/gw.hdr
   ```

   `400` or a reset only with the underscore header: Cause 1. A `Server:` line equal to the backend's own: Cause 2.

2. Read which policies exist and where their fields sit:

   ```bash
   kubectl get clienttrafficpolicy -A
   kubectl get clienttrafficpolicy -n <gateway-namespace> -o yaml
   ```

   A policy in the wrong namespace, with an empty target, or with `withUnderscoresAction` at a level `kubectl explain` does not show, does not fix Cause 1.

3. Send a request with `%2F` and compare what the backend receives:

   ```bash
   curl -sk -o /dev/null -w '%{http_code} %{redirect_url}\n' -H 'Host: app.example.com' 'https://192.0.2.20/redirect/https%3A%2F%2Fapp.example.com%2Fpath'
   kubectl get clienttrafficpolicy -n <gateway-namespace> -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.path}{"\n"}{end}'
   ```

   The backend sees `https:/app.example.com/path` and no policy sets `escapedSlashesAction: KeepUnchanged`: Cause 3.

Gateway logs for a retry are on the Envoy data-plane Pod: `kubectl logs -n <data-plane-namespace> <envoy-pod> -c envoy`.
