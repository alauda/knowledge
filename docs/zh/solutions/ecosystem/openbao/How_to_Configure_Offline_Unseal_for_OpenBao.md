---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - '4.2'
  - '4.4'
  - '4.5'
id: KB261200014
sourceSHA: 736be798fc00fbfd2a8049275c5914cbba5e2a5d5d5eef2718b828007e1b34a7
---

# 如何为 OpenBao 配置离线解封

## 为什么 OpenBao 必须解封

OpenBao 将所有秘密存储在其 Raft 持久卷中（`data-openbao-0..2`），并进行加密。当 OpenBao 服务器容器启动时，进程进入 **密封** 状态：它知道加密存储的位置，但在内存中不持有解密所需的根密钥。在密封状态下，准备就绪探针（`bao status`）返回退出代码 `2`，并且 pod 保持 **NotReady**（在 `openbao-active` 中排除客户端流量）。**解封** 提供了运行进程所需的根密钥。

## 离线解封选项比较

| 特性                           | **Shamir（默认）**                                                                 | **`static` 密封（可选，手动选择）**                                                                  |
| ------------------------------ | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| 根密钥保护                     | 分成 `N` 个密钥份额（默认 `5`）；任何 `M` 份额（默认 `3`）可以重构根密钥          | 通过文件（`file://`）或环境变量（`env://`）传递的一个 32 字节 AES-256-GCM 密钥                     |
| pod 重启后的行为               | **保持密封**；需要 `M` 个持有者运行 `bao operator unseal`                        | **自动解封**，在启动时自动解封                                                                     |
| 外部依赖                       | 无                                                                                 | 无（需要一个可信的地方存储 32 字节密钥）                                                            |
| 主要操作权衡                   | 重启/升级时的操作努力；如果少于 `M` 个份额则无法恢复                             | 任何能够读取静态密钥的人都可以解密所有 OpenBao 数据                                               |
| 推荐使用场景                   | 生产安全的默认设置，适合需要人工法定控制的场景                                   | 具有外部信任根的环境，或明确接受以下 Kubernetes Secret 风险的团队                                   |

> 注意：`transit` 自动解封（依赖于另一个已解封的 OpenBao/Vault 集群）在上游文档中有说明，但在本包中未经过端到端验证。HSM（`pkcs11`）和云 KMS 插件自 OpenBao `2.7.0` 起为外部插件，并未捆绑在一起。

相关指南：

- [OpenBao — 安装指南](./OpenBao_Installation_Guide.md)
- [如何将 OpenBao 的秘密与外部秘密操作员同步](./How_to_Sync_Secrets_from_OpenBao_with_External_Secrets_Operator.md)

## 选项 1：Shamir 解封（默认）

在 `OpenBao` 自定义资源中不需要 `seal` 块；Shamir 默认处于活动状态。

- **初始化一次**：
  ```bash
  kubectl -n openbao exec -ti openbao-0 -c openbao -- \
    bao operator init -key-shares=5 -key-threshold=3
  ```
- **需要解封时**：在初始初始化后以及 **每次** pod 重启后（pod 驱逐、节点排空、OOM、配置回滚或操作员升级）。
- **解封一个 pod**（交互提示防止份额出现在 shell 历史中）：
  ```bash
  for i in 1 2 3; do
    kubectl -n openbao exec -ti <pod-name> -c openbao -- bao operator unseal
  done
  ```
  如果在序列中输入了错误的份额，请使用 `bao operator unseal -reset` 清除部分进度。
- **维护期间的可用性**：当至少有 2 个已解封的 pod 正在运行时，3 节点 Raft 保持健康。每次 **仅重启一个 pod**（先重启备用 pod，最后重启活动领导者），并验证 `bao operator raft list-peers` 显示 3 个健康的投票者，然后再移动到下一个 pod。
- **密钥存储和轮换**：将份额离线存储在独立的保管人之间 — 永远不要存储在 Kubernetes Secret、票据、聊天记录或 Git 中。要在 OpenBao `2.7.x` 中轮换解封密钥，请使用有效的 `BAO_TOKEN` 进行身份验证并运行 `bao operator rotate-keys`（遗留的 `rekey` 子命令已在上游删除并返回 HTTP `405`）。

## 选项 2：`static` 密封（请先阅读安全警告）

> **安全警告**
>
> 1. 上游 OpenBao 仅在环境中存在另一个可信的外部秘密根时，才推荐使用 `static` 密封，并且您有意将 OpenBao 的信任链锚定到它。
> 2. 如果您将 32 字节的 `static` 密钥放置在同一集群的 Kubernetes `Secret` 中，**所有** OpenBao 存储秘密的机密性将降低到该 Kubernetes `Secret` 的机密性：任何具有读取 `openbao` 命名空间中 Secrets 的权限的用户、集群管理员，或任何能够读取 etcd 或 etcd 快照的人都可以解密每个 OpenBao 秘密。
> 3. **Kubernetes etcd 静态加密不在本包的范围内**，并且默认情况下不保证在 ACP 集群上启用。使用 `static` 密封之前，请与您的集群管理员确认 etcd 加密、etcd 备份 ACL 和命名空间 Secret RBAC。
> 4. 如果无法满足这些要求，请保持 **Shamir**。

### 在新集群上配置 `static` 密封

1. 生成一个 32 字节的密钥，将其存储为 Kubernetes Secret，并立即销毁本地文件：
   ```bash
   openssl rand -out unseal-1.key 32
   kubectl -n openbao create secret generic openbao-static-seal --from-file=unseal-1.key=unseal-1.key
   shred -u unseal-1.key
   ```
2. 将 Secret 挂载到服务器容器中，并在 `spec.server.ha.raft.config` 中声明 `seal "static"` 段（保留完整的 `listener`、3 个对等体的 `storage "raft"` 和 `service_registration "kubernetes"` 块，并 **永远** 不要设置 `disable_mlock`）：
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
   > 如果您将 `OpenBao` 资源命名为其他名称，请替换 `openbao-0..2.openbao-internal`。
3. 启用自动解封后，`bao operator init` 生成 **恢复密钥** 而不是解封密钥（用于 `generate-root`，而不是解封）。恢复密钥也要离线存储。
4. **密钥轮换**：将旧密钥保留为 `previous_key_id` / `previous_key`，并将新密钥放入 `current_key_id` / `current_key`。始终为轮换的密钥分配一个不同的 `*_key_id`。

### 迁移现有 Shamir 集群（`-migrate`）

将已初始化的 Shamir 集群切换到 `static` 密封需要 **密封迁移**：逐个滚动 pod，使用新配置并根据上游 [密封概念文档](https://openbao.org/docs/concepts/seal/) 运行 `bao operator unseal -migrate`。首先备份 Raft（`bao operator raft snapshot save`），并在非生产环境中进行演练，然后再迁移生产数据（密封迁移在本包中未经过端到端验证）。
