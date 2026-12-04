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

The integration is opt-in and is disabled by default. ACP 4.6 CoreDNS chart beta.22 adds an **Enable DNSNameResolver** switch to the CoreDNS cluster plugin. You can turn it on in the cluster-plugin UI, or update the CoreDNS `ModuleInfo` from the CLI. Both paths set `spec.config.dnsNameResolver.enabled`, which the chart renders as `global.dnsNameResolver.enabled`.

This procedure configures the CoreDNS side and, separately, the Kube-OVN side of the integration. The `dnsnameresolvers.kubeovn.io` CRD and Kube-OVN's domain-policy capability must already be available in the cluster. Enabling CoreDNS does not enable Kube-OVN: set `ENABLE_DNS_NAME_RESOLVER` in `ClusterPluginInstance/kube-ovn` independently before running the end-to-end policy check.

## Prerequisites

1. ACP 4.6.x or later with CoreDNS chart beta.22 or later. The beta.22 chart version used for this procedure is `v4.6.0-beta.22.g9e42f0c`.
2. Administrator access to the target cluster's Cluster Plugins page, or `kubectl` access to the ACP global cluster for the CoreDNS `ModuleInfo` and to the target workload cluster for Kube-OVN.
3. The Kube-OVN `dnsnameresolvers.kubeovn.io` CRD is installed and established:

   ```bash
   kubectl get crd dnsnameresolvers.kubeovn.io
   ```

   Expected output: one `dnsnameresolvers.kubeovn.io` CRD row. Capture the terminal output as `evidence/kb-update-<timestamp>/01-dnr-crd.txt`.

4. For the end-to-end policy check, an authoritative DNS record and a backend address that the cluster can reach.

## Enable the integration

### 1. Confirm the resolver API

Confirm that the CRD exists before changing CoreDNS:

```bash
kubectl wait --for=condition=Established --timeout=30s \
  crd/dnsnameresolvers.kubeovn.io
```

Expected output: `customresourcedefinition.apiextensions.k8s.io/dnsnameresolvers.kubeovn.io condition met`. Capture it as `evidence/kb-update-<timestamp>/02-dnr-crd-established.txt`.

If the CRD is not established, install or enable the Kube-OVN capability first. Do not enable the CoreDNS integration without the API that it watches.

### 2. Enable CoreDNS DNSNameResolver

Use either the UI or the CLI. Do not use both for the same change.

#### Option A: Cluster-plugin UI

Open **Administrator → Clusters**, select the target cluster, open **Marketplace → Cluster Plugins**, and choose **Alauda Container Platform Cluster DNS → Update**. Turn on **Enable DNSNameResolver** and save. The beta.22 form field writes `spec.config.dnsNameResolver.enabled: true` to the CoreDNS `ModuleInfo`; the chart renders that field as `global.dnsNameResolver.enabled: true`.

Screenshot location: **Administrator → Clusters → `<target-cluster>` → Marketplace → Cluster Plugins → Alauda Container Platform Cluster DNS → Update**. Capture the enabled **Enable DNSNameResolver** switch and the saved plugin status in `evidence/kb-update-<timestamp>/03-ui-dnr-enabled.png`.

#### Option B: CLI through the CoreDNS ModuleInfo

Use the ACP global-cluster kubeconfig to locate the CoreDNS `ModuleInfo` for the target cluster:

```bash
kubectl get moduleinfoes -n cpaas-system \
  -l cpaas.io/cluster-name=<cluster-name>,cpaas.io/module-name=coredns,cpaas.io/module-type=plugin \
  -o name
```

Expected output: exactly one `moduleinfoes/<name>` line for the target cluster's CoreDNS plugin. Capture it as `evidence/kb-update-<timestamp>/04-coredns-moduleinfo-name.txt`.

Patch that `ModuleInfo` (replace `<moduleinfo-name>` with the name returned above):

```bash
kubectl patch moduleinfoes <moduleinfo-name> -n cpaas-system \
  --type merge \
  -p '{"spec":{"config":{"dnsNameResolver":{"enabled":true}}}}'
```

Expected output: `moduleinfo.cluster.alauda.io/<moduleinfo-name> patched`. Capture it as `evidence/kb-update-<timestamp>/05-coredns-moduleinfo-patch.txt`.

The `ModuleInfo` field is the supported CLI input. Do not edit the generated Corefile, CoreDNS Deployment, or resolver operator Deployment directly; those resources are rendered from the chart values.

