---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Requests through Envoy Gateway are cut off after 15 seconds because the HTTPRoute sets no timeouts on ACP

## Issue

A service is exposed through Envoy Gateway with an `HTTPRoute`. Short requests work, but every request that takes longer than about 15 seconds to complete is disconnected at the 15-second mark, for example a long API call or a model inference request to a backend Service. The same request sent to the Service directly, without the gateway, completes.

The cut happens at the same elapsed time on every attempt, independent of the response size and of the client.

A team that wants one timeout for all routes under a Gateway attaches a `BackendTrafficPolicy` to the Gateway, yet a route still ends at 15 seconds.

## Root Cause

### Cause 1: the HTTPRoute rule has no timeouts, so the default request timeout of about 15 seconds applies

The timeouts of an `HTTPRoute` rule are set in `spec.rules[].timeouts`:

| Field | Meaning |
| --- | --- |
| `timeouts.request` | The maximum time for the gateway to complete the HTTP response after it has received the full client request. When the field is not set, the default timeout applies, typically 15 seconds. `0s` removes the limit. |
| `timeouts.backendRequest` | The maximum time for a single call from the gateway to the backend, from the start of the request to the end of the backend response. When it is set, it must not be larger than `timeouts.request`. |

A rule created without the `timeouts` block (in the console, a route whose Timeout option was left at **Default**) uses the default. Any response that the backend has not finished within about 15 seconds is ended by the gateway, which the client sees as a disconnect after 15 seconds. Setting both timeouts on the rule to a value above the longest expected response time removes the cut.

### Cause 2: a Route-level BackendTrafficPolicy replaces the Gateway-level one, or the route sets its own timeout

One `BackendTrafficPolicy` whose `spec.targetRefs` names the `Gateway` sets `spec.settings.timeout.http.requestTimeout` for every `HTTPRoute` and `GRPCRoute` attached to that Gateway (all listeners, unless `sectionName` narrows it), so one policy is enough to change the timeout for a whole Gateway. It does not take effect on a route in two cases:

- The `HTTPRoute` sets `spec.rules[].timeouts.request`. The timeout on the route takes precedence over the Gateway-level policy, so the route uses the value written there.
- The route is attached to its own `BackendTrafficPolicy`. That policy replaces the Gateway-level policy in full instead of merging with it, so the route falls back to the default 15 seconds unless its own policy also sets `requestTimeout`.

## Resolution

### Cause 1: the HTTPRoute rule has no timeouts, so the default request timeout of about 15 seconds applies

1. Find the route that serves the failing path and check its rules for `timeouts`:

   ```bash
   kubectl get httproute -n <namespace>
   kubectl get httproute -n <namespace> <route-name> -o yaml > "$HOME/<route-name>.before.yaml"
   kubectl get httproute -n <namespace> <route-name> \
     -o jsonpath='{range .spec.rules[*]}{.backendRefs[*].name}{"\t"}{.timeouts}{"\n"}{end}'
   ```

   An empty second column for the rule that routes to the backend confirms this cause.

2. Add `timeouts` to that rule. Choose a value larger than the longest response time the backend needs; the example uses 60 seconds. Keep `backendRequest` less than or equal to `request`.

   ```yaml
   spec:
     rules:
       - backendRefs:
           - group: ""
             kind: Service
             name: <service-name>
             port: <service-port>
             weight: 100
         timeouts:
           request: 60s
           backendRequest: 60s
   ```

   Edit the route with `kubectl edit httproute -n <namespace> <route-name>` and add the block under the matching rule, keeping its existing `matches` and `filters`. In the console, open the route under **Networking → Gateway → Routes**, and in the rule's **Options** set **Timeout** to **Custom** for both the request timeout and the backend request timeout.

   Setting a timeout to **Unlimited** (`0s`) removes the limit entirely; prefer a bounded value so that a hung backend does not hold gateway connections indefinitely.

   Rollback: `kubectl apply -f "$HOME/<route-name>.before.yaml"`.

3. Repeat the long request through the gateway (see Diagnostic Steps, step 1). It must now complete, or end at the new limit instead of at 15 seconds.

If a `BackendTrafficPolicy` is attached to the route or its Gateway, its `spec.settings.timeout.http.requestTimeout` is another request timeout on the path (default 15 seconds). Check it as well, and make sure it is not shorter than the value set on the route.

