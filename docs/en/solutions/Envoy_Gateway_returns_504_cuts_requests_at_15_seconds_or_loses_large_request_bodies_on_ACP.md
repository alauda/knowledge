---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.2"
  - "4.3"
---

# Envoy Gateway returns 504, cuts requests at 15 seconds, or loses large request bodies on ACP

Related articles: [Requests through Envoy Gateway are cut off after 15 seconds because the HTTPRoute sets no timeouts on ACP](Requests_through_Envoy_Gateway_are_cut_off_after_15_seconds_because_the_HTTPRoute_sets_no_timeouts_on_ACP.md), [Envoy Gateway rejects underscore headers, forwards the backend Server header, or rewrites encoded slashes on ACP](Envoy_Gateway_rejects_underscore_headers_forwards_the_backend_Server_header_or_rewrites_encoded_slashes_on_ACP.md).

## Issue

Requests through Envoy Gateway (or an entry in front of the cluster) fail by size or time:

- A request body larger than about 1MiB fails, for example a base64 image or a body over 30MiB; a smaller body, or the same call through a NodePort, can succeed.
- External calls time out at 15 seconds, and the team wants 30 seconds for every route on a Gateway, not a setting on one HTTPRoute. The UI does not expose `rules.timeouts.request`. An API that needs about 17 seconds fails at 15 seconds through the gateway and succeeds on the Pod directly.
- The Gateway keeps returning `504`, and some `x-request-id` values cannot be found in the application log search, so it looks as if those requests never reached the backend.
- Requests of about 16 KB or more are lost with no application log line, while smaller requests on the same entry work.
- A team asks for recommended values for the `BackendTrafficPolicy` HTTP timeouts `connectionIdleTimeout`, `requestTimeout` and `maxConnectionDuration`, which are unset by default.

## Root Cause

### Cause 1: the request body exceeds the proxy buffer limit

Calls with a body over 1MiB fail through Ingress or Envoy Gateway while the Ingress or route itself is valid. The limit is the proxy's request body buffer, not the route match. On the Ingress path, `nginx.ingress.kubernetes.io/proxy-body-size: "50m"` allows the large body. On the Envoy Gateway path, the field is `BackendTrafficPolicy.spec.requestBuffer.limit` bound to the HTTPRoute; `100Mi` was the value chosen for bodies over 30MiB, and its effect has to be verified on the target cluster.

### Cause 2: a Gateway-wide timeout is a policy field, not a route annotation

When an HTTPRoute rule sets no `timeouts`, the default request timeout of about 15 seconds applies. One value for a whole Gateway can be set only where `ClientTrafficPolicy` or `BackendTrafficPolicy` on that cluster exposes a timeout field and can target the Gateway (or a listener through `sectionName`). If those CRDs expose no timeout field, only HTTPRoute `rules.timeouts.request` is available, and a Gateway-wide default is a product enhancement, not a hidden flag (this was the answer for ACP 4.3.1). On 4.2.2, and on 4.3 builds whose route form has no timeout field, the route timeout is edited in YAML.

Without an explicit business requirement, leave the `BackendTrafficPolicy` `timeout` fields (`connectionIdleTimeout`, `requestTimeout`, `maxConnectionDuration`) unset; the default configuration is the recommended one.

### Cause 3: the HTTPRoute timeout is lower than the backend response time

The client gets a stream of `504` responses. In the Envoy access log those requests show `response_code` `504` and response flag `UT` (upstream request timeout), and their duration stops at the route's `rules[].timeouts.request` or `rules[].timeouts.backendRequest`. Raising the timeout above the backend's response time stops the `504`s.

An `x-request-id` missing from the application log search does not prove that the request skipped the backend. When sampled `504` request IDs were looked up, all were in the application logs; the missing IDs came from a log system that collected only transaction logs.

### Cause 4: a WAF in front of the cluster drops requests of about 16 KB

Requests of about 16 KB or more are lost before they reach the cluster, and the application has no log line for them. The same failure remains when the workload runs with `hostNetwork` and is called on the node IP directly, which rules out the container network and the node network stack. A WAF in front of the cluster had an interception rule that blocked these requests; the fix was a change to the WAF policy, with no platform setting changed. The workload behind it was a self-deployed gateway exposed through NodePort, so this cause can look like an Envoy Gateway limit without involving it.

## Resolution

First list the fields that the policy CRDs on this cluster have:

```bash
kubectl explain backendtrafficpolicy.spec --recursive | grep -Ei 'timeout|targetRef|sectionName|requestBuffer'
kubectl explain clienttrafficpolicy.spec --recursive | grep -Ei 'timeout|targetRef|sectionName'
```

### Cause 1: the request body exceeds the proxy buffer limit

Only when bodies over 1MiB fail and smaller bodies on the same route succeed. For an Ingress entry, add the annotation (it does not replace the Ingress rules):

