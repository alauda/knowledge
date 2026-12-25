---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# HTTP/2 access errors when one ALB hostname uses multiple certificates on ACP

## Issue

A client reports an HTTP/2 access error for an HTTPS hostname published through ALB. Restarting ALB restores access temporarily. Inspection shows that the same hostname is configured with two different TLS certificates.

## Root Cause

### Cause 1: the same hostname has conflicting certificate bindings

More than one Ingress or ALB Rule publishes the same hostname, and those objects select different certificates. The TLS configuration for that hostname is therefore inconsistent. Rebuilding the ALB configuration by restarting ALB can clear the immediate error, but it does not remove the conflicting certificate bindings.

## Resolution

### Cause 1: the same hostname has conflicting certificate bindings

1. List every Ingress that publishes the hostname and record its TLS Secret:

   ```bash
   kubectl get ingress -A -o jsonpath='{range .items[*]}{.metadata.namespace}{"/"}{.metadata.name}{" hosts="}{.spec.rules[*].host}{" tls="}{.spec.tls[*].secretName}{"\n"}{end}' \
     | grep '<business-host>'
   ```

2. List ALB Rules and inspect every Rule that publishes the same hostname:

   ```bash
   kubectl get rule.crd.alauda.io -A
   kubectl get rule.crd.alauda.io -n <namespace> <rule-name> -o yaml
   ```

   Compare `spec.certificate_name` on the matching Rules with `spec.tls[].secretName` on the matching Ingresses.

3. Back up the affected objects. Change all entries for the hostname to reference the same intended certificate. Preserve the existing routing fields.

   > **Warning:** Changing a live hostname's certificate can briefly interrupt new TLS handshakes and presents the selected certificate to every client of that hostname. Do this only when two different certificate bindings for the same hostname are confirmed and the intended certificate is known. Rollback: apply the saved object manifests.

   ```bash
   kubectl get ingress -n <namespace> <ingress-name> -o yaml > /tmp/<ingress-name>.yaml
   kubectl get rule.crd.alauda.io -n <namespace> <rule-name> -o yaml > /tmp/<rule-name>.yaml
   kubectl edit ingress -n <namespace> <ingress-name>
   kubectl edit rule.crd.alauda.io -n <namespace> <rule-name>
   ```

   For an Ingress, set `spec.tls[].secretName` to the chosen TLS Secret. For an ALB Rule, set `spec.certificate_name` to the corresponding certificate. Repeat for every object that publishes `<business-host>`.

4. Wait for ALB to reconcile and test again. If access must be restored before the conflicting bindings can be corrected, an ALB restart is only a temporary recovery:

   > **Warning:** Restarting ALB can interrupt active connections and new requests while its Pods are replaced. Use it only when the hostname has the confirmed conflicting-certificate signature and an immediate temporary recovery is required. The workload controller recreates the Pods; there is no configuration rollback because the restart does not change the bindings.

   ```bash
   kubectl get deployment -n cpaas-system | grep -i alb
   kubectl rollout restart deployment -n cpaas-system <alb-deployment>
   kubectl rollout status deployment -n cpaas-system <alb-deployment>
   ```

## Diagnostic Steps

1. Confirm that the problem is limited to HTTP/2 and record the certificate currently served:

   ```bash
   curl -kv --http2 --resolve <business-host>:443:<alb-address> https://<business-host>/
   openssl s_client -connect <alb-address>:443 -servername <business-host> </dev/null 2>/dev/null \
     | openssl x509 -noout -fingerprint -sha256 -dates -subject
   ```

   The `curl` request reproduces the access error, while the OpenSSL command prints the certificate fingerprint selected for the hostname.

2. Run the Ingress and Rule listing commands from the Resolution. This cause is confirmed only when the same hostname appears in multiple bindings that select different certificates.

3. After correction, all matching objects reference one intended certificate. Repeat the OpenSSL command; it should consistently return that certificate's fingerprint, and the HTTP/2 request should succeed without restarting ALB again.
