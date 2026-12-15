---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - '4.2'
  - '4.3'
  - '4.4'
  - '4.5'
id: KB261200015
---

<!--
  Authoring model (oss-operator-factory): this guide is authored ONCE by hand. On later
  OpenBao releases, only the slots fenced with `factory:auto:*` markers below are updated
  from component metadata and release evidence. Prose outside the markers is preserved across releases.
-->

# OpenBao — Installation Guide

## Overview

**OpenBao** is an open-source secrets manager hosted by the OpenSSF, forked from HashiCorp Vault
([OpenBao](https://openbao.org/)). It provides centralized secret storage (versioned KV v2),
dynamic credentials, PKI certificate issuance, and transit encryption-as-a-service behind a unified
API with fine-grained ACL policies and audit logging.

This package is provided at the **community support (S0)** level: it packages the unmodified
upstream OpenBao release and official Helm chart without a CVE remediation SLA or custom feature
development. Fixes follow upstream community releases.

```text
OperatorHub install (openbao-operator, channel: alpha)
  └─ OpenBao CR "openbao" (namespace: openbao, API: openbao-operator.alauda.io/v1)
       ├─ StatefulSet: openbao-0 / openbao-1 / openbao-2   (3-node Raft HA, 10 GiB PVC each)
       │    ├─ Service openbao-active    :8200  ◄── clients & External Secrets Operator (Vault provider)
       │    ├─ Service openbao-internal  :8200  ◄── Raft peer traffic & retry_join
       │    └─ Service openbao-ui        :8200  ◄── web UI
       └─ Deployment: openbao-agent-injector (enabled by default, optional sidecar injection)
```

Related guides:

- [How to Configure Offline Unseal for OpenBao](./How_to_Configure_Offline_Unseal_for_OpenBao.md)
- [How to Sync Secrets from OpenBao with External Secrets Operator](./How_to_Sync_Secrets_from_OpenBao_with_External_Secrets_Operator.md)

### Supported Versions

<!-- factory:auto:supported-versions BEGIN -->
| Item | Version |
|---|---|
| ACP | 4.2, 4.3, 4.4, 4.5 |
| Architectures | amd64 (x86_64), arm64 |
| Network | IPv4 (single-stack IPv6 unsupported in v2.7.3) |
| OpenBao (bundle / package) | v2.7.3 (`openbao-operator`, channel `alpha`) |
| OpenBao server / agent | 2.7.3 (`openbao-helm` 0.30.8) |
| Agent Injector (`vault-k8s`) | 1.7.6 (enabled by default) |
| CSI Provider (`openbao-csi-provider`) | 2.0.3 (opt-in) |
| Snapshot Agent (`openbao-snapshot-agent`) | 0.4.5 (opt-in) |
| License | MPL-2.0 |
<!-- factory:auto:supported-versions END -->

## Prerequisites

- An ACP cluster at **4.2, 4.3, 4.4, or 4.5** (`amd64` or `arm64`) on an IPv4 or IPv4-primary
  dual-stack network, with `cluster-admin` access.
- **At least 3 schedulable worker nodes**: the default Raft HA topology enforces required pod
  anti-affinity (`one server pod per node`). On fewer than 3 nodes, the third pod stays `Pending`.
- A **default `StorageClass`** supporting `ReadWriteOnce` volumes (or plan to set
  `spec.server.dataStorage.storageClass` explicitly):
  ```bash
  kubectl get storageclass \
    -o jsonpath='{range .items[?(@.metadata.annotations.storageclass\.kubernetes\.io/is-default-class=="true")]}{.metadata.name}{"\n"}{end}'
  ```
- Planned **unseal key holders** (default: 5 key shares, threshold 3). Losing the unseal keys makes
  all encrypted OpenBao data unrecoverable.
- The **OpenBao** plugin package (`openbao-operator.alpha.<arch>.v2.7.3.tgz`) available in
  OperatorHub (upload with `violet push` if needed):
  ```bash
  violet push openbao-operator.alpha.ALL.v2.7.3.tgz \
    --platform-address="https://<acp-console>" \
    --platform-username="<user>" --platform-password="<password>" \
    --clusters="<target-cluster>"
  ```

## Packaged Components & Defaults

| Component | Default State | Notes |
|---|---|---|
| OpenBao server (3-node Raft HA) | Enabled | 3 StatefulSet pods (`openbao-0..2`) with integrated Raft storage (`retry_join` preconfigured for 3 peers), 10 GiB RWO PVC each, `Parallel` pod startup, `OnDelete` update strategy, HTTP `:8200` inside cluster. Meets Pod Security `restricted`. |
| Agent Injector (`vault-k8s`) | **Enabled** | Deploys `openbao-agent-injector` + `MutatingWebhookConfiguration` to inject memory-only agent sidecars into annotated pods. Set `spec.injector.enabled: false` if only using ESO. |
| Snapshot Agent (`openbao-snapshot-agent`) | Disabled (opt-in) | Enable with `spec.snapshotAgent.enabled: true` alongside snapshot target configuration (such as S3 endpoint/bucket) and credentials secret to schedule Raft snapshot `CronJob`s. |
| CSI Provider (`openbao-csi-provider`) | Disabled (opt-in) | Enable with `spec.csi.enabled: true`. Requires `secrets-store-csi-driver` pre-installed in the cluster and a non-`restricted` Pod Security level in OpenBao's namespace (provider DaemonSet uses `hostPath`). |

## Install the Operator & Deploy OpenBao

1. In ACP Console, navigate to **Administrator > Marketplace > OperatorHub**, select the target
   cluster, locate **OpenBao**, and install it from channel **`alpha`** in **AllNamespaces** mode
   (suggested namespace: **`openbao`**).
2. Wait for the CSV `openbao-operator.v2.7.3` to reach `Succeeded`:
   ```bash
   kubectl -n openbao get csv | grep openbao-operator
   ```
3. Create the **`OpenBao`** custom resource (`openbao-operator.alauda.io/v1`) named `openbao` in the
   `openbao` namespace. With a default `StorageClass` and default settings, an empty `spec` is enough:
   ```yaml
   apiVersion: openbao-operator.alauda.io/v1
   kind: OpenBao
   metadata:
     name: openbao
     namespace: openbao
   spec: {}
   ```
   If your cluster does not have a default `StorageClass`, specify one explicitly:
   ```yaml
   spec:
     server:
       dataStorage:
         storageClass: <storageclass-name>
   ```
   > Naming the resource `openbao` produces `openbao-0..2` pods and services `openbao`,
   > `openbao-active`, `openbao-internal`, and `openbao-ui`. Examples in the companion guides
   > assume these names.
4. Confirm all three server pods are running (they remain **NotReady** while sealed, which is
   expected before initialization and unsealing):
   ```bash
   kubectl -n openbao get pods -l app.kubernetes.io/instance=openbao
   kubectl -n openbao exec openbao-0 -c openbao -- bao status
   ```

## Initialize and Unseal

1. **Initialize once** on `openbao-0`:
   ```bash
   kubectl -n openbao exec -ti openbao-0 -c openbao -- \
     bao operator init -key-shares=5 -key-threshold=3
   ```
   Distribute the 5 Unseal Keys and Initial Root Token securely **outside the cluster** (never keep
   them inside Kubernetes Secrets, tickets, chat logs, or Git).
2. **Unseal each pod** with 3 distinct key shares (`bao operator unseal` prompts interactively over
   TTY so keys do not appear in shell history):
   ```bash
   for p in openbao-0 openbao-1 openbao-2; do
     for i in 1 2 3; do
       kubectl -n openbao exec -ti "$p" -c openbao -- bao operator unseal
     done
   done
   ```
   `openbao-1` and `openbao-2` join the Raft cluster via `retry_join`.
3. **Verify 3/3 Ready and Raft quorum** (pass the root token via stdin rather than CLI arguments):
   ```bash
   kubectl -n openbao get pods -l app.kubernetes.io/instance=openbao
   read -rs BAO_ROOT && echo
   printf '%s\n' "$BAO_ROOT" | kubectl -n openbao exec -i openbao-0 -c openbao -- \
     sh -c 'read -r T; BAO_TOKEN="$T" bao operator raft list-peers'
   ```
   Expect 3 voters (1 leader and 2 followers).
4. **Harden root access**: configure your authentication methods (for example Kubernetes auth with
   External Secrets Operator) and policies, then revoke the initial root token
   (`bao token revoke -self`). When root access is needed later, reconstruct a temporary token from
   unseal keys with `bao operator generate-root`.

## Security, TLS, and Operations

- **Plain HTTP inside the cluster by default**: following the upstream Helm chart, `tlsDisable` is
  `true` out of the box. To enable HTTPS TLS, set `spec.global.tlsDisable: false`, mount TLS
  certificates via `spec.server.volumes` / `spec.server.volumeMounts`, and configure the
  `listener "tcp"` and Raft `retry_join` `leader_ca_cert_file` in `spec.server.ha.raft.config`.
  Wait: when overriding `spec.server.ha.raft.config`, keep the complete `storage "raft"` block
  (including all three `retry_join` entries) and `service_registration "kubernetes" {}` so peers keep
  auto-joining.
- **Do not set `disable_mlock` in HCL**: `mlock` support was removed in OpenBao `2.0`; setting
  `disable_mlock = false` fails server startup.
- **Audit logging**: OpenBao `2.7.x` blocks runtime `bao audit enable` calls over the HTTP API.
  Declare `audit "file"` directly in `spec.server.ha.raft.config` (optionally with
  `spec.server.auditStorage.enabled: true` to persist logs under `/openbao/audit`).
- **Rotating unseal keys**: use `bao operator rotate-keys` (with a valid `BAO_TOKEN`); the legacy
  unauthenticated `rekey` command is removed in OpenBao `2.7.x`.
- **Upgrades and restarts (`OnDelete`)**: every pod restart seals that pod again. Restart pods **one
  at a time** — standby pods (`openbao-active=false`) first, active pod last — and unseal and
  verify `bao operator raft list-peers` returns 3 healthy voters before proceeding to the next pod.
- **Backups**: take Raft snapshots with `bao operator raft snapshot save <file>` before changes, and
  store snapshots separately from unseal keys.

## Known Limitations

<!-- factory:auto:known-limitations BEGIN -->
- **Manual Shamir unseal by default**: any pod restart, node drain, or operator upgrade re-seals the
  restarted pod until unseal key holders unseal it again. For automatic unseal trade-offs, see
  [How to Configure Offline Unseal for OpenBao](./How_to_Configure_Offline_Unseal_for_OpenBao.md).
- **IPv4 / IPv4-primary networks only (single-stack IPv6 unsupported in `v2.7.3`)**: verified on
  IPv4 and dual-stack IPv4-primary pod networks (the default listener binds `[::]:8200`, serving
  both IPv4 and IPv6 pod IPs on dual-stack pods). Single-stack IPv6 clusters are not supported in
  `v2.7.3` because `BAO_API_ADDR` formats raw IPv6 pod IPs without brackets, and dual-stack Service
  `ClusterIP` routing has not been end-to-end validated.
- **Standalone / static-seal TLS verified; HA mTLS `retry_join` and `transit` auto-unseal unverified**:
  3-node Raft HA peer-to-peer mTLS and cross-cluster `transit` seal have not been end-to-end
  tested in this package.
- **PKCS#11 HSM and cloud KMS external seals are not included** in the OpenBao `2.7.3` server
  image (moved to external plugins upstream in `2.7.0`).
- **Kubernetes etcd encryption at rest is not provided by this package**: encrypting Kubernetes
  `Secret` and `ConfigMap` objects in `etcd` requires platform-level `kube-apiserver`
  `EncryptionConfiguration` (control-plane configuration), not an application-level secrets manager.
  OpenBao encrypts data inside its own Raft storage; any Kubernetes `Secret` synced into the cluster
  by External Secrets Operator (or used to store a `static` unseal key) remains unencrypted in `etcd`
  unless the platform enables `etcd` encryption separately.
- **Pod Security `restricted` notes**: default server pods pass `restricted`; annotated workload pods
  using the default Agent Injector must configure `seccompProfile: RuntimeDefault` (or inject it via
  `vault.hashicorp.com/agent-init-json-patch`) in `restricted` namespaces; enabling optional CSI
  Provider requires non-`restricted` PSA for `hostPath`.
- **Community support (S0)**: no CVE fix SLA or custom enhancements are provided.
<!-- factory:auto:known-limitations END -->

## Uninstall

1. Delete the `OpenBao` custom resource:
   ```bash
   kubectl -n openbao delete openbao openbao
   ```
2. Uninstall **OpenBao** from OperatorHub (or delete its Subscription and CSV).
3. PersistentVolumeClaims (`data-openbao-0..2`) are **retained** intentionally so encrypted Raft
   data is never lost silently. Recreating the `OpenBao` CR re-attaches them (unlockable with the
   original unseal keys); delete the PVCs manually only when the data is no longer needed.

## References

- [OpenBao Official Documentation](https://openbao.org/docs/)
- [OpenBao Helm Chart (`openbao-helm`)](https://github.com/openbao/openbao-helm)
- [OpenBao GitHub Repository](https://github.com/openbao/openbao)
