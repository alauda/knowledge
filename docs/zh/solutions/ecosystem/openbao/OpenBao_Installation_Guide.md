---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - '4.2'
  - '4.4'
  - '4.5'
id: KB261200015
sourceSHA: 84abd5849925eb9e2d3d42ab3340f6db6fcd3d703aef1b72f8c567a4a4e2a3ad
---

<!--
  Authoring model (oss-operator-factory): this guide is authored ONCE by hand. On later
  OpenBao releases, only the slots fenced with `factory:auto:*` markers below are updated
  from component metadata and release evidence. Prose outside the markers is preserved across releases.
-->

# OpenBao — 安装指南

## 概述

**OpenBao** 是一个由 OpenSSF 托管的开源秘密管理器，源自 HashiCorp Vault
([OpenBao](https://openbao.org/))。它提供集中式秘密存储（版本化 KV v2）、动态凭证、PKI 证书颁发和传输加密即服务，通过统一的 API 提供细粒度的 ACL 策略和审计日志。

此软件包以 **社区支持 (S0)** 级别提供：它打包了未修改的上游 OpenBao 发布和官方 Helm Chart，没有 CVE 修复服务水平协议或自定义功能开发。修复跟随上游社区发布。

```text
OperatorHub 安装 (openbao-operator, channel: alpha)
  └─ OpenBao CR "openbao" (namespace: openbao, API: openbao-operator.alauda.io/v1)
       ├─ StatefulSet: openbao-0 / openbao-1 / openbao-2   (3 节点 Raft HA, 每个 10 GiB PVC)
       │    ├─ Service openbao-active    :8200  ◄── 客户端 & 外部秘密操作员 (Vault 提供者)
       │    ├─ Service openbao-internal  :8200  ◄── Raft 对等流量 & retry_join
       │    └─ Service openbao-ui        :8200  ◄── web UI
       └─ Deployment: openbao-agent-injector (默认启用，可选侧车注入)
```

相关指南：

- [如何为 OpenBao 配置离线解封](./How_to_Configure_Offline_Unseal_for_OpenBao.md)
- [如何将 OpenBao 的秘密与外部秘密操作员同步](./How_to_Sync_Secrets_from_OpenBao_with_External_Secrets_Operator.md)

### 支持的版本

<!-- factory:auto:supported-versions BEGIN -->

| 项目                                      | 版本                                      |
| ----------------------------------------- | -------------------------------------------- |
| ACP                                       | 4.2, 4.4, 4.5                                |
| 架构                                     | amd64 (x86_64), arm64                       |
| 网络                                     | IPv4                                         |
| OpenBao (捆绑包 / 软件包)                | v2.7.3 (`openbao-operator`, channel `alpha`) |
| OpenBao 服务器 / 智能体                  | 2.7.3 (`openbao-helm` 0.30.8)                |
| 智能体注入器 (`vault-k8s`)                | 1.7.6 (默认启用)                           |
| CSI 提供者 (`openbao-csi-provider`)      | 2.0.3 (可选启用)                             |
| 快照智能体 (`openbao-snapshot-agent`)    | 0.4.5 (可选启用)                             |
| 许可证                                   | MPL-2.0                                      |

<!-- factory:auto:supported-versions END -->

## 先决条件

- 一个具有 **4.2, 4.4 或 4.5** 版本的 ACP 集群 (`amd64` 或 `arm64`)，并具有 `cluster-admin` 访问权限。
- **至少 3 个可调度的工作节点**：默认的 Raft HA 拓扑强制要求 pod 反亲和性（`每个节点一个服务器 pod`）。在少于 3 个节点的情况下，第三个 pod 将保持 `Pending` 状态。
- 一个支持 `ReadWriteOnce` 卷的 **默认 `StorageClass`**（或计划明确设置 `spec.server.dataStorage.storageClass`）：
  ```bash
  kubectl get storageclass \
    -o jsonpath='{range .items[?(@.metadata.annotations.storageclass\.kubernetes\.io/is-default-class=="true")]}{.metadata.name}{"\n"}{end}'
  ```
- 计划的 **解封密钥持有者**（默认：5 个密钥份额，阈值 3）。丢失解封密钥将使所有加密的 OpenBao 数据无法恢复。
- **OpenBao** 插件包 (`openbao-operator.alpha.<arch>.v2.7.3.tgz`) 可在 OperatorHub 中获得（如有需要，请使用 `violet push` 上传）：
  ```bash
  violet push openbao-operator.alpha.ALL.v2.7.3.tgz \
    --platform-address="https://<acp-console>" \
    --platform-username="<user>" --platform-password="<password>" \
    --clusters="<target-cluster>"
  ```

## 打包组件及默认设置

| 组件                                     | 默认状态         | 备注                                                                                                                                                                                                                                             |
| ----------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| OpenBao 服务器 (3 节点 Raft HA)           | 启用              | 3 个 StatefulSet pod (`openbao-0..2`)，集成 Raft 存储（`retry_join` 预配置为 3 个对等体），每个 10 GiB RWO PVC，`Parallel` pod 启动，`OnDelete` 更新策略，HTTP `:8200` 在集群内部。符合 Pod 安全 `restricted`。 |
| 智能体注入器 (`vault-k8s`)                | **启用**          | 部署 `openbao-agent-injector` + `MutatingWebhookConfiguration`，将仅内存的智能体侧车注入到带注释的 pod 中。如果只使用 ESO，请设置 `spec.injector.enabled: false`。                                                                 |
| 快照智能体 (`openbao-snapshot-agent`)    | 禁用（可选启用）  | 通过 `spec.snapshotAgent.enabled: true` 启用，并配置快照目标（如 S3 端点/桶）和凭证密钥，以调度 Raft 快照 `CronJob`。                                                                  |
| CSI 提供者 (`openbao-csi-provider`)      | 禁用（可选启用）  | 通过 `spec.csi.enabled: true` 启用。需要在集群中预先安装 `secrets-store-csi-driver`，并在 OpenBao 的命名空间中具有非 `restricted` 的 Pod 安全级别（提供者 DaemonSet 使用 `hostPath`）。                                     |

## 安装操作员并部署 OpenBao

1. 在 ACP 控制台中，导航到 **管理员 > 市场 > OperatorHub**，选择目标集群，找到 **OpenBao**，并从 **`alpha`** 渠道以 **AllNamespaces** 模式安装（建议命名空间：**`openbao`**）。
2. 等待 CSV `openbao-operator.v2.7.3` 达到 `Succeeded`：
   ```bash
   kubectl -n openbao get csv | grep openbao-operator
   ```
3. 在 `openbao` 命名空间中创建 **`OpenBao`** 自定义资源 (`openbao-operator.alauda.io/v1`)，命名为 `openbao`。使用默认的 `StorageClass` 和默认设置，空的 `spec` 就足够了：
   ```yaml
   apiVersion: openbao-operator.alauda.io/v1
   kind: OpenBao
   metadata:
     name: openbao
     namespace: openbao
   spec: {}
   ```
   如果您的集群没有默认的 `StorageClass`，请明确指定一个：
   ```yaml
   spec:
     server:
       dataStorage:
         storageClass: <storageclass-name>
   ```
   > 将资源命名为 `openbao` 会生成 `openbao-0..2` pods 和服务 `openbao`、`openbao-active`、`openbao-internal` 和 `openbao-ui`。伴随指南中的示例假设这些名称。
4. 确认所有三个服务器 pod 正在运行（在初始化和解封之前，它们保持 **NotReady** 状态是预期的）：
   ```bash
   kubectl -n openbao get pods -l app.kubernetes.io/instance=openbao
   kubectl -n openbao exec openbao-0 -c openbao -- bao status
   ```

## 初始化和解封

1. 在 `openbao-0` 上 **初始化一次**：
   ```bash
   kubectl -n openbao exec -ti openbao-0 -c openbao -- \
     bao operator init -key-shares=5 -key-threshold=3
   ```
   安全地 **在集群外** 分发 5 个解封密钥和初始根令牌（切勿将它们保存在 Kubernetes Secrets、票据、聊天记录或 Git 中）。
2. 使用 3 个不同的密钥份额 **解封每个 pod**（`bao operator unseal` 在 TTY 上交互提示，以便密钥不会出现在 shell 历史中）：
   ```bash
   for p in openbao-0 openbao-1 openbao-2; do
     for i in 1 2 3; do
       kubectl -n openbao exec -ti "$p" -c openbao -- bao operator unseal
     done
   done
   ```
   `openbao-1` 和 `openbao-2` 通过 `retry_join` 加入 Raft 集群。
3. **验证 3/3 准备就绪和 Raft 法定人数**（通过 stdin 而不是 CLI 参数传递根令牌）：
   ```bash
   kubectl -n openbao get pods -l app.kubernetes.io/instance=openbao
   read -rs BAO_ROOT && echo
   printf '%s\n' "$BAO_ROOT" | kubectl -n openbao exec -i openbao-0 -c openbao -- \
     sh -c 'read -r T; BAO_TOKEN="$T" bao operator raft list-peers'
   ```
   期望 3 个投票者（1 个领导者和 2 个跟随者）。
4. **加强根访问**：配置您的身份验证方法（例如 Kubernetes 身份验证与外部秘密操作员）和策略，然后撤销初始根令牌
   (`bao token revoke -self`)。当需要根访问时，使用解封密钥重建临时令牌，命令为 `bao operator generate-root`。

## 安全性、TLS 和操作

- **默认情况下集群内部使用明文 HTTP**：根据上游 Helm Chart，`tlsDisable` 默认设置为 `true`。要启用 HTTPS TLS，请设置 `spec.global.tlsDisable: false`，通过 `spec.server.volumes` / `spec.server.volumeMounts` 挂载 TLS 证书，并在 `spec.server.ha.raft.config` 中配置 `listener "tcp"` 和 Raft `retry_join` `leader_ca_cert_file`。请注意：在覆盖 `spec.server.ha.raft.config` 时，保持完整的 `storage "raft"` 块（包括所有三个 `retry_join` 条目）和 `service_registration "kubernetes" {}`，以便对等体保持自动加入。
- **不要在 HCL 中设置 `disable_mlock`**：OpenBao `2.0` 中移除了 `mlock` 支持；设置 `disable_mlock = false` 会导致服务器启动失败。
- **审计日志**：OpenBao `2.7.x` 阻止通过 HTTP API 运行时 `bao audit enable` 调用。直接在 `spec.server.ha.raft.config` 中声明 `audit "file"`（可选地使用 `spec.server.auditStorage.enabled: true` 将日志持久化到 `/openbao/audit`）。
- **旋转解封密钥**：使用 `bao operator rotate-keys`（需要有效的 `BAO_TOKEN`）；在 OpenBao `2.7.x` 中移除了传统的未认证 `rekey` 命令。
- **升级和重启 (`OnDelete`)**：每次 pod 重启都会再次封印该 pod。一次 **只重启一个 pod** — 首先重启待命 pod (`openbao-active=false`)，最后重启活动 pod — 并在继续下一个 pod 之前解封并验证 `bao operator raft list-peers` 返回 3 个健康的投票者。
- **备份**：在更改之前使用 `bao operator raft snapshot save <file>` 进行 Raft 快照，并将快照与解封密钥分开存储。

## 已知限制

<!-- factory:auto:known-limitations BEGIN -->

- **默认手动 Shamir 解封**：任何 pod 重启、节点排空或操作员升级都会重新封印重启的 pod，直到解封密钥持有者再次解封它。有关自动解封的权衡，请参见 [如何为 OpenBao 配置离线解封](./How_to_Configure_Offline_Unseal_for_OpenBao.md)。
- **仅支持 IPv4**：在 IPv4 网络上经过验证；IPv6 单栈和双栈监听器行为尚未验证。
- **独立 / 静态封印 TLS 已验证；HA mTLS `retry_join` 和 `transit` 自动解封未验证**：3 节点 Raft HA 对等体之间的 mTLS 和跨集群 `transit` 封印在此软件包中尚未进行端到端测试。
- **PKCS#11 HSM 和云 KMS 外部封印未包含** 在 OpenBao `2.7.3` 服务器映像中（在 `2.7.0` 中移至外部插件上游）。
- **Kubernetes etcd 静态加密** 不在此软件包的范围内。
- **Pod 安全 `restricted` 注意事项**：默认服务器 pods 通过 `restricted`；使用默认智能体注入器的带注释工作负载 pods 必须在 `restricted` 命名空间中配置 `seccompProfile: RuntimeDefault`（或通过 `vault.hashicorp.com/agent-init-json-patch` 注入）；启用可选的 CSI 提供者需要非 `restricted` PSA 以支持 `hostPath`。
- **社区支持 (S0)**：不提供 CVE 修复服务水平协议或自定义增强。

<!-- factory:auto:known-limitations END -->

## 卸载

1. 删除 `OpenBao` 自定义资源：
   ```bash
   kubectl -n openbao delete openbao openbao
   ```
2. 从 OperatorHub 卸载 **OpenBao**（或删除其订阅和 CSV）。
3. 持久卷声明 (`data-openbao-0..2`) **故意保留**，以确保加密的 Raft 数据不会被悄然丢失。重新创建 `OpenBao` CR 会重新附加它们（可以使用原始解封密钥解锁）；仅在不再需要数据时手动删除 PVC。

## 参考

- [OpenBao 官方文档](https://openbao.org/docs/)
- [OpenBao Helm Chart (`openbao-helm`)](https://github.com/openbao/openbao-helm)
- [OpenBao GitHub 仓库](https://github.com/openbao/openbao)
