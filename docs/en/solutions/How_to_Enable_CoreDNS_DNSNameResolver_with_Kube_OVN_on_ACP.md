---
kind:
  - How To
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.6.x and later
tags:
  - LB
id: KB261200001
---

# How to Enable CoreDNS DNSNameResolver with Kube-OVN on ACP

## Overview

The ACP CoreDNS DNSNameResolver integration records the addresses returned for Kube-OVN `DNSNameResolver` objects, refreshes those addresses through CoreDNS after their stored TTL expires, and removes addresses after the TTL and the configured grace period. Kube-OVN can consume the recorded addresses when an Admin Network Policy uses a `domainNames` peer.

The integration is opt-in. Set `global.dnsNameResolver.enabled` to `true` in the CoreDNS cluster plugin values. The default is `false`.

This procedure configures the CoreDNS side of the integration. The `dnsnameresolvers.kubeovn.io` CRD and Kube-OVN's domain-policy capability must already be available in the cluster. Enable Kube-OVN's domain-policy DNS resolver support through its normal component configuration before running the end-to-end policy check.

## Prerequisites

1. ACP 4.6.x or later with a CoreDNS chart that contains the DNSNameResolver integration.
2. `kubectl` access to the target workload cluster with permission to update the CoreDNS cluster plugin and inspect resources in `kube-system`.
3. The Kube-OVN `dnsnameresolvers.kubeovn.io` CRD is installed and established:

   ```bash
   kubectl get crd dnsnameresolvers.kubeovn.io
   ```

4. For the end-to-end policy check, an authoritative DNS record and a backend address that the cluster can reach.

## Enable the integration

### 1. Confirm the resolver API

Confirm that the CRD exists before changing CoreDNS:

```bash
kubectl wait --for=condition=Established --timeout=30s \
  crd/dnsnameresolvers.kubeovn.io
```

If the CRD is not established, install or enable the Kube-OVN capability first. Do not enable the CoreDNS integration without the API that it watches.

### 2. Enable DNSNameResolver in the CoreDNS cluster plugin

Open the CoreDNS cluster plugin configuration and set the following chart value:

```yaml
global:
  dnsNameResolver:
    enabled: true
```

Apply or update the cluster plugin using the platform's normal cluster-plugin workflow. Do not edit the generated Corefile, CoreDNS Deployment, or resolver operator Deployment directly; those resources are rendered from the chart values.

### 3. Wait for the resolver operator

The release renders `kube-system/coredns-dnsnameresolver-controller`. Wait until its configured replicas are available:

```bash
kubectl -n kube-system wait \
  --for=condition=Available \
  --timeout=180s \
  deployment/coredns-dnsnameresolver-controller
```

### 4. Confirm the CoreDNS restart

The CoreDNS Deployment must roll out the Corefile rendered with the integration enabled:

```bash
kubectl -n kube-system rollout status deployment/coredns --timeout=180s
```

## Verify the integration

### 1. Verify the rendered Corefile and operator

The Corefile in `kube-system/cpaas-coredns` contains a standalone `dnsnameresolver` line in the `.:1053` server block, and the operator has the configured replica count:

```bash
kubectl -n kube-system get configmap cpaas-coredns \
  -o jsonpath='{.data.Corefile}' | \
  grep -xEq '[[:space:]]*dnsnameresolver[[:space:]]*'

kubectl -n kube-system get deployment coredns-dnsnameresolver-controller \
  -o jsonpath='{.status.availableReplicas}/{.spec.replicas}'; echo
```

The CoreDNS service account also needs resolver read and status-write permissions. Inspect the generated role:

```bash
kubectl get clusterrole system:coredns -o yaml | \
  grep -A12 -B2 'dnsnameresolvers.kubeovn.io'
```

The rules include `get`, `list`, and `watch` for `dnsnameresolvers`, and `get`, `update`, and `patch` for `dnsnameresolvers/status`.

### 2. Verify address recording

Create a resolver for a name served by an authoritative DNS server reachable from the cluster:

```yaml
apiVersion: kubeovn.io/v1
kind: DNSNameResolver
metadata:
  name: api-example
spec:
  name: api.example.com.
```

From a Ready Pod that uses cluster DNS, query the name through the `kube-system/kube-dns` Service. Use a DNS client available in the Pod:

```bash
kubectl -n <client-namespace> exec <client-pod> -- \
  nslookup api.example.com kube-dns.kube-system.svc.cluster.local
```

The resolver status contains the returned address under `status.resolvedNames[].resolvedAddresses[].ip`:

```bash
kubectl get dnsnameresolver api-example -o json | \
  jq '[.status.resolvedNames[]?.resolvedAddresses[]?.ip]'
```

