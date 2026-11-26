---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.12"
  - "3.16"
  - "4.0"
  - "4.1"
  - "4.2"
  - "4.3"
---

# ALB HTTPS serves no certificate, an old port default certificate, or returns TLS alert 80 on ACP

Related articles: [Old business TLS certificate still served after an Ingress, ALB rule, or upstream load balancer update on ACP](Old_business_TLS_certificate_still_served_after_an_Ingress_ALB_rule_or_upstream_load_balancer_update_on_ACP.md), [HTTPS to a published service fails with plain HTTP sent to HTTPS port, ERR_SSL_PROTOCOL_ERROR, or TLS alert 80 on ACP](HTTPS_to_a_published_service_fails_with_plain_HTTP_sent_to_HTTPS_port_ERR_SSL_PROTOCOL_ERROR_or_TLS_alert_80_on_ACP.md).

## Issue

HTTPS to a business service published through the platform load balancer (ALB) fails:

- The browser reports `ERR_SSL_PROTOCOL_ERROR`, or `openssl s_client` shows that the server sent no certificate. A certificate was created in the project, but the port still serves none.
- A running ALB starts answering `tlsv1 alert internal error` / `SSL alert number 80` for one SNI name on every replica.
- A certificate was renewed and the platform reports success, but browsers still show the old expiry date.
- `ERR_SSL_PROTOCOL_ERROR` on an HTTPS port, and the domain cannot be typed into the rule form when binding a certificate.

This article is about business services published through an ALB. The certificate of the ACP console itself is not an ALB listener; see [Replace the platform access certificate in dex.tls on ACP](Replace_the_platform_access_certificate_in_dex.tls_on_ACP.md).

## Root Cause

### Cause 1: no certificate is bound to the HTTPS port or rule

The HTTPS frontend or rule has no certificate bound, so `openssl s_client` completes enough of the handshake to show that the server sent none. Creating or recreating a certificate Secret without attaching it to this port leaves the same symptom. The object to attach is a Secret; a ConfigMap that holds the same PEM is not referenced by the frontend. Attaching a certificate does not turn a port that was created as HTTP into HTTPS.

### Cause 2: TLS alert 80 with cert_tool.lua: no cert found while the certificate is in the policy

Clients see `SSL alert number 80` on every replica, and `nginx` logs `cert_tool.lua: no cert found for <host>/<port>` and `SSL_do_handshake() failed` with `cert cb error`, where `<port>` is the frontend port. `policy_fetch.lua` can also log `empty policy` or `invalid policy data` while `/etc/alb2/nginx/policy.new` is being rewritten, because the file is truncated and rewritten in place and a reader can see 0 bytes or partial JSON. When the write finishes, the file can already contain the certificate. The lasting failure is the runtime certificate cache of the replicas; a rolling restart rebuilds it. The non-atomic write explains the brief `empty policy` lines; it was not shown to cause the lasting outage.

### Cause 3: the old certificate is still served after renewal

The domain under Network Management shows the new certificate and validity, but clients receive the old one. Which hop presents it decides the fix:

- The default certificate of the ALB HTTPS port still references the old certificate (the load balancer port page flags it `证书不在有效期内`, "certificate not within its validity period"), so names that fall through to the port default keep getting it.
- A device in front of the ALB terminates TLS with its own copy of the certificate, so clients never see the ALB certificate.

An ALB rule certificate left on the old Secret, or an Ingress Secret left unchanged, is covered by the "Old business TLS certificate" article in the Related articles.

### Cause 4: the domain is not registered, so the rule that binds its certificate cannot be created

`ERR_SSL_PROTOCOL_ERROR` appears whether the domain resolves to the ALB nodes or to an F5 in front of them. The `nginx` log says no certificate is bound for the requested domain on the listening port, and the port has no rule that binds the domain to a certificate. Adding that rule fails because the domain field does not accept the name: the domain is not registered under Platform Management > Network Management > Domain Names. An external nginx in front of an Ingress fails the same way when the ALB has no certificate configured for `443`.

## Resolution

### Cause 1: no certificate is bound to the HTTPS port or rule

Bind the certificate (the Secret created for this listener) to the ALB port or rule that terminates TLS, then request the name again with SNI. On the Ingress path, the annotation form is:

```yaml
metadata:
  annotations:
    alb.networking.cpaas.io/tls: app.example.com=<namespace>/<tls-secret>
```

The Secret must hold a PEM certificate and key that the ALB can parse. If `openssl s_client` still shows no certificate, the object you edited is not the one serving `443`; list the frontends and rules that must reference the Secret:

