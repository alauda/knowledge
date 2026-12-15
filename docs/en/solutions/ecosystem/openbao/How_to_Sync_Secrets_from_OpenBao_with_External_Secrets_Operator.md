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
id: KB261200016
---

# How to Sync Secrets from OpenBao with External Secrets Operator

## Architecture

OpenBao is wire- and API-compatible with HashiCorp Vault, so **External Secrets Operator (ESO)**
connects to OpenBao through its native **`vault` provider** using Kubernetes ServiceAccount token
authentication — no extra plugin or adapter is required.

```text
Application Pod ──reads──► Kubernetes Secret (created & synced by ESO)
                                 ▲
                       ExternalSecret (selects keys & target Secret)
                                 │
                       SecretStore / ClusterSecretStore (provider: vault)
                                 │  Kubernetes auth (ServiceAccount token)
                                 ▼
                       OpenBao (openbao-active.openbao.svc:8200, KV v2)
```

> OpenBao also deploys its Agent Injector webhook by default (`openbao-agent-injector`) for
> sidecar-injected memory-only secrets. When you want workloads decoupled from OpenBao via standard
> Kubernetes `Secret` objects, ESO is the recommended integration path.

Related guides:

- [OpenBao — Installation Guide](./OpenBao_Installation_Guide.md)
- [External Secrets Operator — Installation Guide](../external-secrets/External_Secrets_Operator_Installation_Guide.md)
- [How to Upgrade External Secrets Operator from 0.14.4 to 2.x](../external-secrets/How_to_Upgrade_External_Secrets_Operator_from_0.14_to_2.x.md)

## Prerequisites

- **OpenBao** (`v2.7.3`, channel `alpha`) initialized and unsealed (all 3 Raft pods `Ready`, so
  `openbao-active` has healthy endpoints).
- **External Secrets Operator** installed from OperatorHub (`stable-v2` channel `v2.15.0`, API
  `external-secrets.io/v1`) with an `OperatorConfig` CR created in namespace `external-secrets`.
  - If your cluster currently runs ESO `0.14.4` (`alpha` / `stable` channel), replace
    `apiVersion: external-secrets.io/v1` in the `SecretStore` and `ExternalSecret` examples below
    with `external-secrets.io/v1beta1`, or upgrade to `2.15.0` first.
- An operator OpenBao token held locally in `BAO_ROOT` (`read -rs BAO_ROOT`).

Examples below sync secret `demo/db` from KV v2 mount `apps` into namespace `demo`.

## 1. Configure KV v2, Policy, and Kubernetes Auth in OpenBao

Use stdin to pass tokens and secret values so sensitive values never appear in `kubectl` process
arguments:

```bash
bao_exec() {
  printf '%s\n' "$BAO_ROOT" | kubectl -n openbao exec -i openbao-0 -c openbao -- \
    sh -c "read -r T; export BAO_TOKEN=\"\$T\"; $1"
}
```

> Requests to standby pod `openbao-0` forward transparently to the Raft leader.

1. **Enable KV v2 and write a sample secret**:
   ```bash
   bao_exec 'bao secrets enable -path=apps kv-v2'
   read -rs DB_PASS && echo
   printf '%s\n%s' "$BAO_ROOT" "$DB_PASS" | kubectl -n openbao exec -i openbao-0 -c openbao -- \
     sh -c 'read -r T; BAO_TOKEN="$T" bao kv put -mount=apps demo/db password=-'
   ```
2. **Enable Kubernetes auth** (the bundled chart grants OpenBao `system:auth-delegator` to call
   Kubernetes `TokenReview` for local ServiceAccounts):
   ```bash
   bao_exec 'bao auth enable kubernetes'
   bao_exec 'bao write auth/kubernetes/config kubernetes_host=https://kubernetes.default.svc'
   ```
3. **Create a least-privilege read policy** scoped to `apps/data/demo/*`:
   ```bash
   printf '%s\n%s\n' "$BAO_ROOT" 'path "apps/data/demo/*" { capabilities = ["read"] }' \
     | kubectl -n openbao exec -i openbao-0 -c openbao -- \
       sh -c 'read -r T; BAO_TOKEN="$T" bao policy write demo-read -'
   ```
4. **Bind a Kubernetes role** permitting only ServiceAccount `eso-reader` in namespace `demo`:
   ```bash
   bao_exec 'bao write auth/kubernetes/role/demo-read bound_service_account_names=eso-reader bound_service_account_namespaces=demo policies=demo-read ttl=10m'
   ```

## 2. Create `ServiceAccount`, `SecretStore`, and `ExternalSecret`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: demo
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: eso-reader
  namespace: demo
---
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: openbao
  namespace: demo
spec:
  provider:
    vault:
      server: "http://openbao-active.openbao.svc:8200"
      path: apps
      version: v2
      auth:
        kubernetes:
          mountPath: kubernetes
          role: demo-read
          serviceAccountRef:
            name: eso-reader
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: db-credentials
  namespace: demo
spec:
  refreshInterval: 1m
  secretStoreRef:
    kind: SecretStore
    name: openbao
  target:
    name: db-credentials
    creationPolicy: Owner
  data:
    - secretKey: password
      remoteRef:
        key: demo/db
        property: password
```

Notes:

- Always point `server` at **`openbao-active`** so requests hit the active Raft leader.
- For cluster-wide sharing across multiple application namespaces, replace `SecretStore` with
  `ClusterSecretStore`, specify `serviceAccountRef.namespace`, and list allowed namespaces in the
  OpenBao role's `bound_service_account_namespaces`.
- If TLS is enabled on OpenBao, change `server` to `https://...` and provide `caProvider` or
  `caBundle`.

## 3. Verify Sync and Perform Negative Auth Check

```bash
kubectl -n demo get secretstore openbao
kubectl -n demo get externalsecret db-credentials
kubectl -n demo get secret db-credentials -o jsonpath='{.metadata.ownerReferences[0].kind}{"\n"}'
```

Expected: `SecretStore` reports `READY=True`, `ExternalSecret` reports `READY=True` /
`STATUS=SecretSynced`, and the Secret's owner is `ExternalSecret`.

Recommended negative verification before production go-live: temporarily point the `SecretStore` at a
nonexistent role name and confirm the store transitions to `Ready=False` — verifying that role
authentication is enforced rather than bypassed.

## Operations Notes

- **Secret rotation**: updates in OpenBao propagate within `refreshInterval`. To trigger an immediate
  resync, update an annotation on `ExternalSecret` (for example `force-sync=<timestamp>`). Workloads
  consuming secrets via environment variables require a pod restart to pick up new values.
- **Fail-safe when OpenBao is unavailable** (sealed, unreachable, or role revoked): `ExternalSecret`
  reports `Ready=False` (`SecretSyncedError`), while **already-synced Kubernetes Secrets retain
  their last synced data** and are never cleared or deleted. Once OpenBao becomes healthy and
  accessible again, sync resumes automatically.
- **Garbage collection**: with `creationPolicy: Owner`, deleting the `ExternalSecret` deletes its
  managed Kubernetes `Secret`.
