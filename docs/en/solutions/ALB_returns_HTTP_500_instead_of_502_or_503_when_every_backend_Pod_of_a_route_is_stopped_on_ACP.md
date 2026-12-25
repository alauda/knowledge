---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.2.x
---

# ALB returns HTTP 500 instead of 502 or 503 when every backend Pod of a route is stopped on ACP

## Issue

An application is published through an Alauda Load Balancer (ALB) rule or Ingress. When every Pod behind the route is stopped (for example the Deployment is scaled to 0), requests to the route return HTTP `500`. On an ACP 3.18 platform the same situation returned `502` or `503`, and after an upgrade to ACP 4.2 it returns `500`. Envoy Gateway is not involved; only the ALB serves the route. The application team asks which status code the ALB returns in which situation, and whether the `500` comes from their application.

The response carries the ALB's own error headers, for example:

```text
HTTP/1.1 500 Internal Server Error
X-ALB-ERR-REASON: InvalidBalancer : no balancer found for <alb>-<port>-<rule-id>
```

and the error page body contains `X-Error: 500`.

## Root Cause

### Cause 1: the Service behind the rule has no endpoints, so the ALB has no balancer for it

When the ALB itself produces an error, it says why in the `X-ALB-ERR-REASON` response header. The product documentation defines these reasons:

| `X-ALB-ERR-REASON` | Meaning |
|---|---|
| `InvalidBalancer : no balancer found for <name>` | No endpoint was found for the Service of the matched rule. |
| `BackendError : read <n> byte data from backend` | The backend answered; the status code comes from the backend, not from the ALB. |
| `InvalidUpstream : no rule match` | The request matched no rule; the ALB returns `404`. |

When every Pod of the Service is stopped, the Service has no endpoints. The request still matches the rule, but the ALB has no backend to balance to and answers `500` with `InvalidBalancer : no balancer found for ...`. The ALB `nginx` log shows the same reason for each request:

```text
[lua] balance.lua:126: balance(): no balancer found for <alb>-<port>-<rule-id> while connecting to upstream
[lua] error.lua:29: exit_with_code(): InvalidBalancer : no balancer found for <alb>-<port>-<rule-id>
```

So on ACP 4.2 a `500` with `InvalidBalancer` is the expected answer for a route whose backend is entirely down. It is not an application error and not an ALB fault. The `502` or `503` returned for the same situation on 3.18 is not the behavior of the 4.2 ALB; clients or monitors that treat only `502`/`503` as "backend unavailable" need to also handle this `500`, or read the `X-ALB-ERR-REASON` header.

Other status codes, for comparison:

- `502`: the ALB matched a backend address but the connection to it failed (for example refused or reset).
- `504`: the ALB timed out waiting for the backend; the response carries `X-Error: 504` and `Via: alb`. See [Finding which hop cuts a request through ALB on ACP](Finding_which_hop_cuts_a_request_through_ALB_on_ACP_truncated_large_responses_60_second_cuts_504_and_SSE_bursts.md).
- `404` with `InvalidUpstream : no rule match`: no rule matched the host or path.
- `503`: not what the ALB returns for a route without endpoints. A `503` without `X-ALB-ERR-REASON` comes from the backend or from another proxy layer in front of or behind the ALB.
- Any status with `BackendError` in `X-ALB-ERR-REASON`, or without the header at all: produced by the backend and passed through.

## Resolution

### Cause 1: the Service behind the rule has no endpoints, so the ALB has no balancer for it

1. Confirm that the `500` is the ALB's own answer and that the reason is `InvalidBalancer` (Diagnostic Steps 1).

2. Confirm that the Service of the rule has no ready endpoints:

   ```bash
   kubectl get endpoints <service> -n <namespace>
   kubectl get pods -n <namespace> -l <service-selector> -o wide
   ```

   `ENDPOINTS` shows `<none>` when no Pod is ready.

3. Restore the backend: start the workload again (for example `kubectl scale deploy/<name> -n <namespace> --replicas=<n>`) or fix the Pods that are not ready. When at least one Pod is ready and listed in the endpoints, the route answers with the application's own responses again.

4. If the backend is stopped on purpose, adjust the client side instead: treat `500` with `X-ALB-ERR-REASON: InvalidBalancer` as "service unavailable" in health checks, alert rules, and client retry logic.

5. If a stale rule points at a Service that will not come back, and the `500` on that rule is unwanted, remove the rule.

   > **Warning:** Deleting the rule removes that host or path from the ALB for every client. Precondition: only when `kubectl get endpoints` for its Service is empty, the `nginx` log names this rule in `no balancer found for ...`, and the owner confirms the rule is no longer needed. Save it first; rollback is `kubectl apply -f` of the saved YAML.

   ```bash
   kubectl -n cpaas-system get rule <rule-name> -o yaml > /tmp/<rule-name>.yaml
   kubectl -n cpaas-system delete rule <rule-name>
   ```

## Diagnostic Steps

1. Send the request and read the status, `X-ALB-ERR-REASON` and the body:

   ```bash
   curl -sk -D - -o /tmp/body.txt -H 'Host: <host>' https://<alb-address>:<port>/<path>
   grep -i 'x-error' /tmp/body.txt
   ```

   Expected for this article: status `500`, `X-ALB-ERR-REASON: InvalidBalancer : no balancer found for ...`, and `X-Error: 500` in the body. `InvalidUpstream : no rule match` with `404` is a rule-matching problem. `BackendError` or no `X-ALB-ERR-REASON` header means the backend produced the status.

2. Find the rule the ALB cannot forward and its Service:

   ```bash
   kubectl -n cpaas-system logs <alb-pod> -c nginx --since=10m | grep -oE 'no balancer found for [^ ]+' | sort | uniq -c
   kubectl get rules -n cpaas-system -o custom-columns=RULE:.metadata.name,SVC:.spec.serviceGroup.services[0].name,NS:.spec.serviceGroup.services[0].namespace | grep <alb-name>-<port>
   ```

   Expected: the rule name from the log maps to the Service whose Pods are stopped.

3. Check the endpoints of that Service:

   ```bash
   kubectl get endpoints <service> -n <namespace>
   ```

   Expected for this article: no addresses. If the Service has ready endpoints and the client still gets `502`, the ALB reached an address but the connection failed; check the Pod's listening port and the Service `targetPort`.
