---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.12"
  - "3.18"
  - "4.0"
  - "4.1"
  - "4.2"
  - "4.3"
---

# ALB sends requests to the wrong backend: overlapping rules, wildcard domains, priority or deleted rules on ACP

Related articles: [ALB requests for other domains on the same port return 404 because a broad rule has a higher priority on ACP](ALB_requests_for_other_domains_on_the_same_port_return_404_because_a_broad_rule_has_a_higher_priority_on_ACP.md), [ALB route returns 404 because an unanchored REGEX URL match in another rule catches the path on ACP](ALB_route_returns_404_because_an_unanchored_REGEX_URL_match_in_another_rule_catches_the_path_on_ACP.md).

## Issue

The platform load balancer (ALB) answers, but the rule that matched is not the one the owner had in mind:

- A domain opens another team's application.
- A host answers over plain HTTP although only an HTTPS rule was configured for it.
- A rule for the URL prefix `/openapi` returns `404`, and access works only when the rule is set to the exact path `/openapi/<service-b>`.
- Requests to `/authserver` on an HTTPS Ingress return `404` in one environment while the same Ingress rules work in another.
- The load balancer shows no configuration for a domain, yet the ALB log shows requests for that domain proxied to a backend.
- After host (domain) matching rules were added on a public ALB port, internal clients can no longer reach the service by IP address.

The way to see all of these is the same: take the upstream address of the request from the ALB access log, map it to a Pod and Service, and list every rule on that port.

## Root Cause

### Cause 1: two rules use the same domain and the other one wins

The ALB log shows the host's requests sent to a backend that is not the intended service. Two rule entries on the load balancer use the same domain name.

### Cause 2: a wildcard domain rule on port 80 answers a host that has only an HTTPS rule

The host is published only over HTTPS on `443` (for example through `alb.networking.cpaas.io/tls: <host>=<namespace>/<tls-secret>`), with no HTTP rule. A wildcard domain rule such as `*.example.com` on port `80` of the same ALB matches the host, so HTTP to the name still answers, and the ALB log shows the request forwarded to a Pod in an unrelated namespace.

### Cause 3: the request matches another rule whose path occurs inside the URL

The rule `URL: /openapi/` forwards to `<service-a>`, and requests such as `GET /openapi/<service-b>/basedata/openapi/user/<api>` return `404` from upstream port `8080`. The upstream Pod in the ALB log belongs to `<service-b>`, which has a rule `URL: /basedata` in the same namespace. The request path contains `/basedata`, so that rule matched and `<service-b>` answered `404`; the `404` did not come from the ALB. An exact rule for `/openapi/<service-b>` worked because it then won for those requests. A URL match that is found anywhere in the path behaves like the unanchored REGEX match described in the Related articles.

### Cause 4: an extra rule for / with a higher priority takes requests meant for a regex path rule

Two environments had the same Ingress path rules on HTTPS (match type `控制器决定`, "decided by the controller"), including `/(authserver($|/).*)` to the backend Service and a catch-all to the web Service. In the failing environment all `/authserver/...` requests went to the web Pod. The ALB rule list there had an extra rule `<namespace>/<ingress>:443:10` with priority `5`, matching URL `/` on the domain and forwarding to the web Service, which matched before the `/(authserver($|/).*)` rule. ALB priority is an integer from 0 to 10, and a lower number wins.

### Cause 5: the domain's frontend was deleted and a wildcard rule from another project takes its traffic

`kubectl get rule`, `kubectl get ingress` and the `443` frontend show nothing for the domain, but the ALB policy inside the container (`/etc/alb2/nginx/policy.new`) still routes it to a Service in an unrelated project. The audit log shows that the domain's ALB rules, including the frontend (`ft`), were deleted by mistake, and a rule created in another project matched the domain through a wildcard. The deletion audit does not contain the content of the deleted objects; only the creation audit does.

### Cause 6: host matching rules on a public port leave requests by IP address without a match

The ALB was exposed directly to the public network, and a scan found that any domain name pointed at it reached the service. Host matching rules were added so that external traffic reaches the backend only through the configured domain. Requests by IP address carry no matching Host and now match no rule. Allowing both IP-based and domain-based access on the same port brings back the original exposure; the two requirements conflict.

## Resolution

### Cause 1: two rules use the same domain and the other one wins

Keep the rule that points at the intended Service and delete the other.

> **Warning:** Deleting a rule stops the traffic it carries. Confirm with the owners that the other rule is not used by another path or team, and save it first; roll back with `kubectl apply -f` of the saved YAML.

