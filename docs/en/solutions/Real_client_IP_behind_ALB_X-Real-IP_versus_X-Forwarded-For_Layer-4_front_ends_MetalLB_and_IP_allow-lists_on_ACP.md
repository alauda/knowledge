---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.18"
  - "4.1"
  - "4.2"
  - "4.3"
---

# Real client IP behind ALB: X-Real-IP versus X-Forwarded-For, Layer-4 front ends, MetalLB and IP allow-lists on ACP

Related articles: [External load balancer in front of ALB: stalls, pool members, client IP, health checks and 503 on ACP](External_load_balancer_in_front_of_ALB_stalls_pool_members_client_IP_health_checks_and_503_on_ACP.md).

## Issue

- An nginx application behind the platform load balancer (ALB) cannot get the real source IP of its users, and the ALB log does not show it either, although `http_x_forwarded_for` is in the ALB configuration.
- After migrating from a cluster with open-source ingress-nginx to ACP with ALB, `X-Real-IP` at the backend no longer holds the client address.
- Someone asks whether the platform keeps load balancer forwarding logs; once found, they show no client source IP.
- A team wants to restrict an Ingress to listed client IPs with `whitelist-source-range`, `use-forwarded-headers` or `enable-real-ip`, while an upstream load balancer hides the client address; or asks how to configure a load balancer allow-list.

The ALB forwarding log is the `nginx` container log of the ALB Pod. It records the client request source, the backend the request went to (`$upstream_addr`, the Pod IP), the status, the latency and the user agent, and it is also visible in the platform UI. Which client address the ALB sees depends on every hop in front of it.

## Root Cause

### Cause 1: X-Real-IP holds the front proxy's address, not the client's

ALB passes the address information through instead of parsing out a real client IP. With one Layer-7 proxy in front, the ALB `http_server` configuration sets:

- `X-Real-IP`: the IP of the proxy directly connected to the ALB;
- `X-Forwarded-For`: the full chain, client IP first, then each proxy;
- `X-Original-Forwarded-For`: the `X-Forwarded-For` as received, so the original value survives several proxy layers.

Open-source ingress-nginx configured for the same chain put the client into `X-Real-IP`, so an application that reads only `X-Real-IP` changes behavior after the migration.

### Cause 2: a Layer-4 front end with source address translation hides the client

The ALB access log shows `"-"` in the `X-Forwarded-For` field and the same internal upstream address as the client for every request, and the application sees a Pod-network address. An F5 forwards to the ALB VIP at Layer 4 with source address translation: Layer-4 forwarding carries no request headers, and the translation replaces the client address, so neither the ALB nor the backend can see the client. Logging `http_x_forwarded_for` does not help. ALB does not support Proxy Protocol; ingress-nginx on ACP 4.x does.

### Cause 3: the ALB is exposed by a MetalLB Service with externalTrafficPolicy Cluster

With `externalTrafficPolicy: Cluster` on the ALB's LoadBalancer Service, the node that receives a packet can source-NAT it before it reaches the ALB Pod, so the ALB records a node address.

### Cause 4: the nginx allow-list annotations are not applied by ALB

On ACP 3.18.2, ALB does not apply the annotations `use-forwarded-headers`, `enable-real-ip` or `whitelist-source-range`. The load balancer's own allow-list is a rule of type `IP`. ALB has no allow-list for a single Ingress rule, and the container platform security rules have none either. Behind an upstream load balancer the client address is only in `X-Forwarded-For`, so a NetworkPolicy on the Pod cannot filter by client IP. A ModSecurity rule set on the Ingress that reads `X-Forwarded-For` works on 3.18.2.

## Resolution

### Cause 1: X-Real-IP holds the front proxy's address, not the client's

Either have the application take the client from the first `X-Forwarded-For` entry, or make the ALB derive `X-Real-IP` from it. For the latter, add a map to the `http` section of the ALB configuration through the overwrite ConfigMap (see [ALB nginx settings are reverted after a restart or upgrade: change them through the overwrite ConfigMap on ACP](ALB_nginx_settings_are_reverted_after_a_restart_or_upgrade_change_them_through_the_overwrite_ConfigMap_on_ACP.md)):

```nginx
map $http_x_forwarded_for $real_client_ip {
    "~^(?P<ip>[^,]+)" $ip;
    default $remote_addr;
}
```

Then change the existing `proxy_set_header X-Real-IP ...;` line in the `http_server` section to the line below. Editing the line in place avoids a second definition of the same header.

```nginx
proxy_set_header X-Real-IP $real_client_ip;
```

> **Warning:** `X-Forwarded-For` is supplied by clients, so trusting its first entry lets any client claim any address unless the front proxy sets or sanitizes the header. A mistake in the map stops the reload for every listener of this ALB. Back up the overwrite ConfigMap; roll back by restoring the previous line and triggering the `alb2` update.