### 3. Enable Kube-OVN DNSNameResolver support separately

In the target workload cluster, update `ClusterPluginInstance/kube-ovn` and set the Kube-OVN feature flag under `spec.config.components.func`:

```bash
kubectl patch clusterplugininstance kube-ovn \
  --type merge \
  -p '{"spec":{"config":{"components":{"func":{"ENABLE_DNS_NAME_RESOLVER":true}}}}}'
```

Expected output: `clusterplugininstance.cluster.alauda.io/kube-ovn patched`. Capture it as `evidence/kb-update-<timestamp>/06-kube-ovn-dnr-patch.txt`.

This setting is independent of the CoreDNS switch. Confirm that the submitted configuration contains the flag before checking the rendered Kube-OVN controller:

```bash
kubectl get clusterplugininstance kube-ovn \
  -o jsonpath='{.spec.config.components.func.ENABLE_DNS_NAME_RESOLVER}{"\n"}'
kubectl -n kube-system get deployment kube-ovn-controller \
  -o jsonpath='{.spec.template.spec.containers[0].args}' | \
  grep -o -- '--enable-dns-name-resolver[^ ]*'
```

Expected output: `true`, followed by an argument beginning with `--enable-dns-name-resolver` and representing the enabled value. Capture it as `evidence/kb-update-<timestamp>/07-kube-ovn-dnr-rendered.txt`. Screenshot location: **Administrator → Clusters → `<target-cluster>` → Resources → ClusterPluginInstance `kube-ovn` → YAML (Read-Only)** and the `kube-ovn-controller` Pod's container arguments.

### 4. Wait for the resolver operator

The release renders `kube-system/coredns-dnsnameresolver-controller`. Wait until its configured replicas are available:

```bash
kubectl -n kube-system wait \
  --for=condition=Available \
  --timeout=180s \
  deployment/coredns-dnsnameresolver-controller
```

Expected output: `deployment.apps/coredns-dnsnameresolver-controller condition met`. Capture it as `evidence/kb-update-<timestamp>/08-dnr-operator-available.txt`.

### 5. Confirm the CoreDNS restart

The CoreDNS Deployment must roll out the Corefile rendered with the integration enabled:

```bash
kubectl -n kube-system rollout status deployment/coredns --timeout=180s
```

Expected output: `deployment "coredns" successfully rolled out`. Capture it as `evidence/kb-update-<timestamp>/09-coredns-rollout.txt`.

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

Expected output: the Corefile check exits 0 without printing a line, and the second command prints the configured ratio, for example `2/2`. Capture the Corefile and ratio as `evidence/kb-update-<timestamp>/10-coredns-corefile-and-operator.txt`; use **Administrator → Clusters → `<target-cluster>` → Resources → ConfigMap `cpaas-coredns` → YAML (Read-Only)** for the Corefile screenshot.

The CoreDNS service account also needs resolver read and status-write permissions. Inspect the generated role:

```bash
kubectl get clusterrole system:coredns -o yaml | \
  grep -A12 -B2 'dnsnameresolvers.kubeovn.io'
```

Expected output: rules for `dnsnameresolvers.kubeovn.io` and `dnsnameresolvers/status`, including `get`, `list`, `watch`, `get`, `update`, and `patch`. Capture it as `evidence/kb-update-<timestamp>/11-coredns-rbac.txt`.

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

Save the manifest as `dnsnameresolver.yaml` and apply it:

```bash
kubectl apply -f dnsnameresolver.yaml
```

Expected output: `dnsnameresolver.kubeovn.io/api-example created` (or `configured` when the object already exists). Capture it as `evidence/kb-update-<timestamp>/12-dnr-create.txt`; the subsequent query output is `13-client-dns-query.txt`.

From a Ready Pod that uses cluster DNS, query the name through the `kube-system/kube-dns` Service. Use a DNS client available in the Pod:

```bash
kubectl -n <client-namespace> exec <client-pod> -- \
  nslookup api.example.com kube-dns.kube-system.svc.cluster.local
```

Expected output: a successful DNS response containing the authoritative A or AAAA address. Capture it as `evidence/kb-update-<timestamp>/13-client-dns-query.txt`.

The resolver status contains the returned address under `status.resolvedNames[].resolvedAddresses[].ip`:

```bash
kubectl get dnsnameresolver api-example -o json | \
  jq '[.status.resolvedNames[]?.resolvedAddresses[]?.ip]'
```