### Cause 2: a Route-level BackendTrafficPolicy replaces the Gateway-level one, or the route sets its own timeout

1. Read the policies that attach to the Gateway and to the route, and the route's own timeouts:

   ```bash
   kubectl get backendtrafficpolicy -A
   kubectl get backendtrafficpolicy -n <gateway-namespace> <policy-name> -o jsonpath='{.spec.targetRefs}{"\n"}{.spec.settings.timeout}{"\n"}'
   kubectl get httproute -n <namespace> <route-name> -o jsonpath='{range .spec.rules[*]}{.timeouts}{"\n"}{end}'
   ```

2. Create one `BackendTrafficPolicy` that targets the Gateway. The policy must be in the same namespace as the Gateway; leave `sectionName` out to cover all listeners:

   ```yaml
   apiVersion: gateway.envoyproxy.io/v1alpha1
   kind: BackendTrafficPolicy
   metadata:
     name: global-timeout
     namespace: <gateway-namespace>
   spec:
     targetRefs:
       - group: gateway.networking.k8s.io
         kind: Gateway
         name: <gateway-name>
     settings:
       timeout:
         http:
           requestTimeout: 30s
   ```

   > **Warning:** A policy on the Gateway changes the request timeout of every `HTTPRoute` and `GRPCRoute` under it, and a value shorter than a backend needs cuts those requests. Precondition: step 1 was read and the value is longer than the longest expected response. Rollback: `kubectl delete backendtrafficpolicy -n <gateway-namespace> global-timeout`.

3. For every route that is attached to its own `BackendTrafficPolicy`, set the same `requestTimeout` in that policy, or remove the route-level policy if the Gateway value should apply to it. For an `HTTPRoute` that sets `rules[].timeouts.request`, change that value to the intended timeout, because it wins over the Gateway policy.

4. Repeat the long request through the gateway; it must now end at the new limit instead of at 15 seconds.

## Diagnostic Steps

1. Time the request through the gateway and compare it with a request that bypasses the gateway:

   ```bash
   curl -sS -o /dev/null -w '%{http_code} %{time_total}\n' --max-time 300 https://<gateway-host>/<path>
   kubectl -n <namespace> port-forward svc/<service-name> 18080:<service-port> &
   curl -sS -o /dev/null -w '%{http_code} %{time_total}\n' --max-time 300 http://127.0.0.1:18080/<path>
   kill %1
   ```

   Expected for this cause: the gateway request ends at about `15` seconds without a complete response, while the direct request completes and takes longer than 15 seconds. If the direct request also fails, the problem is in the backend, not the gateway.

2. Check the route rule for `timeouts` (Resolution, step 1). No `timeouts` on the rule, with a cut at about 15 seconds, is this cause.

3. List the Envoy Gateway policies that could add their own timeouts to the same path:

   ```bash
   kubectl get backendtrafficpolicy,clienttrafficpolicy -A
   kubectl get backendtrafficpolicy -n <namespace> <policy-name> -o jsonpath='{.spec.targetRefs}{"\n"}{.spec.settings.timeout}{"\n"}'
   ```

   A `BackendTrafficPolicy` that targets the route or its Gateway with a short `requestTimeout` cuts requests in the same way; raise it there.

4. If the cut happens at a different, fixed time (for example 60 or 120 seconds) and the route already sets timeouts above it, the limit is in another hop in front of the gateway, such as an external load balancer; check that device's idle or request timeouts.

5. A Gateway-level `BackendTrafficPolicy` exists and the route still ends at 15 seconds (Cause 2): check whether the route carries its own `BackendTrafficPolicy` or sets `rules[].timeouts.request`:

   ```bash
   kubectl get backendtrafficpolicy -A -o custom-columns='NS:.metadata.namespace,NAME:.metadata.name,TARGETS:.spec.targetRefs[*].kind,TIMEOUT:.spec.settings.timeout.http.requestTimeout'
   kubectl get httproute -n <namespace> <route-name> -o jsonpath='{range .spec.rules[*]}{.timeouts}{"\n"}{end}'
   ```

   A route-level policy for the route, or a `request` timeout on the route rule, is this cause.
