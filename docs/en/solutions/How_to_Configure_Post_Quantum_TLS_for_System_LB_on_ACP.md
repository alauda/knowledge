---
kind:
  - How To
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.4.x and later
tags:
  - LB
id: KB261200042
---

# How to Configure Post-Quantum TLS for System LB on ACP

## Overview

Starting with ACP 4.4, the system LB is an ingress-nginx instance rendered by the `chart-alauda-alb2` chart (`defaultAlb: false`, `defaultIngressNginx: true`). It is not managed by an `IngressNginx` custom resource. The chart generates the controller Deployment and ConfigMap in the `cpaas-system` namespace:

- Global cluster system LB: IngressClass `global-alb2`
- Workload cluster system LB: IngressClass `cpaas-system`
- Generated resources: `cpaas-system/alauda-alb2-controller` Deployment and ConfigMap

The ingress-nginx controller shipped with ACP 4.4 and later uses OpenSSL 3.5.x. The chart does not set `ssl-ecdh-curve` or `ssl-protocols` by default, so the ingress-nginx defaults apply:

- `ssl-ecdh-curve: auto`, which includes `X25519MLKEM768` together with `X25519` and `P-256`
- `ssl-protocols: TLSv1.2 TLSv1.3`

As a result, post-quantum hybrid key exchange is enabled by default. A client that offers `X25519MLKEM768` negotiates it over TLS 1.3 without any configuration, while legacy clients continue to use classical curves and TLS 1.2. No configuration is required to enable post-quantum hybrid key exchange on the system LB.

This article describes how to change the system LB curve or TLS version policy when you need to restrict connections, for example to reject non-post-quantum clients.

:::note
This article is for the system LB ingress-nginx instance only. It does not cover user-created `IngressNginx` instances, which are configured through `IngressNginx.spec.controller.config`, or user-created ALB2 instances, which do not support post-quantum key exchange.

The post-quantum support covered by this configuration is TLS 1.3 hybrid key exchange only. Post-quantum certificate and signature algorithms, such as ML-DSA, are not part of this scope.
:::

## Prerequisites

1. ACP 4.4.x or later.
2. `kubectl` access to the `global` cluster, where `ModuleInfo` resources are stored.
3. `kubectl` access to the target cluster whose system LB you want to configure.
4. An OpenSSL 3.5 or later client for handshake verification.
5. An HTTPS hostname served by the target system LB for verification.

## Configuration Options

System LB settings are chart values. Configure them through the ALB `ModuleInfo` `spec.valuesOverride` field, under the `acp/chart-alauda-alb2` chart key. The `controller.config` map is merged into the generated `alauda-alb2-controller` ConfigMap.

| Goal | `controller.config` setting |
| --- | --- |
| Keep the default: PQC hybrid enabled and legacy clients supported | Do not configure `controller.config` |
| Explicitly pin the mixed curve list | `ssl-ecdh-curve: "X25519MLKEM768:X25519:P-256"` |
| Allow TLS 1.3 only, but keep classical curves in TLS 1.3 | `ssl-protocols: "TLSv1.3"` |
| Reject non-post-quantum clients | `ssl-ecdh-curve: "X25519MLKEM768"` (optionally add `ssl-protocols: "TLSv1.3"`) |

When `ssl-ecdh-curve` contains only `X25519MLKEM768`, clients that offer only `X25519` or `P-256` fail the handshake with TLS alert 40. TLS 1.2 clients also fail because `X25519MLKEM768` cannot be used with TLS 1.2. Setting `ssl-protocols: "TLSv1.3"` makes the TLS 1.3-only requirement explicit.

:::warning
The system LB serves platform entry points such as the Console, API, and cluster proxy. Applying a PQC-only policy can break clients that do not support `X25519MLKEM768`, including older browsers, automation tools, and internal services. Enable PQC-only only when all clients of that cluster are controlled and verified.
:::

## Procedure

### Step 1: Find the ALB ModuleInfo for the target cluster

`ModuleInfo` resources are stored on the `global` cluster and identify the target cluster through the `cpaas.io/cluster-name` label.

```bash
kubectl get moduleinfo -l cpaas.io/module-name=alb -o wide
```

Set the target cluster name. Use `global` for the global cluster system LB, or the workload cluster name for a workload cluster system LB:

```bash
export TARGET_CLUSTER="global"
kubectl get moduleinfo -l cpaas.io/module-name=alb,cpaas.io/cluster-name="${TARGET_CLUSTER}"
```

