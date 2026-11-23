---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# ALB requests for other domains on the same port return 404 because a broad rule has a higher priority on ACP

## Issue

Several forwarding rules for different domains are configured on the same port of an Alauda Load Balancer (ALB). One rule has priority `1`, the others have priority `5`. Requests to the domains of the priority `5` rules return `404 Not Found`, while the domain of the priority `1` rule works. Changing the priority of one rule makes other domains break or recover.

## Root Cause

### Cause 1: a rule with an empty domain or the path / has a higher priority than the domain rules

ALB rule priority is an integer from 0 to 10, and a lower value means a higher priority. When several rules on a port match a request, the ALB uses the one with the highest priority (lowest number) and evaluates no other rule for that request.

A rule whose match condition is too broad matches requests for every domain on the port:

- its domain is empty or `*`, so it has no host condition, or
- its path condition is `/`, so every URL starts with it.

When such a rule has a higher priority than the domain-specific rules (for example `1` against `5`), every request on the port matches it first and is forwarded to its backend. The domain rules are never reached, and requests for the other domains or paths come back as `404`.

## Resolution

### Cause 1: a rule with an empty domain or the path / has a higher priority than the domain rules

1. Find the broad rule (Diagnostic Steps) and save it before changing it:

   ```bash
   kubectl -n cpaas-system get rule <broad-rule> -o yaml > /tmp/<broad-rule>.yaml
   ```

2. Choose one of the following, depending on whether the rule's backend is still in use.

   - **The backend has been decommissioned:** delete the rule.

     > **Warning:** Deleting the rule stops all traffic that only this rule was carrying. Do this only when the owner confirms that its backend is no longer used and the rule has been saved. Roll back with `kubectl apply -f /tmp/<broad-rule>.yaml`.

     ```bash
     kubectl -n cpaas-system delete rule <broad-rule>
     ```

   - **The backend is still needed:** keep the rule as a fallback by giving it a lower priority than every domain rule on the port, for example `6` when the domain rules use `5`. Better still, replace the path `/` with the URL prefix the backend really serves, so the rule no longer matches requests meant for other services.

     > **Warning:** Lowering the priority changes which rule answers on the port: requests that match a domain rule move to that rule's backend. Do this only after the rule has been saved. Roll back with `kubectl apply -f /tmp/<broad-rule>.yaml`.

     ```bash
     kubectl -n cpaas-system patch rule <broad-rule> --type=merge -p '{"spec":{"priority":6}}'
     ```

   The same change can be made on the port's rule list in the load balancer page of the console.

3. If the rule was generated from an Ingress, make the change on the Ingress instead, because a generated rule is written again from its Ingress. The Ingress rule priority is set with the annotation `alb.cpaas.io/ingress-rule-priority-<rule-index>-<path-index>`:

   ```yaml
   metadata:
     annotations:
       alb.cpaas.io/ingress-rule-priority-0-0: "6"
   ```

4. Request each domain again. Every domain should now reach its own backend, and only requests that match no domain rule fall through to the fallback rule.

As a rule for the port: give every domain rule a host condition, and keep any catch-all rule (empty domain or path `/`) at the largest priority number on the port.

## Diagnostic Steps

1. List all rules of the port with their priority, domain and URL. The frontend label is the ALB name followed by the port padded to five digits, for example `<alb-name>-00080` for port 80:

   ```bash
   kubectl -n cpaas-system get rule -l alb2.cpaas.io/frontend=<alb-name>-<5-digit-port> \
     -o custom-columns=NAME:.metadata.name,PRIORITY:.spec.priority,DOMAIN:.spec.domain,URL:.spec.url
   kubectl -n cpaas-system get rule -l alb2.cpaas.io/frontend=<alb-name>-<5-digit-port> -o yaml
   ```

   Expected for this cause: one rule with a lower priority number than the domain rules whose domain is empty or `*`, or whose URL is `/`. Check the `dslx` section in the YAML as well: a rule without a `HOST` entry there has no host condition.

2. Tell an ALB-generated 404 apart from a backend 404. Send a request for a failing domain and read the response headers:

   ```bash
   curl -sv -o /dev/null -H 'Host: <failing-domain>' http://<alb-address>:<port>/ 2>&1 | grep -iE '^< HTTP|x-alb-err-reason'
   ```

   - `X-ALB-ERR-REASON: InvalidUpstream : no rule match`: the ALB found no rule at all for the request. That is a missing rule, not this cause.
   - A `404` without that header: a rule matched and its backend answered `404`. Compare the upstream address in the ALB access log with the backend of the intended domain rule; if it belongs to the broad rule's backend, this cause is confirmed.

   ```bash
   kubectl -n cpaas-system logs <alb-pod> -c nginx --since=10m | grep '<failing-domain>' | tail -n 5
   kubectl get pod -A -o wide | grep '<upstream-pod-ip>'
   ```
