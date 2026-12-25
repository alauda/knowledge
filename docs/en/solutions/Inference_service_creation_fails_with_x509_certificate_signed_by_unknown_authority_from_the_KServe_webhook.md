---
kind:
  - Troubleshooting
products:
  - Alauda AI
ProductsVersion:
  - 4.0.x
---

# Inference service creation fails with x509 certificate signed by unknown authority from the KServe webhook

## Issue

Creating an inference service in the Alauda AI console (or applying an `InferenceService` with `kubectl`) fails with HTTP 500, reason `InternalError`, and a message like:

```text
Internal error occurred: failed calling webhook "inferenceservice.kserve-webhook-server.validator": failed to call webhook: Post "https://kserve-webhook-server-service.kserve.svc:443/validate-serving-kserve-io-v1beta1-inferenceservice?timeout=10s": tls: failed to verify certificate: x509: certificate signed by unknown authority
```

At the same time:

- The log of `kserve-controller-manager` in namespace `kserve` repeats TLS handshake errors from cluster node addresses:

  ```text
  http: TLS handshake error from <node-ip>:<port>: remote error: tls: bad certificate
  ```

- The webhook configurations look correct: every `*.serving.kserve.io` validating webhook and the `inferenceservice.serving.kserve.io` mutating webhook (`defaulter` and `pod-mutator`) carry a `caBundle`, its fingerprint equals the `ca.crt` of Secret `kserve-webhook-server-cert`, and that certificate is not expired.
- The certificate in `kserve-webhook-server-cert` was issued recently (its `notBefore` is a few days old; it is valid for about 90 days and is re-issued periodically), while the `kserve-controller-manager` Pods have been running since long before that `notBefore`.

## Root Cause

The KServe admission webhooks are served by `kserve-controller-manager`. Its serving certificate is the self-signed certificate in Secret `kserve-webhook-server-cert` in `kserve`, mounted into the Pods at `/tmp/k8s-webhook-server/serving-certs`, and the same certificate is written into the `caBundle` of the KServe webhook configurations. The certificate is valid for about 90 days and is re-issued periodically; each re-issue changes both the Secret and the `caBundle`.

The kube-apiserver verifies the certificate presented by the webhook server against the `caBundle`. `certificate signed by unknown authority` means the certificate the running webhook server presents is not the one the `caBundle` trusts. The controller's `remote error: tls: bad certificate` is the other side of the same handshake: the API server rejected the certificate it was given. When the Secret and the `caBundle` agree and are valid, but the controller Pods started before the current certificate was issued, the running webhook server is still not presenting the current certificate. Every create or update of an `InferenceService` is then rejected by the webhook call.

Re-issuing the Secret and restarting the KServe Deployments, so that the webhook server starts with the current certificate, restores webhook calls.

A certificate whose validity has not started yet, or has ended, produces a different message: `x509: certificate has expired or is not yet valid`. That is not this problem.

## Resolution

Run the commands on a control-plane node of the cluster where Alauda AI runs, or with a kubeconfig for that cluster.

1. Confirm the signature with Diagnostic Steps 1 to 4: the webhook error above, `tls: bad certificate` in the controller log, `caBundle` equal to the Secret's `ca.crt`, and controller Pods older than the certificate's `notBefore`.

2. Back up the Secret and confirm that it is managed by cert-manager, so that it is re-created after deletion:

   ```bash
   kubectl -n kserve get secret kserve-webhook-server-cert -o yaml > kserve-webhook-server-cert.backup.yaml
   kubectl -n kserve get secret kserve-webhook-server-cert -o jsonpath='{.metadata.annotations}{"\n"}'
   kubectl -n kserve get certificates.cert-manager.io
   ```

   The annotations normally contain `cert-manager.io/certificate-name`, and a `Certificate` whose secret is `kserve-webhook-server-cert` is listed. If neither is present, do not delete the Secret; go directly to step 4.

