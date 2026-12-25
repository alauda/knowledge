---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - '4.2'
  - '4.4'
  - '4.5'
id: KB261200016
sourceSHA: 49b530c3d325f953039d35a437f86683e7404f7c1c623b0b84e1a203b624c242
---

# 如何使用外部秘密操作器同步 OpenBao 的秘密

## 架构

OpenBao 与 HashiCorp Vault 在网络和 API 上兼容，因此 **外部秘密操作器 (ESO)**
通过其原生 **`vault` 提供程序** 连接到 OpenBao，使用 Kubernetes ServiceAccount 令牌
进行身份验证 — 无需额外的插件或适配器。

```text
应用程序 Pod ──读取──► Kubernetes 秘密（由 ESO 创建和同步）
                                 ▲
                       ExternalSecret（选择密钥和目标秘密）
                                 │
                       SecretStore / ClusterSecretStore（提供者：vault）
                                 │  Kubernetes 身份验证（ServiceAccount 令牌）
                                 ▼
                       OpenBao（openbao-active.openbao.svc:8200，KV v2）
```

> OpenBao 默认还部署了其智能体注入器 webhook（`openbao-agent-injector`），用于
> 侧车注入的内存仅秘密。当您希望通过标准 Kubernetes `Secret` 对象将工作负载与 OpenBao 解耦时，ESO 是推荐的集成路径。

相关指南：

- [OpenBao — 安装指南](./OpenBao_Installation_Guide.md)
- [外部秘密操作器 — 安装指南](../external-secrets/External_Secrets_Operator_Installation_Guide.md)
- [如何将外部秘密操作器从 0.14.4 升级到 2.x](../external-secrets/How_to_Upgrade_External_Secrets_Operator_from_0.14_to_2.x.md)

## 先决条件

- **OpenBao**（`v2.7.3`，通道 `alpha`）已初始化并解封（所有 3 个 Raft pod 状态为 `Ready`，因此
  `openbao-active` 具有健康的端点）。
- **外部秘密操作器** 从 OperatorHub 安装（`stable-v2` 通道 `v2.15.0`，API
  `external-secrets.io/v1`），并在命名空间 `external-secrets` 中创建了 `OperatorConfig` CR。
  - 如果您的集群当前运行 ESO `0.14.4`（`alpha` / `stable` 通道），请在下面的 `SecretStore` 和 `ExternalSecret` 示例中将
    `apiVersion: external-secrets.io/v1` 替换为 `external-secrets.io/v1beta1`，或先升级到 `2.15.0`。
- 本地持有的 OpenBao 令牌在 `BAO_ROOT` 中（`read -rs BAO_ROOT`）。

下面的示例将秘密 `demo/db` 从 KV v2 挂载 `apps` 同步到命名空间 `demo`。

## 1. 在 OpenBao 中配置 KV v2、策略和 Kubernetes 身份验证

使用标准输入传递令牌和秘密值，以便敏感值不会出现在 `kubectl` 进程
参数中：

```bash
bao_exec() {
  printf '%s\n' "$BAO_ROOT" | kubectl -n openbao exec -i openbao-0 -c openbao -- \
    sh -c "read -r T; export BAO_TOKEN=\"\$T\"; $1"
}
```

> 对备用 pod `openbao-0` 的请求会透明地转发到 Raft 领导者。

1. **启用 KV v2 并写入示例秘密**：
   ```bash
   bao_exec 'bao secrets enable -path=apps kv-v2'
   read -rs DB_PASS && echo
   printf '%s\n%s' "$BAO_ROOT" "$DB_PASS" | kubectl -n openbao exec -i openbao-0 -c openbao -- \
     sh -c 'read -r T; BAO_TOKEN="$T" bao kv put -mount=apps demo/db password=-'
   ```
2. **启用 Kubernetes 身份验证**（捆绑的图表授予 OpenBao `system:auth-delegator` 以调用
   Kubernetes `TokenReview` 以获取本地 ServiceAccounts）：
   ```bash
   bao_exec 'bao auth enable kubernetes'
   bao_exec 'bao write auth/kubernetes/config kubernetes_host=https://kubernetes.default.svc'
   ```
3. **创建一个最小权限读取策略**，作用于 `apps/data/demo/*`：
   ```bash
   printf '%s\n%s\n' "$BAO_ROOT" 'path "apps/data/demo/*" { capabilities = ["read"] }' \
     | kubectl -n openbao exec -i openbao-0 -c openbao -- \
       sh -c 'read -r T; BAO_TOKEN="$T" bao policy write demo-read -'
   ```
4. **绑定一个 Kubernetes 角色**，仅允许命名空间 `demo` 中的 ServiceAccount `eso-reader`：
   ```bash
   bao_exec 'bao write auth/kubernetes/role/demo-read bound_service_account_names=eso-reader bound_service_account_namespaces=demo policies=demo-read ttl=10m'
   ```

## 2. 创建 `ServiceAccount`、`SecretStore` 和 `ExternalSecret`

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

注意：

- 始终将 `server` 指向 **`openbao-active`**，以便请求命中活动的 Raft 领导者。
- 对于跨多个应用程序命名空间的集群范围共享，将 `SecretStore` 替换为
  `ClusterSecretStore`，指定 `serviceAccountRef.namespace`，并在 OpenBao 角色的 `bound_service_account_namespaces` 中列出允许的命名空间。
- 如果在 OpenBao 上启用了 TLS，请将 `server` 更改为 `https://...` 并提供 `caProvider` 或
  `caBundle`。

## 3. 验证同步并执行负面身份验证检查

```bash
kubectl -n demo get secretstore openbao
kubectl -n demo get externalsecret db-credentials
kubectl -n demo get secret db-credentials -o jsonpath='{.metadata.ownerReferences[0].kind}{"\n"}'
```

预期：`SecretStore` 报告 `READY=True`，`ExternalSecret` 报告 `READY=True` /
`STATUS=SecretSynced`，并且秘密的拥有者是 `ExternalSecret`。

在生产上线之前推荐的负面验证：暂时将 `SecretStore` 指向一个不存在的角色名称，并确认存储过渡到 `Ready=False` — 验证角色身份验证是强制执行的，而不是被绕过。

## 操作说明

- **秘密轮换**：OpenBao 中的更新在 `refreshInterval` 内传播。要触发立即
  重新同步，请更新 `ExternalSecret` 上的注释（例如 `force-sync=<timestamp>`）。通过环境变量消费秘密的工作负载需要重新启动 pod 以获取新值。
- **当 OpenBao 不可用时的故障安全**（已封闭、无法访问或角色被撤销）：`ExternalSecret`
  报告 `Ready=False`（`SecretSyncedError`），而 **已同步的 Kubernetes 秘密保留其
  最后同步的数据**，并且永远不会被清除或删除。一旦 OpenBao 变得健康且可访问，同步将自动恢复。
- **垃圾收集**：使用 `creationPolicy: Owner`，删除 `ExternalSecret` 将删除其
  管理的 Kubernetes `Secret`。