### Cause 2: a Layer-4 front end with source address translation hides the client

Change the front end, one of:

- pass the source address through without translation, so that the ALB sees the client directly;
- move the F5 to Layer 7 and have it insert `X-Forwarded-For`, then read it as in Cause 1;
- if Proxy Protocol is required, serve the entry with ingress-nginx on 4.x instead of ALB.

To find which Pod served a given client when the log has the client address, search both ALB Pods and map `$upstream_addr` to a Pod:

```bash
kubectl -n cpaas-system logs <alb-pod> -c nginx --since=24h | grep '<client-ip>'
kubectl get pod -A -o wide | grep '<upstream-pod-ip>'
```

### Cause 3: the ALB is exposed by a MetalLB Service with externalTrafficPolicy Cluster

Change `externalTrafficPolicy` of the ALB's LoadBalancer Service to `Local`; the client source IP then appears in the ALB log. With `Local`, only nodes that run an ALB Pod can deliver the VIP.

> **Warning:** If the node that announces the VIP has no Ready ALB Pod, `Local` makes the VIP unreachable. Make sure every announcing node runs one. Roll back by setting the field back to `Cluster`.

```bash
kubectl -n cpaas-system get svc | grep <alb-name>
kubectl -n cpaas-system patch svc <alb-lb-service> --type merge -p '{"spec":{"externalTrafficPolicy":"Local"}}'
```

### Cause 4: the nginx allow-list annotations are not applied by ALB

Use a load balancer rule: in the load balancer's **Rules** section add a rule, set **Type** to `IP`, and under **Parameters** use `Equal` to add the allowed addresses one by one. Behind an upstream load balancer, test from an allowed and a denied address before relying on it, and check the rule order when the `IP` rule sits next to rules synced from Ingress objects.

When the client is visible only in `X-Forwarded-For`, a ModSecurity rule set on the Ingress can take the client from the first address, fall back to `REMOTE_ADDR`, and deny protected paths for addresses outside the list:

```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/enable-modsecurity: "true"
    nginx.ingress.kubernetes.io/modsecurity-snippet: |
      SecRuleEngine On
      SecRule REQUEST_HEADERS:X-Forwarded-For "@rx ^\s*([^,\s]+)" "id:1,phase:1,t:none,pass,log,capture,setvar:tx.real_ip=%{TX.1}"
      SecRule &REQUEST_HEADERS:X-Forwarded-For "@eq 0" "id:2,phase:1,t:none,pass,setvar:tx.real_ip=%{REMOTE_ADDR}"
      SecRule REQUEST_URI "@beginsWith /console-platform" "id:100001,phase:1,chain,deny,log"
        SecRule TX:real_ip "!@ipMatch 192.0.2.0/24,198.51.100.10" "t:none"
```

Replace the path prefix and the address list; add one chained pair with a new `id` per protected prefix.

> **Warning:** With `SecRuleEngine On`, a wrong rule can deny every request to the Ingress, and `X-Forwarded-For` must come from an upstream device you trust. Test from an allowed and a denied address before production. Roll back by removing the two annotations.

## Diagnostic Steps

1. Read the ALB access log while sending a request from a known client:

   ```bash
   kubectl -n cpaas-system get pods -o wide | grep <alb-name>
   kubectl -n cpaas-system logs <alb-pod> -c nginx --since=5m | tail -n 20
   ```

2. If the logged source is a node IP, check the Service policy (Cause 3):

   ```bash
   kubectl -n cpaas-system get svc <alb-lb-service> -o jsonpath='{.spec.type} {.spec.externalTrafficPolicy}{"\n"}'
   ```

3. If it is the F5 or proxy address, find out whether that hop is Layer 4 or Layer 7. `"-"` in the `X-Forwarded-For` field means no hop added the header (Cause 2). Lines such as `balancer.lua:126: balance(): no balancer found for <alb>-<port>-tcp` or `upstream sent duplicate header line: "Expires: 0"` are unrelated to the client address.

4. To see what the backend receives, put a Pod that echoes request headers behind the ALB and compare the three headers (Cause 1):

   ```bash
   curl -sS -H 'Host: echo.example.com' http://192.0.2.10/ | grep -i -E 'x-real-ip|x-forwarded-for|x-original-forwarded-for'
   ```

5. For allow-lists, list the Ingress annotations and the native rules of the port (Cause 4):

   ```bash
   kubectl -n <namespace> get ingress <ingress> -o jsonpath='{.metadata.annotations}{"\n"}'
   kubectl -n cpaas-system get rules -l alb2.cpaas.io/frontend=<alb-name>-<port> --show-labels
   ```