Expected output: a JSON array containing the returned address. Capture it as `evidence/kb-update-<timestamp>/14-dnr-initial-status.json`.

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

   Expected output: `status.resolvedNames` contains the new address even though no client query was issued. Capture it as `evidence/kb-update-<timestamp>/15-dnr-refresh-without-client.json`.

The operator queries the configured CoreDNS Service and records the new answer after the stored TTL. The refresh does not require a client query.

### 4. Verify expiry of the old address

Wait until the old address's stored TTL and the configured grace period have elapsed. The default grace period is `5s`; it can be changed with `global.dnsNameResolver.gracePeriod`.

```bash
kubectl get dnsnameresolver api-example -o json | \
  jq '[.status.resolvedNames[]?.resolvedAddresses[]?.ip]'
```

Expected output: the old address is absent after its TTL plus the grace period; a newly refreshed address may remain. Capture it as `evidence/kb-update-<timestamp>/16-dnr-expiry.json`.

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

Turn off the CoreDNS switch through the same surface used to enable it:

- In the cluster-plugin UI, edit CoreDNS and clear **Enable DNSNameResolver**.
- From the CLI, patch the CoreDNS `ModuleInfo` in the global cluster:

  ```bash
  kubectl patch moduleinfoes <moduleinfo-name> -n cpaas-system \
    --type merge \
    -p '{"spec":{"config":{"dnsNameResolver":{"enabled":false}}}}'
  ```

  Expected output: `moduleinfo.cluster.alauda.io/<moduleinfo-name> patched`. Capture it as `evidence/kb-update-<timestamp>/17-coredns-rollback.txt`.

  Screenshot location for the UI path: **Administrator → Clusters → `<target-cluster>` → Marketplace → Cluster Plugins → Alauda Container Platform Cluster DNS → Update** with **Enable DNSNameResolver** cleared and the saved status visible. Capture it as `evidence/kb-update-<timestamp>/17-ui-dnr-disabled.png`.

The resulting chart value is:

```yaml
global:
  dnsNameResolver:
    enabled: false
```

If Kube-OVN was enabled for this integration, disable it separately in the target workload cluster:

```bash
kubectl patch clusterplugininstance kube-ovn \
  --type merge \
  -p '{"spec":{"config":{"components":{"func":{"ENABLE_DNS_NAME_RESOLVER":false}}}}}'
```

Expected output: `clusterplugininstance.cluster.alauda.io/kube-ovn patched`. Capture it as `evidence/kb-update-<timestamp>/18-kube-ovn-rollback.txt`.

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

Expected output: no output and exit status 0. The Corefile check must find no `dnsnameresolver` line, the operator lookup must be empty because `--ignore-not-found` suppresses a missing-object error, and the ClusterRole check must find no resolver permission. Capture it as `evidence/kb-update-<timestamp>/19-dnr-rollback-validation.txt`.

The deployment lookup is empty because `--ignore-not-found` suppresses a missing-object error; the Corefile and ClusterRole checks exit successfully only when the resolver entry and permissions are absent.

## Troubleshooting

### The integration does not activate

Check that the CoreDNS cluster-plugin UI or CoreDNS `ModuleInfo` contains `dnsNameResolver.enabled: true`, then inspect the CoreDNS plugin status. The recovery condition is the presence of both the `dnsnameresolver` Corefile line and the `coredns-dnsnameresolver-controller` Deployment. If the CoreDNS side is ready but Kube-OVN policies do not use the recorded addresses, inspect `ClusterPluginInstance/kube-ovn` and confirm `spec.config.components.func.ENABLE_DNS_NAME_RESOLVER` is `true`.

### DNSNameResolver status is not recorded

Query the exact resolver name or a matching concrete subdomain through `kube-system/kube-dns` from a Ready Pod. Confirm that the query returns an A or AAAA address and that the CoreDNS Pods are Ready. A matching query is what causes the plugin to record the returned address.

### The recorded address is not refreshed

Confirm that the resolver operator Deployment is available and that a Ready CoreDNS endpoint exists. Check the stored TTL, then wait beyond that TTL without issuing a client query. The operator refreshes the answer through CoreDNS after the TTL elapses.

### The old address remains

Check the address's stored `ttlSeconds` and wait for that TTL plus the configured grace period. A later query can refresh an address; inspect `lastLookupTime` before treating the address as stale.
