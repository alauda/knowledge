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
id: KB261200014
---

# How to Configure Offline Unseal for OpenBao

## Why OpenBao Must Be Unsealed

OpenBao stores all secrets encrypted inside its Raft persistent volumes (`data-openbao-0..2`). When
an OpenBao server container starts, the process enters the **sealed** state: it knows where the
encrypted storage lives, but does not hold the root key in memory to decrypt it. While sealed, the
readiness probe (`bao status`) returns exit code `2` and the pod remains **NotReady** (excluded from
client traffic on `openbao-active`). **Unsealing** provides that root key to the running process.

## Comparison of Offline Unseal Options

| Feature | **Shamir (Default)** | **`static` Seal (Optional, Manual Opt-In)** |
|---|---|---|
| Root key protection | Split into `N` key shares (default `5`); any `M` shares (default `3`) reconstruct the root key | One 32-byte AES-256-GCM key passed via file (`file://`) or environment variable (`env://`) |
| Behavior after pod restart | **Remains sealed**; requires `M` holders to run `bao operator unseal` | **Auto-unseals** automatically on startup |
| External dependency | None | None (requires a trusted place to store the 32-byte key) |
| Primary operational trade-off | Operational effort on restarts/upgrades; unrecoverable if fewer than `M` shares remain | Anyone who can read the static key can decrypt all OpenBao data |
| Recommended use case | Default for production security where human quorum control is desired | Environments with an external trust root, or teams explicitly accepting the Kubernetes Secret risk below |

> Note: `transit` auto-unseal (relying on another already-unsealed OpenBao/Vault cluster) is
> documented upstream but not end-to-end verified in this package. HSM (`pkcs11`) and cloud KMS
> plugins are external plugins since OpenBao `2.7.0` and are not bundled.

Related guides:

- [OpenBao — Installation Guide](./OpenBao_Installation_Guide.md)
- [How to Sync Secrets from OpenBao with External Secrets Operator](./How_to_Sync_Secrets_from_OpenBao_with_External_Secrets_Operator.md)

## Option 1: Shamir Unseal (Default)

No `seal` block is required in the `OpenBao` custom resource; Shamir is active by default.

- **Initialize once**:
  ```bash
  kubectl -n openbao exec -ti openbao-0 -c openbao -- \
    bao operator init -key-shares=5 -key-threshold=3
  ```
- **When unsealing is required**: after initial initialization and after **every** pod restart
  (pod eviction, node drain, OOM, configuration roll, or operator upgrade).
- **Unseal one pod** (interactive prompt prevents shares from appearing in shell history):
  ```bash
  for i in 1 2 3; do
    kubectl -n openbao exec -ti <pod-name> -c openbao -- bao operator unseal
  done
  ```
  If an incorrect share is entered mid-sequence, clear partial progress with `bao operator unseal -reset`.
- **Availability during maintenance**: 3-node Raft remains healthy when at least 2 unsealed pods are
  running. Restart **only one pod at a time** (standby pods first, active leader last) and verify
  `bao operator raft list-peers` shows 3 healthy voters before moving to the next pod.
- **Key storage and rotation**: store shares offline across independent custodians — never inside a
  Kubernetes Secret, ticket, chat history, or Git. To rotate unseal keys in OpenBao `2.7.x`,
  authenticate with a valid `BAO_TOKEN` and run `bao operator rotate-keys` (the legacy `rekey`
  subcommand was removed upstream and returns HTTP `405`).

## Option 2: `static` Seal (Read Security Warning First)

> **Security Warning**
>
> 1. Upstream OpenBao recommends `static` seal **only** when another trusted external secret root
>    exists in the environment and you intentionally anchor OpenBao's trust chain to it.
> 2. If you place the 32-byte `static` key inside a Kubernetes `Secret` in the same cluster, **all**
>    confidentiality of OpenBao's stored secrets is reduced to the confidentiality of that Kubernetes
>    `Secret`: anyone with read access to Secrets in the `openbao` namespace, cluster-admins, or
>    anyone able to read etcd or etcd snapshots can decrypt every OpenBao secret.
> 3. **Kubernetes etcd encryption at rest is outside this package's scope** and is not guaranteed to
>    be enabled on ACP clusters by default. Confirm etcd encryption, etcd backup ACLs, and namespace
>    Secret RBAC with your cluster administrator before using `static` seal.
> 4. If these requirements cannot be met, keep **Shamir**.

### Configure `static` Seal on a New Cluster

1. Generate a 32-byte key, store it as a Kubernetes Secret, and shred the local file immediately:
   ```bash
   openssl rand -out unseal-1.key 32
   kubectl -n openbao create secret generic openbao-static-seal --from-file=unseal-1.key=unseal-1.key
   shred -u unseal-1.key
   ```
2. Mount the Secret into the server containers and declare the `seal "static"` stanza in
   `spec.server.ha.raft.config` (preserving the complete `listener`, 3-peer `storage "raft"`, and
   `service_registration "kubernetes"` blocks, and **never** setting `disable_mlock`):
   ```yaml
   apiVersion: openbao-operator.alauda.io/v1
   kind: OpenBao
   metadata:
     name: openbao
     namespace: openbao
   spec:
     server:
       volumes:
         - name: static-seal
           secret:
             secretName: openbao-static-seal
             defaultMode: 0400
       volumeMounts:
         - name: static-seal
           mountPath: /openbao/static-seal
           readOnly: true
       ha:
         raft:
           config: |
             ui = true

             listener "tcp" {
               tls_disable = 1
               address = "[::]:8200"
               cluster_address = "[::]:8201"
             }

             storage "raft" {
               path = "/openbao/data"
               retry_join {
                 leader_api_addr = "http://openbao-0.openbao-internal:8200"
               }
               retry_join {
                 leader_api_addr = "http://openbao-1.openbao-internal:8200"
               }
               retry_join {
                 leader_api_addr = "http://openbao-2.openbao-internal:8200"
               }
             }

             seal "static" {
               current_key_id = "unseal-1"
               current_key    = "file:///openbao/static-seal/unseal-1.key"
             }

             service_registration "kubernetes" {}
   ```
   > Replace `openbao-0..2.openbao-internal` if you named your `OpenBao` resource something other
   > than `openbao`.
3. With auto-unseal enabled, `bao operator init` produces **Recovery Keys** instead of unseal keys
   (used for `generate-root`, not unsealing). Store recovery keys offline as well.
4. **Key rotation**: keep the old key as `previous_key_id` / `previous_key` and place the new key in
   `current_key_id` / `current_key`. Always give a rotated key a distinct `*_key_id`.

### Migrating Existing Shamir Clusters (`-migrate`)

Switching an already-initialized Shamir cluster to `static` seal requires **seal migration**: rolling
pods one at a time with the new configuration and running `bao operator unseal -migrate` per upstream
[Seal concepts documentation](https://openbao.org/docs/concepts/seal/). Back up Raft first
(`bao operator raft snapshot save`) and rehearse in a non-production environment before migrating
production data (seal migration has not been end-to-end validated in this package).