### Step 2: Update the chart values override

Edit the `ModuleInfo` resource:

```bash
kubectl edit moduleinfo <moduleinfo-name>
```

Add the `controller.config` settings under `spec.valuesOverride.acp/chart-alauda-alb2`, preserving any existing `valuesOverride` entries.

To require post-quantum-only key exchange:

```yaml
spec:
  valuesOverride:
    acp/chart-alauda-alb2:
      controller:
        config:
          ssl-protocols: "TLSv1.3"
          ssl-ecdh-curve: "X25519MLKEM768"
```

To explicitly pin the default mixed curve list instead:

```yaml
spec:
  valuesOverride:
    acp/chart-alauda-alb2:
      controller:
        config:
          ssl-ecdh-curve: "X25519MLKEM768:X25519:P-256"
```

Do not edit the generated `alauda-alb2-controller` ConfigMap directly. It is managed by the `alauda-alb2` AppRelease and will be overwritten during reconciliation.

### Step 3: Wait for reconciliation and verify the ConfigMap

Check that the `ModuleInfo` returns to `Running` with a successful check condition:

```bash
kubectl get moduleinfo <moduleinfo-name> \
  -o jsonpath='{.status.phase} {.status.conditions[?(@.type=="CheckStatus")].status}{"\n"}'
```

Expected output:

```text
Running Success
```

On the target cluster, verify that the generated ConfigMap contains the configured values:

```bash
kubectl -n cpaas-system get configmap alauda-alb2-controller \
  -o jsonpath='{.data.ssl-ecdh-curve}{"\n"}{.data.ssl-protocols}{"\n"}'
```

The ingress-nginx controller watches this ConfigMap and reloads its configuration. If the keys are empty, the defaults (`ssl-ecdh-curve: auto` and `ssl-protocols: TLSv1.2 TLSv1.3`) are in effect.

### Step 4: Verify the TLS handshake

Use an HTTPS hostname served by the target system LB. Set the system LB address, HTTPS port, and SNI hostname:

```bash
export SYSTEM_LB_HOST="<system-lb-host>"
export SYSTEM_LB_HTTPS_PORT="<https-port>"
export INGRESS_HOST="<host>"
```

Test a post-quantum-capable client:

```bash
openssl s_client \
  -connect "${SYSTEM_LB_HOST}:${SYSTEM_LB_HTTPS_PORT}" \
  -servername "${INGRESS_HOST}" \
  -tls1_3 -groups X25519MLKEM768 -brief
```

Expected result:

```text
Negotiated TLS1.3 group: X25519MLKEM768
```

Test a legacy client:

```bash
openssl s_client \
  -connect "${SYSTEM_LB_HOST}:${SYSTEM_LB_HTTPS_PORT}" \
  -servername "${INGRESS_HOST}" \
  -tls1_3 -groups X25519 -brief
```

With the default or mixed curve list, this handshake succeeds and negotiates `X25519`. With `ssl-ecdh-curve: "X25519MLKEM768"`, it fails with TLS alert 40. You can also verify that TLS 1.2 is rejected by adding `-tls1_2` to the legacy client command.

## Rollback

Edit the same `ModuleInfo` resource and remove the `controller.config.ssl-ecdh-curve` and `controller.config.ssl-protocols` entries that you added. If you pinned the mixed list, removing `ssl-ecdh-curve` returns the controller to the default `auto` value.

Wait for the `ModuleInfo` to return to `Running`, then verify on the target cluster that the ConfigMap no longer contains the restriction and that a legacy client handshake succeeds:

```bash
openssl s_client \
  -connect "${SYSTEM_LB_HOST}:${SYSTEM_LB_HTTPS_PORT}" \
  -servername "${INGRESS_HOST}" \
  -tls1_2 -groups X25519 -brief
```

## Notes

- The `spec.valuesOverride` configuration persists across ALB chart upgrades. Recheck it after an ACP upgrade if the platform default behavior changes.
- The default ACP 4.4 and later system LB already supports `X25519MLKEM768` with classical fallback; you do not need to add any configuration just to enable post-quantum hybrid key exchange.
- User-created Ingress NGINX instances use `IngressNginx.spec.controller.config` instead of the ALB `ModuleInfo`. The same `ssl-ecdh-curve` and `ssl-protocols` settings apply to those instances.
- User-created ALB2 instances do not support post-quantum key exchange.