```bash
kubectl get frontends.crd.alauda.io -n cpaas-system | grep <alb-name>
kubectl -n cpaas-system get rules | grep <alb-name>-00443
```

Updating `tls.crt` and `tls.key` changes the leaf only in the Secret that the frontend or rule already references. Roll back by restoring the previous frontend or Ingress YAML.

### Cause 2: TLS alert 80 with cert_tool.lua: no cert found while the certificate is in the policy

Confirm that the Secret is referenced (Cause 1) and that the certificate is in the policy (Diagnostic Steps). Then roll the ALB Deployment that logs the line (for example `global-alb2` or `common-lb` in `cpaas-system`) so that each replica rebuilds its certificate cache. Do not restart ingress-nginx for this signature, do not delete the `alb2` object, and do not edit `policy.new` by hand.

> **Warning:** A rolling restart drops the connections handled by each replica while it is recreated; in-flight HTTPS calls fail and must be retried. With only one ready replica the ALB is unavailable during the restart, so use a maintenance window. There is no configuration to roll back; the restart is the change.

```bash
kubectl -n cpaas-system rollout restart deploy/<alb-deploy>
kubectl -n cpaas-system rollout status deploy/<alb-deploy>
```

Check every replica until each returns the expected certificate. If a new replica logs `no cert found` again at once, the binding is missing and a restart does not help. An expired leaf needs a certificate replacement, not this restart.

### Cause 3: the old certificate is still served after renewal

Compare the certificate seen through the public name with the one the ALB returns directly (Diagnostic Steps).

- If the ALB itself returns the old certificate for a name that falls through to the port default, update the default certificate on the ALB HTTPS port (Load Balancer > the port > update default certificate) to the renewed one.
- If the ALB returns the new certificate and the public name shows the old one, the device in front presents its own. Update the certificate on that device if it should stay the TLS terminator, or remove its certificate and pass TCP through to ALB port `443` if only the ALB certificate should be presented. Do not forward decrypted HTTP to the ALB HTTPS port.
- If an ALB rule or an Ingress Secret is still on the old certificate, follow the "Old business TLS certificate" article.

### Cause 4: the domain is not registered, so the rule that binds its certificate cannot be created

1. Register the domain under Platform Management > Network Management > Domain Names (a platform administrator task).
2. Create the certificate in the cluster and assign it to the project that owns the load balancer.
3. On the HTTPS port of the load balancer, add (or copy from an existing rule) a rule that binds the domain to the certificate and forwards to the backend Service: protocol HTTPS, balancing algorithm RR, the backend Service and port as the internal route group, rule type domain name, and the certificate selected for that domain.

If the ALB log does not say that the certificate is missing and the Service HTTPS port targets a container port that speaks plain HTTP, fix that `targetPort` instead; see the "HTTPS to a published service" article in the Related articles.

## Diagnostic Steps

1. Check what the ALB presents:

   ```bash
   openssl s_client -connect 192.0.2.10:443 -servername app.example.com </dev/null
   ```

   No certificate block: Cause 1 or Cause 4. `alert number 80`: Cause 2.

2. During alert 80, on each ALB Pod:

   ```bash
   kubectl -n cpaas-system logs <alb-pod> -c nginx --tail=200 | grep -E 'cert_tool|alert|policy_fetch|empty policy'
   kubectl -n cpaas-system exec <alb-pod> -c nginx -- sh -c 'ls -l /etc/alb2/nginx/policy.new; wc -c /etc/alb2/nginx/policy.new'
   kubectl -n cpaas-system cp <alb-pod>:/etc/alb2/nginx/policy.new /tmp/policy.new -c nginx
   jq '.certificate_map | length' /tmp/policy.new
   ```

   A 0-byte file is the in-place rewrite caught mid-write. If `jq` fails, wait and copy again; one empty read is not a deleted certificate.

3. For an old certificate after renewal, compare expiry and issuer through the public name and directly against the ALB address:

   ```bash
   openssl s_client -connect app.example.com:443 -servername app.example.com </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -enddate
   openssl s_client -connect 192.0.2.10:443 -servername app.example.com </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -enddate
   ```

   The same old `enddate` from both: the ALB presents it (port default or rule). New from the ALB and old from the public name: a device in front presents its own.

4. For a missing domain binding:

   ```bash
   kubectl -n cpaas-system logs <alb-pod> -c nginx --since=10m | grep -i cert | tail
   ```

   A line saying that no certificate is bound for the domain on the port, and no domain rule with a certificate in the port's rule list: Cause 4.

- `400` with `The plain HTTP request was sent to HTTPS port`, or `ERR_SSL_PROTOCOL_ERROR` because a Service targets a plain-HTTP container port: see the "HTTPS to a published service" article.