```bash
kubectl get rules -A -o yaml | grep -n -B3 -A3 '<host>'
kubectl get rule -n <namespace> <conflicting-rule> -o yaml > /tmp/<conflicting-rule>.yaml
kubectl delete rule -n <namespace> <conflicting-rule>
```

### Cause 2: a wildcard domain rule on port 80 answers a host that has only an HTTPS rule

Narrow the wildcard rule on port `80` to the names that really belong to that application, or replace it with explicit host rules. If the host should redirect to HTTPS, give it its own port `80` redirect rule, and retest that HTTP for the host no longer reaches the wildcard's backend.

> **Warning:** Narrowing a wildcard rule stops HTTP for every name it used to catch. List the names that currently reach its backend and keep explicit rules for them. Save the rule; roll back by applying it again.

### Cause 3: the request matches another rule whose path occurs inside the URL

Make the two rules unambiguous: narrow or anchor the `/basedata` rule so that it cannot match URLs under `/openapi/`, or give the intended rule the precedence that wins for those URLs. Confirm with the upstream address in the ALB log, not with the status code alone. A URL rewrite on the `/openapi` rule does not apply while the request matches the other rule.

### Cause 4: an extra rule for / with a higher priority takes requests meant for a regex path rule

After confirming with the owner that it is not needed, delete the extra rule.

> **Warning:** Deleting the rule removes the traffic only it carries. Only when the ALB log shows the requests going to the catch-all backend and the extra `/` rule is not produced by any Ingress that should exist. Save it first; roll back with `kubectl apply -f`.

```bash
kubectl -n cpaas-system get rule <extra-rule> -o yaml > /tmp/<extra-rule>.yaml
kubectl -n cpaas-system delete rule <extra-rule>
```

If the rule is generated from an Ingress, delete or fix that Ingress instead; a generated rule comes back at the next sync.

### Cause 5: the domain's frontend was deleted and a wildcard rule from another project takes its traffic

Recreate the domain's frontend and rules by hand from the creation records in the audit log; that restores the intended routing. If the wildcard rule in the other project should not catch this domain at all, narrow it as in Cause 2.

```bash
kubectl -n cpaas-system exec <alb-pod> -c nginx -- sh -c 'grep -n "<domain>" /etc/alb2/nginx/policy.new | head'
kubectl get ft -A | grep <alb-name>
```

Export the frontends and rules of every ALB regularly, because the deletion audit does not keep their content:

```bash
kubectl get ft,rule -n cpaas-system -o yaml > /root/alb-ft-rules-$(date +%F).yaml
```

### Cause 6: host matching rules on a public port leave requests by IP address without a match

Choose one access pattern for the public port. If internal callers need IP access, give them a separate entry (another ALB port or ALB, or the Service inside the cluster) instead of a catch-all rule on the public port.

## Diagnostic Steps

1. Take the upstream address of the misrouted request from the ALB log, map it to a Pod, and list the rules on the port:

   ```bash
   kubectl -n cpaas-system logs <alb-pod> -c nginx --since=10m | grep '<host-or-path>' | tail -n 5
   kubectl get pod -A -o wide | grep '<upstream-pod-ip>'
   kubectl get rules -n cpaas-system -o custom-columns=RULE:.metadata.name,PRIORITY:.spec.priority,DOMAIN:.spec.domain,URL:.spec.url,SVC:.spec.serviceGroup.services[0].name | grep <alb-name>-<port>
   ```

   If the custom columns print empty, read the fields from `kubectl get rule -n cpaas-system <rule-name> -o yaml`.

2. Check whether the policy still routes a domain that has no rule:

   ```bash
   kubectl -n cpaas-system exec <alb-pod> -c nginx -- sh -c 'grep -c "<domain>" /etc/alb2/nginx/policy.new'
   ```

3. Compare a request by IP with one that carries the domain:

   ```bash
   curl -sS -o /dev/null -w '%{http_code}\n' http://192.0.2.10:<port>/
   curl -sS -o /dev/null -w '%{http_code}\n' -H 'Host: app.example.com' http://192.0.2.10:<port>/
   ```

- Two rules with the same domain: Cause 1. A port `80` rule whose domain starts with `*.` and covers the host: Cause 2. A rule whose path occurs inside the failing URL: Cause 3. An extra `/` rule with a higher priority than the intended path rule: Cause 4. No rule and no frontend for the domain while the policy still routes it: Cause 5. Requests by IP failing only after host rules were added: Cause 6.
