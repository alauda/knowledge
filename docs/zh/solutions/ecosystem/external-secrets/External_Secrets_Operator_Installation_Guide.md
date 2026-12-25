---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - '4.1'
  - '4.2'
  - '4.3'
  - '4.4'
  - '4.5'
id: KB261000005
sourceSHA: b1a9f69a44783ebdc411a4ab55d194e5856d51ed06e6123d3d7bd6e582f582e5
---

<!--
  Authoring model (oss-operator-factory): 本指南由人工手动编写一次。在后续的
  External Secrets Operator 版本中，只有下面用 `factory:auto:*` 标记的部分会
  被工厂管道更新（版本、支持的版本、已知限制）。
  请勿手动编辑 factory:auto 块内部 — 这些内容是从 component.yaml /
  发布证据中重新生成的。标记外的文字由人工维护，并在版本间保留。
-->

# External Secrets Operator — 安装指南

## 概述

**External Secrets Operator** (ESO) 是开源的
[External Secrets Operator](https://external-secrets.io/)，一个 CNCF 项目，已在 Alauda Cloud
市场上列出，并可以从 ACP OperatorHub 安装。该软件包是社区发布；其
代码和镜像未经过修改。

ESO 从外部秘密存储中读取秘密，并将其写入普通的 Kubernetes Secrets，
然后保持同步。应用程序继续使用 Kubernetes Secret；其值本身存储在
您的安全团队已经运行的存储中：

- **HashiCorp Vault**、AWS Secrets Manager / Parameter Store、Google Secret Manager、Azure Key Vault，
  以及许多其他提供商。
- **另一个 Kubernetes 命名空间或集群**，通过 `kubernetes` 提供程序。

您通过两个资源描述同步：

| 资源                                                               | 说明                                                         |
| ------------------------------------------------------------------ | ------------------------------------------------------------ |
| `SecretStore`（一个命名空间）/ `ClusterSecretStore`（整个集群） | **从哪里**读取，以及如何进行身份验证                        |
| `ExternalSecret`                                                   | **读取什么**，以及将其写入哪个 Kubernetes Secret            |

### 支持的版本

<!-- factory:auto:supported-versions BEGIN -->

| 项目                                                         | 版本                                                                                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| 渠道 `stable-v2`（2.x 线，推荐用于新安装）                 | `v2.15.0`（ACP `4.2`、`4.3`、`4.4`、`4.5`、`amd64` / `arm64`、IPv4、API `external-secrets.io/v1`）             |
| 渠道 `alpha` / `stable`（0.14 线）                          | `v0.14.4`（ACP `4.1`、`4.2`、`4.3`、`4.4`、`4.5`、`amd64` / `arm64`、IPv4、API `external-secrets.io/v1beta1`） |
| 许可证                                                       | Apache-2.0                                                                                                    |

<!-- factory:auto:supported-versions END -->

## 先决条件

- 一个支持上述版本的 ACP 集群，并具有 `cluster-admin` 访问权限。
- 集群的 OperatorHub 中可用的 **External Secrets Operator** 插件。如果尚未上传，管理员可以使用 `violet` CLI 推送：
  ```bash
  violet push external-secrets-operator.<version>.tgz \
    --platform-address="https://<acp-console>" \
    --platform-username="<user>" --platform-password="<password>" \
    --clusters="<target-cluster>"
  ```
- `kubectl` 配置为指向目标集群。
- **每个集群只能有一个 ESO。** 请勿在现有的 External Secrets Operator 安装旁边安装第二个副本。如果要从 `0.14.4` 升级到 `2.15.0`，请遵循 [如何将 External Secrets Operator 从 0.14.4 升级到 2.x](./How_to_Upgrade_External_Secrets_Operator_from_0.14_to_2.x.md)。

## 安装 Operator

1. 在 ACP 控制台中，转到 **管理员 > 市场 > OperatorHub**，选择目标集群，找到 **External Secrets Operator**，然后点击 **安装**。
2. 选择通道 **`stable-v2`** 以安装 `2.15.0`（ACP `4.2–4.5`，推荐用于新安装），或者如果目标是 `0.14.4`（ACP `4.1`），则选择 `alpha` / `stable`，并保持 **集群** 安装模式（所有命名空间）。对于 **安装位置**，建议的命名空间是 **`external-secrets`**。
3. 确认安装。

安装 Operator 并不会立即启动 ESO。ESO 本身是通过 `OperatorConfig`
资源部署的 — 每个集群一个，在 Operator 的命名空间中：

```yaml
apiVersion: operator.external-secrets.io/v1alpha1
kind: OperatorConfig
metadata:
  name: cluster
  namespace: external-secrets
spec: {}
```

```bash
kubectl apply -f operatorconfig.yaml
```

`spec: {}` 保持出厂默认值，这是推荐的起始点：它们通过 Pod 安全性 `restricted` 配置文件，并固定插件携带的镜像，因此它们也适用于隔离集群。

### 验证安装

```bash
kubectl -n external-secrets get csv | grep external-secrets-operator
kubectl -n external-secrets get operatorconfigs.operator.external-secrets.io cluster \
  -o jsonpath='{.status.conditions[?(@.type=="Deployed")].status}{"\n"}'
kubectl -n external-secrets get deploy
```

始终使用完整名称 `operatorconfigs.operator.external-secrets.io`：ACP 上的其他组件
（例如 Ceph CSI 驱动程序）也定义了一个名为 `OperatorConfig` 的类型，裸 `kubectl get operatorconfig` 可能会显示其中一个。

预期结果：

- 安装的 CSV（`external-secrets-operator.v2.15.0` 对于 `stable-v2`，或 `v0.14.4` 对于
  `alpha` / `stable`）达到阶段 `Succeeded`；
- `OperatorConfig` 报告为 `True`；
- 四个部署已准备就绪：Operator（`external-secrets-operator-controller-manager`）和 ESO
  本身（`cluster-external-secrets`、`cluster-external-secrets-webhook`、
  `cluster-external-secrets-cert-controller`）。

ESO 服务整个集群：您在应用程序的命名空间中创建 `SecretStore` 和 `ExternalSecret` 资源，而不是在 `external-secrets` 中。

## 快速开始：从另一个命名空间复制一个 Secret

此示例不需要外部系统：它使用 ESO 的 `kubernetes` 提供程序从一个命名空间（`eso-source`）读取一个 Secret，并将其写入另一个命名空间（`eso-demo`）。这是查看 ESO 从头到尾工作的最快方法。

### 1. 一个源 Secret，以及一个可以读取它的身份

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: eso-source
---
apiVersion: v1
kind: Namespace
metadata:
  name: eso-demo
---
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
  namespace: eso-source
type: Opaque
stringData:
  password: change-me
---
# ESO 用于读取 eso-source 的身份：一个在 eso-demo 中的 ServiceAccount ...
apiVersion: v1
kind: ServiceAccount
metadata:
  name: eso-reader
  namespace: eso-demo
---
# ... 被允许读取 eso-source 中的 Secrets，且没有其他权限。
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: eso-reader
  namespace: eso-source
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: eso-reader
  namespace: eso-source
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: eso-reader
subjects:
  - kind: ServiceAccount
    name: eso-reader
    namespace: eso-demo
```

### 2. 存储和 ExternalSecret

> 下面的示例使用 `apiVersion: external-secrets.io/v1`（通道 `stable-v2`，`2.15.0`）。如果
> 运行 `0.14.4`（`alpha` / `stable`），请使用 `apiVersion: external-secrets.io/v1beta1`。

```yaml
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: source-namespace
  namespace: eso-demo
spec:
  provider:
    kubernetes:
      remoteNamespace: eso-source
      server:
        url: https://kubernetes.default.svc
        caProvider:
          type: ConfigMap
          name: kube-root-ca.crt
          key: ca.crt
      auth:
        serviceAccount:
          name: eso-reader
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: db-credentials
  namespace: eso-demo
spec:
  refreshInterval: 1m
  secretStoreRef:
    kind: SecretStore
    name: source-namespace
  target:
    name: db-credentials
    creationPolicy: Owner
  data:
    - secretKey: password
      remoteRef:
        key: db-credentials
        property: password
```

### 3. 检查结果

```bash
kubectl -n eso-demo get secretstore source-namespace
kubectl -n eso-demo get externalsecret db-credentials
kubectl -n eso-demo get secret db-credentials -o jsonpath='{.data.password}' | base64 -d; echo
```

预期结果：存储显示 `Valid` 和 `Ready=True`，ExternalSecret 显示 `SecretSynced` 和
`Ready=True`，最后一条命令打印 `change-me`。

更改源后，副本将在 `refreshInterval` 内跟随：

```bash
kubectl -n eso-source create secret generic db-credentials \
  --from-literal=password=rotated --dry-run=client -o yaml | kubectl apply -f -
```

## 从 HashiCorp Vault 读取秘密

对于每个外部存储，模式是相同的：一个带有该提供程序身份验证的 `SecretStore`，以及命名密钥的 `ExternalSecret`。此示例从 Vault 读取 KV 版本 2 的秘密，使用 Kubernetes 身份验证方法进行身份验证，因此在集群中不存储 Vault 令牌。

### 在 Vault 端

使用 Vault 管理员令牌（`VAULT_ADDR` 指向您的 Vault）运行以下命令：

```bash
# 让 Vault 验证来自此集群的 Kubernetes ServiceAccount 令牌。
vault auth enable kubernetes
vault write auth/kubernetes/config kubernetes_host=https://<cluster-api-server>:6443

# 对一个路径的只读访问。
vault policy write eso-read - <<'EOF'
path "secret/data/app/*" { capabilities = ["read"] }
EOF

# 将该策略绑定到一个命名空间中的一个 ServiceAccount。
vault write auth/kubernetes/role/eso-demo \
  bound_service_account_names=eso-vault \
  bound_service_account_namespaces=eso-demo \
  policies=eso-read ttl=10m

# 一个要读取的秘密。
vault kv put -mount=secret app/db password=change-me
```

Vault 调用集群的 TokenReview API 来验证 ESO 提供的 ServiceAccount 令牌。如果 Vault
在集群外部运行，请参阅 Vault 文档中的
[Kubernetes 身份验证](https://developer.hashicorp.com/vault/docs/auth/kubernetes) 以获取您的设置所需的审核
令牌和 CA 选项。

### 在集群端

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: eso-vault
  namespace: eso-demo
---
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: vault
  namespace: eso-demo
spec:
  provider:
    vault:
      server: https://vault.example.com:8200
      path: secret
      version: v2
      auth:
        kubernetes:
          mountPath: kubernetes
          role: eso-demo
          serviceAccountRef:
            name: eso-vault
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: app-db
  namespace: eso-demo
spec:
  refreshInterval: 1m
  secretStoreRef:
    kind: SecretStore
    name: vault
  target:
    name: app-db
    creationPolicy: Owner
  data:
    - secretKey: password
      remoteRef:
        key: app/db
        property: password
```

将 `server` 替换为您的 Vault 地址。如果 Vault 的证书未由公共 CA 签名，请在 `spec.provider.vault.caProvider` 下添加其 CA（一个 ConfigMap 或 Secret，包含 CA 证书）。

以与快速开始相同的方式检查：存储达到 `Ready=True`，ExternalSecret 达到
`SecretSynced`，Secret `app-db` 持有来自 Vault 的值。

如果 Vault 后来拒绝 ESO（例如角色被删除），ExternalSecret 将变为
`Ready=False`，原因是 `SecretSyncedError`，而 Kubernetes Secret **保持其最后的值** —
它不会被清空或删除。一旦恢复访问，它会赶上。

## 升级

`2.x` 线（`v2.15.0`）在其自己的 **`stable-v2`** 通道中发布，与 `0.14.4`
（`alpha` / `stable`）分开。处于 `0.14.4` 的集群 **永远不会** 自动升级到 `2.x`，因为
`2.x` 删除了 `v1beta1` 并移除了核心资源上的 `v1alpha1`（`SecretStore`、`ClusterSecretStore`、
`ExternalSecret`、`ClusterExternalSecret`）。

请参阅 [如何将 External Secrets Operator 从 0.14.4 升级到 2.x](./How_to_Upgrade_External_Secrets_Operator_from_0.14_to_2.x.md)
以获取强制性的预飞行检查、API 版本迁移（`v1beta1` → `v1`）、通道切换步骤
和升级后的验证。

- **从 `0.10.7` 升级**：直接从 `0.10.7` 的升级连续性已被淘汰且未经验证；
  在 `v2.15.0`（`stable-v2`）或 `v0.14.4`（`alpha`）上进行全新安装是支持的。

## 已知限制

<!-- factory:auto:known-limitations BEGIN -->

- **每个集群只能有一个 ESO。** 创建一个 `OperatorConfig`，并且不要从其他
  来源安装 ESO 与此 Operator 并存。
- **通道 `stable-v2`（`2.15.0`）的 API 更改**：`SecretStore`、`ClusterSecretStore`、
  `ExternalSecret` 和 `ClusterExternalSecret` 仅提供 **`external-secrets.io/v1`**。
  `v1beta1` 不再提供（`served: false`），并且 `v1alpha1` 被移除；仍在使用这些
  API 版本的清单将无法应用。（`PushSecret` 和生成器仍为 `v1alpha1`，且 `PushSecret`
  删除 `template.engineVersion: v1`。）
- **从 `0.14.4` 升级到 `2.15.0` 是自愿的且单向的**：在迁移到 `2.15.0` 后不支持降级/回滚。
- **社区支持（S0）**：对于此软件包没有 CVE 修复承诺。上游仅维护其
  最新的小版本。
- **Bitwarden Secrets Manager** 提供程序不可用：其 SDK 服务器组件已禁用，
  因为其镜像不属于插件的一部分。
- 在 `0.14.4`（`alpha` / `stable`）上，安装后立即通过 `v1alpha1` 读取 `ExternalSecret`
  可能会短暂失败，直到转换 webhook 证书准备就绪（`v1beta1` 不受影响）。

<!-- factory:auto:known-limitations END -->

## 卸载

1. 删除您不再需要的 `ExternalSecret`、`SecretStore` 和 `ClusterSecretStore` 资源。
   使用 `creationPolicy: Owner` 创建的 Kubernetes Secret 将与其
   ExternalSecret 一起删除 — 如果应用程序仍需要该 Secret，请保留 ExternalSecret。
2. 删除 `OperatorConfig`，这将移除 ESO 本身：
   ```bash
   kubectl -n external-secrets delete operatorconfigs.operator.external-secrets.io cluster
   ```
3. 从 OperatorHub 卸载 **External Secrets Operator**。

资源定义（CRD）在卸载后仍保留在集群中，以便移除 Operator 时不会意外删除您的 ExternalSecrets 或它们拥有的 Secrets。仅在您确定没有这些类型的资源剩余时才删除它们：

```bash
kubectl get crd -o name | grep -E 'external-secrets\.io$'
```

## 常见问题解答

**如果外部存储不可访问，Kubernetes Secret 会被删除吗？**
不会。ExternalSecret 报告 `Ready=False`，原因是 `SecretSyncedError`，而 Secret 保持其
最后同步的值，直到存储再次可访问。

**存储中的更改多快会到达 Secret？**
在 ExternalSecret 的 `refreshInterval` 内（示例中为 `1m`）。将 `refreshInterval: 0` 设置为
仅同步一次并且不再刷新。

**多个命名空间可以共享一个存储吗？**
可以：使用 `ClusterSecretStore` 代替 `SecretStore`。它具有相同的 `spec.provider`，并且
任何命名空间中的 `ExternalSecret` 通过 `secretStoreRef.kind: ClusterSecretStore` 引用它。

**提供程序和选项的完整列表在哪里？**
在上游文档中：<https://external-secrets.io/latest/>（或 <https://external-secrets.io/v0.14.4/> 针对 `0.14` 线）。
