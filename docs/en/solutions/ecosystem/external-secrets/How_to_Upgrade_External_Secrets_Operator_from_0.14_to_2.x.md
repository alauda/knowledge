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
id: KB261200007
---

# How to Upgrade External Secrets Operator from 0.14.4 to 2.x

This guide describes how to upgrade **External Secrets Operator (ESO)** in place from **`v0.14.4`**
(channels `alpha` / `stable`) to **`v2.15.0`** (channel **`stable-v2`**) on ACP `4.2–4.5`, and how
to migrate manifests from `external-secrets.io/v1beta1` to `external-secrets.io/v1`.

## Summary

| Item | Details |
|---|---|
| Upgrade method | **Explicitly switch** the `Subscription` `spec.channel` to `stable-v2`; OLM upgrades the operator in place (`OperatorConfig` and Helm release stay intact) |
| Automatic upgrades | **No.** Subscriptions staying on `alpha` / `stable` are never offered `2.x` automatically |
| Breaking API change | `SecretStore`, `ClusterSecretStore`, `ExternalSecret`, and `ClusterExternalSecret` serve **`external-secrets.io/v1` only**; `v1beta1` stops serving (`served: false`) and `v1alpha1` is deleted |
| Action required beforehand | Update all manifests (GitOps / Helm / Kustomize) for those 4 kinds to `external-secrets.io/v1` and set `PushSecret` `template.engineVersion: v2` |
| Existing synced Secrets | Preserved without disruption or deletion during upgrade |
| Rollback | **Not supported** once upgraded to `2.15.0` |

## Why `2.x` Ships on Channel `stable-v2`

1. **`0.14.4` remains available** on `alpha` / `stable` for clusters pinned to `v1beta1`.
2. **Prevent surprise breakage**: placing `2.x` in `alpha` / `stable` would trigger `Automatic`
   upgrades via `olm.skipRange`, immediately breaking existing `v1beta1` manifests.
3. **Opt-in in-place upgrade**: both `0.14.4` and `2.15.0` belong to the same OLM package
   (`external-secrets-operator`), wrapper CRD (`operator.external-secrets.io/v1alpha1`
   `OperatorConfig`), deployment name, and leader-election ID. Switching a Subscription to
   `stable-v2` upgrades cleanly in place instead of deploying a conflicting second ESO instance.

## API Changes (`v1beta1` → `v1`)

### Served and Stored Versions

| CRD | `0.14.4` | `2.15.0` |
|---|---|---|
| `externalsecrets` / `secretstores` / `clustersecretstores` | `v1alpha1`, `v1beta1` served (stored: `v1beta1`) | **`v1` only** served (stored: `v1`); `v1beta1` kept unserved (`served: false`); `v1alpha1` removed |
| `clusterexternalsecrets` | `v1beta1` served | **`v1` only** served; `v1beta1` kept unserved (`served: false`) |
| `pushsecrets` and generator CRDs | `v1alpha1` | Unchanged (`v1alpha1`) |
| CRD conversion strategy | Conversion webhook | **`None`** |
| Total CRDs | 19 | 25 (+6, including `clusterpushsecrets` and additional generators) |

- **Existing objects in etcd**: objects stored as `v1beta1` remain readable as `v1` without manual
  migration, and controllers re-store them as `v1` on reconciliation.
- **Kubernetes manifests**: after upgrading, applying `v1beta1` manifests for those 4 kinds fails
  with `no matches for kind "..." in version "external-secrets.io/v1beta1"`.

### Removed Fields and Spec Changes

- Removed from `SecretStore` / `ClusterSecretStore` in `v1`:
  - `spec.provider.alibaba`
  - `spec.provider.device42`
  - `spec.provider.fake.data[].valueMap`
- `PushSecret` template engine: `spec.template.engineVersion: v1` is removed in `2.x`; switch to
  `engineVersion: v2` before upgrading.
- `ExternalSecret` and `ClusterExternalSecret`: the `v1` schema is a superset of `v1beta1`; only
  `apiVersion` needs updating.

## Pre-Flight Checklist (Run Before Switching Channel)

Run these checks on your `0.14.4` cluster before patching the Subscription:

1. **Rewrite manifests**: update all `SecretStore`, `ClusterSecretStore`, `ExternalSecret`, and
   `ClusterExternalSecret` YAML files to `apiVersion: external-secrets.io/v1`. Pause GitOps auto-sync
   during the upgrade cutover (because `0.14.4` does not serve `v1` yet, and `2.15.0` stops serving
   `v1beta1`). Keep `PushSecret` and generator manifests on `v1alpha1`.
   ```bash
   grep -rlE 'apiVersion:\s*external-secrets\.io/v1(beta1|alpha1)' <manifest-dir> \
     | xargs grep -lE 'kind:\s*(Cluster)?(SecretStore|ExternalSecret)\b'
   ```
2. **Check for removed provider fields** (expect empty output):
   ```bash
   kubectl get secretstores.external-secrets.io,clustersecretstores.external-secrets.io -A -o json \
     | jq -r '.items[] | select(.spec.provider.alibaba or .spec.provider.device42 or (.spec.provider.fake.data // [] | any(.valueMap))) | "\(.kind) \(.metadata.namespace)/\(.metadata.name)"'
   ```
3. **Check for `PushSecret` `engineVersion: v1`** (expect empty output):
   ```bash
   kubectl get pushsecrets.external-secrets.io -A \
     -o jsonpath='{range .items[?(@.spec.template.engineVersion=="v1")]}{.metadata.namespace}/{.metadata.name}{"\n"}{end}'
   ```
4. **Verify CRD `storedVersions` contains no legacy `v1alpha1` entries**:
   ```bash
   for c in externalsecrets secretstores clustersecretstores clusterexternalsecrets; do
     kubectl get crd "${c}.external-secrets.io" \
       -o jsonpath='{.metadata.name}: {.status.storedVersions}{"\n"}'
   done
   ```
   Each line must report `v1beta1` (or `v1`), never `v1alpha1`. If `v1alpha1` remains from an older
   install, OLM refuses the CRD upgrade and objects must first be migrated and `storedVersions`
   pruned.
5. **Unpin image overrides & remove deleted values in `OperatorConfig`**: remove any pinned
   `v0.14.4` tags under `image.tag`, `webhook.image.tag`, or `certController.image.tag`, and remove
   deleted chart keys (`webhook.fullnameOverride`, `webhook.nameOverride`, `webhook.rbac.create`,
   `certController.fullnameOverride`, `certController.nameOverride`) if present.

## Upgrade Steps

```bash
# 1) Switch the Subscription channel to stable-v2 (replace namespace if customized)
kubectl -n external-secrets patch subscription external-secrets-operator --type merge \
  -p '{"spec":{"channel":"stable-v2"}}'

# 2) If Approval is Manual, locate and approve the InstallPlan for v2.15.0
kubectl -n external-secrets get installplan
kubectl -n external-secrets patch installplan <installplan-name> --type merge \
  -p '{"spec":{"approved":true}}'

# 3) Wait for the new CSV to reach Succeeded and the old CSV to clear
kubectl -n external-secrets get csv | grep external-secrets-operator
```

The ESO pods restart once during the upgrade while custom `OperatorConfig.spec` settings are
preserved.

## Post-Upgrade Verification

```bash
kubectl get externalsecrets.v1.external-secrets.io -A          # READY=True
kubectl get secretstores.v1.external-secrets.io -A
kubectl get externalsecrets.v1beta1.external-secrets.io -A     # expected error: v1beta1 not served
kubectl get crd externalsecrets.external-secrets.io \
  -o jsonpath='{.status.storedVersions}{"\n"}'               # includes v1
```

Once verified, apply your updated `external-secrets.io/v1` manifests and re-enable GitOps sync.

## Post-Upgrade Storage Cleanup (Recommended)

After upgrading, `status.storedVersions` shows `["v1beta1","v1"]`. Controllers rewrite touched
objects to `v1` on reconciliation. Before any future upstream ESO version drops `v1beta1` from
`spec.versions`, perform a no-op update on any remaining legacy objects and prune `v1beta1` from
`status.storedVersions` once every stored object is `v1`.

## Rollback

**Not supported.** Once upgraded and objects are stored as `v1`, rolling back to `0.14.4` (whose
CRDs lack `v1`) is blocked by OLM and Kubernetes API validation.