```bash
kubectl annotate ingress <ingress-name> -n <app-namespace> nginx.ingress.kubernetes.io/proxy-body-size=50m --overwrite
```

For Envoy Gateway, bind `requestBuffer.limit` to the HTTPRoute, and verify it on the cluster after apply.

> **Warning:** A larger buffer makes Envoy hold larger bodies in memory and raises memory use on the data-plane Pods. Precondition: the failure is the body-size limit, not a client timeout. Roll back by deleting the policy or restoring the previous limit.

```yaml
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: BackendTrafficPolicy
metadata:
  name: allow-large-body
  namespace: <route-namespace>
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: HTTPRoute
      name: <route-name>
  requestBuffer:
    limit: 100Mi
```

If `kubectl explain` shows `requestBuffer` under a different path, follow it. A policy that does not target this HTTPRoute does not change its limit.

### Cause 2: a Gateway-wide timeout is a policy field, not a route annotation

If `kubectl explain` lists a timeout field and `targetRefs` can point at the Gateway or a listener, set that field (for example to `30s`) in a policy in the Gateway namespace, using the name `kubectl explain` prints. Do not add a key that it does not list.

Otherwise set `rules.timeouts.request` on the existing HTTPRoute, keeping its other rules:

```bash
kubectl get httproute <route-name> -n <route-namespace> -o yaml > /tmp/httproute-before.yaml
cp /tmp/httproute-before.yaml /tmp/httproute-edited.yaml
vi /tmp/httproute-edited.yaml     # add "timeouts: {request: 30s}" to the matching rule
```

> **Warning:** A longer timeout holds gateway and backend capacity for slow requests. Precondition: the 15-second cut is the failure and the backend can run for the new duration. Roll back with `kubectl apply -f /tmp/httproute-before.yaml`.

```bash
kubectl apply -f /tmp/httproute-edited.yaml
```

For the `BackendTrafficPolicy` timeouts, leave `timeout` unset unless the business has a specific requirement.

### Cause 3: the HTTPRoute timeout is lower than the backend response time

Only when the `504` access-log lines carry `UT` and their duration matches the configured timeout.

```bash
kubectl get httproute <route-name> -n <route-namespace> -o jsonpath='{range .spec.rules[*]}{.timeouts}{"\n"}{end}'
```

Raise `timeouts.request` on the rule that returns `504` with the export, edit and apply flow of Cause 2. If the rule also sets `timeouts.backendRequest`, raise it too; Gateway API requires `backendRequest` to be no greater than `request`. Choose a value above the slowest normal backend response, not an unlimited one.

> **Warning:** A larger route timeout lets slow backend calls hold Envoy connections and backend workers longer. Roll back with `kubectl apply -f /tmp/httproute-before.yaml`.

Keep watching after the change, including whether one gateway replica returns far more `504`s than the others (Diagnostic Steps). Before treating a missing request ID as a dropped request, confirm the log system's collection scope with its owners.

### Cause 4: a WAF in front of the cluster drops requests of about 16 KB

No platform change fixes this. Give the WAF or network team the client address, the destination address and port, the request size and the time of a failing request, and ask them to adjust the matching interception rule. Then retry the same request.

## Diagnostic Steps

1. Retry with a small body and with a body just over 1MiB. Failure only for the large body, with the request reaching Envoy and rejected there: Cause 1.

2. For `504`, count the lines per data-plane Pod and read their flags and durations:

   ```bash
   for p in $(kubectl get pods -n <data-plane-namespace> -l gateway.envoyproxy.io/owning-gateway-name=<gateway-name> -o name); do
     echo "== $p"; kubectl logs -n <data-plane-namespace> "$p" -c envoy --since=1h | grep -c '"response_code":504'
   done
   kubectl logs -n <data-plane-namespace> <envoy-pod> -c envoy --since=1h | grep '"response_code":504' | tail -5
   ```

   `UT` and a duration at the route timeout: Cause 3 (or Cause 2 at the 15-second default). If the access log is plain text, grep for ` 504 ` and `UT` instead. If one replica returns far more `504`s than the others, capture packets on its node before changing timeouts. Look a few `504` request IDs up in the application log; found IDs reached the backend.

3. For requests of about 16 KB with no log line, find where they stop. Start the capture on the node first, then send a small and a 17 KB request from the external client:

   ```bash
   tcpdump -i any -nn -s 0 'tcp port <node-port>' -w /tmp/large-body.pcap
   head -c 17000 /dev/zero | tr '\0' 'a' > /tmp/body-17k.txt
   curl -sv --max-time 20 -X POST --data-binary @/tmp/body-17k.txt "http://192.0.2.30:<node-port>/<path>"
   ```

   The small request appears in the capture and the 17 KB one is missing or truncated, also when the workload is reached directly on the node: Cause 4.