3. Delete the Secret so that cert-manager issues a new certificate, then wait until it exists again and check its dates.

   > **Warning:** Until the new Secret is written and the webhook configurations are updated, creating or updating inference services keeps failing. Precondition: only when the signature in step 1 is confirmed and step 2 shows the Secret is managed by cert-manager. Rollback: if the Secret is not re-created within a few minutes, remove `metadata.resourceVersion`, `metadata.uid` and `metadata.creationTimestamp` from `kserve-webhook-server-cert.backup.yaml` and run `kubectl apply -f kserve-webhook-server-cert.backup.yaml`.

   ```bash
   kubectl -n kserve delete secret kserve-webhook-server-cert
   kubectl -n kserve get secret kserve-webhook-server-cert -w
   kubectl -n kserve get secret kserve-webhook-server-cert -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -noout -dates
   ```

   `notBefore` is now the time of the deletion and `notAfter` about 90 days later.

4. Restart the Deployments in `kserve` so that the webhook server loads the current certificate.

   > **Warning:** While `kserve-controller-manager` restarts, the KServe webhooks do not answer: creating or updating inference services fails, and Pods of inference services that are being created at that moment can be rejected by the `pod-mutator` webhook. Precondition: only when the signature in step 1 is confirmed. Rollback: none needed; the Deployments recreate the Pods from the same specification.

   ```bash
   kubectl -n kserve get deploy
   kubectl -n kserve rollout restart deploy
   kubectl -n kserve rollout status deploy kserve-controller-manager
   ```

5. Confirm that the `caBundle` matches the Secret again (Diagnostic Step 3), then create the inference service again in the console. It is admitted, and the controller log no longer shows new `tls: bad certificate` lines.

## Diagnostic Steps

1. Read the controller log. `remote error: tls: bad certificate` from the node addresses, at the times creation failed, belongs to this problem:

   ```bash
   kubectl -n kserve logs deploy/kserve-controller-manager --tail=200 | grep -iE 'x509|certificate|tls'
   ```

2. Read the dates of the serving certificate. Expected: `subject` and `issuer` are both `CN=kserve-webhook-server-service.kserve.svc`, `notAfter` is in the future, and `notBefore` is recent:

   ```bash
   kubectl -n kserve get secret kserve-webhook-server-cert -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -noout -subject -issuer -dates
   ```

   If `notAfter` is in the past, or the error text is `certificate has expired or is not yet valid`, this article does not apply.

3. Compare the webhook `caBundle` with the Secret's `ca.crt`. Expected for this problem: the same SHA1 fingerprint on every line:

   ```bash
   kubectl -n kserve get secret kserve-webhook-server-cert -o jsonpath='{.data.ca\.crt}' | base64 -d | openssl x509 -noout -fingerprint
   kubectl get validatingwebhookconfiguration inferenceservice.serving.kserve.io -o jsonpath='{.webhooks[0].clientConfig.caBundle}' | base64 -d | openssl x509 -noout -fingerprint
   kubectl get mutatingwebhookconfiguration inferenceservice.serving.kserve.io -o jsonpath='{range .webhooks[*]}{.name}{" "}{.clientConfig.caBundle}{"\n"}{end}' \
     | while read n b; do echo -n "$n "; echo "$b" | base64 -d | openssl x509 -noout -fingerprint; done
   ```

   `caBundle` is a single long line; `grep caBundle` on a multi-line YAML dump can miss it, so use `jsonpath` as above. An empty `caBundle`, or a fingerprint that differs from the Secret, is a different fault: the webhook configuration was not updated with the current certificate.

4. Compare the Pod start times with the certificate's `notBefore` from step 2. Pods that started before `notBefore` match this problem:

   ```bash
   kubectl -n kserve get pod -o custom-columns=NAME:.metadata.name,READY:.status.containerStatuses[*].ready,RESTARTS:.status.containerStatuses[*].restartCount,START:.status.startTime
   ```

   The controller image has no shell tools (`ls`, `openssl` and `python3` are not found by `kubectl exec`), so the certificate the process holds cannot be read from inside the container. Use the start time instead.

5. Confirm where the certificate is mounted:

   ```bash
   kubectl -n kserve describe pod <kserve-controller-manager-pod> | grep -A5 -E 'Mounts:|SecretName'
   ```

   Expected: `/tmp/k8s-webhook-server/serving-certs` from a volume whose `SecretName` is `kserve-webhook-server-cert`.

ConfigMap `global-ca-bundle` in `aml-platform` holds the platform CA (for example the `dex.tls` CA). It is not used by the KServe webhook and does not need to change for this problem.