A query for a name that does not match a watched resolver still receives the normal DNS answer and does not update any resolver status.

### 3. Verify TTL refresh without a client query

1. Change the authoritative answer for `api.example.com.` to a new address.
2. Do not issue another client query for that name.
3. Wait until the earliest stored address TTL elapses.
4. Read the resolver status again:

   ```bash
   kubectl get dnsnameresolver api-example -o json | \
     jq '.status.resolvedNames'
   ```

The operator queries the configured CoreDNS Service and records the new answer after the stored TTL. The refresh does not require a client query.

### 4. Verify expiry of the old address

Wait until the old address's stored TTL and the configured grace period have elapsed. The default grace period is `5s`; it can be changed with `global.dnsNameResolver.gracePeriod`.

```bash
kubectl get dnsnameresolver api-example -o json | \
  jq '[.status.resolvedNames[]?.resolvedAddresses[]?.ip]'
```

The old address is removed when its own expiry is reached. A refreshed address can be present while an older address is waiting for its own expiry.

### 5. Verify the Kube-OVN domain-policy consumer

Create a higher-priority Admin Network Policy that allows DNS traffic to the cluster DNS Service and allows egress to the recorded domain, then create a separate lower-priority catch-all egress-deny policy. The exact policy API version must match the networking policy CRDs installed in the cluster.

The relevant allow rule has this shape:

```yaml
egress:
  - name: allow-dns
    action: Allow
    to:
      - namespaces:
          matchLabels:
            kubernetes.io/metadata.name: kube-system
    ports:
      - portNumber:
          protocol: UDP
          port: 53
      - portNumber:
          protocol: TCP
          port: 53
  - name: allow-policy-domain
    action: Allow
    to:
      - domainNames:
          - api.example.com.
    ports:
      - portNumber:
          protocol: TCP
          port: 443
```

From a Pod in the policy subject namespace, confirm that the recorded backend address is reachable and an address outside the policy is blocked. Kube-OVN builds the allow policy's address set from the resolver status; the CoreDNS side supplies the recorded address.

## Name matching

- Resolver names are compared case-insensitively with query names.
- A concrete `spec.name` matches that name.
- `*.<dns-suffix>` matches one or more complete labels before `<dns-suffix>`, including deeper subdomains.
- The suffix itself does not match a wildcard resolver.
- A name that joins the suffix inside a label is not a match.

## Disable or roll back

Set the chart value back to `false` through the CoreDNS cluster plugin workflow:

```yaml
global:
  dnsNameResolver:
    enabled: false
```

After the update, confirm that the rendered Corefile has no `dnsnameresolver` line, the `system:coredns` ClusterRole has no resolver permissions, and the resolver operator Deployment is absent:

```bash
corefile=$(kubectl -n kube-system get configmap cpaas-coredns \
  -o jsonpath='{.data.Corefile}')
if grep -xEq '[[:space:]]*dnsnameresolver[[:space:]]*' <<<"$corefile"; then
  echo 'dnsnameresolver is still present in the rendered Corefile' >&2
  exit 1
fi

operator=$(kubectl -n kube-system get deployment coredns-dnsnameresolver-controller \
  -o name --ignore-not-found)
if [[ -n "$operator" ]]; then
  echo 'the DNSNameResolver operator Deployment still exists' >&2
  exit 1
fi

role=$(kubectl get clusterrole system:coredns -o yaml)
if grep -q 'dnsnameresolvers.kubeovn.io' <<<"$role"; then
  echo 'DNSNameResolver permissions are still present on system:coredns' >&2
  exit 1
fi
```

The deployment lookup should return `NotFound`; the Corefile and ClusterRole checks exit successfully only when the resolver entry and permissions are absent.

## Troubleshooting

### The integration does not activate

Check that the CoreDNS chart values contain `global.dnsNameResolver.enabled: true`, then inspect the CoreDNS AppRelease or cluster-plugin status. The recovery condition is the presence of both the `dnsnameresolver` Corefile line and the `coredns-dnsnameresolver-controller` Deployment.

### DNSNameResolver status is not recorded

Query the exact resolver name or a matching concrete subdomain through `kube-system/kube-dns` from a Ready Pod. Confirm that the query returns an A or AAAA address and that the CoreDNS Pods are Ready. A matching query is what causes the plugin to record the returned address.

### The recorded address is not refreshed

Confirm that the resolver operator Deployment is available and that a Ready CoreDNS endpoint exists. Check the stored TTL, then wait beyond that TTL without issuing a client query. The operator refreshes the answer through CoreDNS after the TTL elapses.

### The old address remains

Check the address's stored `ttlSeconds` and wait for that TTL plus the configured grace period. A later query can refresh an address; inspect `lastLookupTime` before treating the address as stale.
