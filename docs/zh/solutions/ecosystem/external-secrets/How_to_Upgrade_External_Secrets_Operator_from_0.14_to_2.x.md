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
sourceSHA: 52c2800777e6840587b3ffc0f3b795207802cbacf1b1582aaaadd965aab97c8b
---

# 如何将 External Secrets Operator 从 0.14.4 升级到 2.x

本指南描述了如何在 ACP `4.2–4.5` 上将 **External Secrets Operator (ESO)** 从 **`v0.14.4`**（`alpha` / `stable` 渠道）升级到 **`v2.15.0`**（`stable-v2` 渠道），以及如何将清单从 `external-secrets.io/v1beta1` 迁移到 `external-secrets.io/v1`。

## 摘要

| 项目                       | 详情                                                                                                                                                                                         |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 升级方法                   | **显式切换** `Subscription` 的 `spec.channel` 到 `stable-v2`；OLM 在原地升级操作员（`OperatorConfig` 和 Helm 发布保持不变）                                      |
| 自动升级                   | **不支持。** 保持在 `alpha` / `stable` 的订阅不会自动提供 `2.x`                                                                                                       |
| 破坏性 API 更改           | `SecretStore`、`ClusterSecretStore`、`ExternalSecret` 和 `ClusterExternalSecret` 仅提供 **`external-secrets.io/v1`**；`v1beta1` 停止提供（`served: false`），`v1alpha1` 被删除 |
| 升级前需要的操作          | 更新所有这 4 种类型的清单（GitOps / Helm / Kustomize）为 `external-secrets.io/v1` 并设置 `PushSecret` 的 `template.engineVersion: v2`                                                |
| 现有同步的 Secrets         | 在升级过程中保持不变，不会中断或删除                                                                                                                                         |
| 回滚                       | **不支持** 一旦升级到 `2.15.0`                                                                                                                                                     |

## 为什么 `2.x` 在 `stable-v2` 渠道发布

1. **`0.14.4` 仍然可用** 在 `alpha` / `stable` 上，供固定在 `v1beta1` 的集群使用。
2. **防止意外中断**：将 `2.x` 放在 `alpha` / `stable` 会通过 `olm.skipRange` 触发自动升级，立即破坏现有的 `v1beta1` 清单。
3. **选择性原地升级**：`0.14.4` 和 `2.15.0` 属于同一个 OLM 包（`external-secrets-operator`）、包装 CRD（`operator.external-secrets.io/v1alpha1` `OperatorConfig`）、部署名称和领导选举 ID。将订阅切换到 `stable-v2` 可以干净地原地升级，而不是部署一个冲突的第二个 ESO 实例。

## API 更改 (`v1beta1` → `v1`)

### 提供和存储的版本

| CRD                                                        | `0.14.4`                                         | `2.15.0`                                                                                           |
| ---------------------------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| `externalsecrets` / `secretstores` / `clustersecretstores` | `v1alpha1`、`v1beta1` 提供（存储：`v1beta1`） | **仅提供 `v1`**（存储：`v1`）；`v1beta1` 保持未提供（`served: false`）；`v1alpha1` 被移除 |
| `clusterexternalsecrets`                                   | `v1beta1` 提供                                 | **仅提供 `v1`**；`v1beta1` 保持未提供（`served: false`）                                    |
| `pushsecrets` 和生成器 CRD                               | `v1alpha1`                                       | 不变（`v1alpha1`）                                                                             |
| CRD 转换策略                                            | 转换 webhook                                   | **无**                                                                                         |
| 总 CRD 数量                                               | 19                                               | 25 (+6，包括 `clusterpushsecrets` 和其他生成器)                                  |

- **etcd 中的现有对象**：以 `v1beta1` 存储的对象在没有手动迁移的情况下仍然可以作为 `v1` 读取，控制器在协调时会将其重新存储为 `v1`。
- **Kubernetes 清单**：升级后，应用这 4 种类型的 `v1beta1` 清单会失败，错误信息为 `no matches for kind "..." in version "external-secrets.io/v1beta1"`。

### 移除的字段和规格更改

- 在 `v1` 中从 `SecretStore` / `ClusterSecretStore` 中移除：
  - `spec.provider.alibaba`
  - `spec.provider.device42`
  - `spec.provider.fake.data[].valueMap`
- `PushSecret` 模板引擎：在 `2.x` 中移除 `spec.template.engineVersion: v1`；在升级前切换到 `engineVersion: v2`。
- `ExternalSecret` 和 `ClusterExternalSecret`：`v1` 架构是 `v1beta1` 的超集；只需更新 `apiVersion`。

## 升级前检查清单（在切换渠道前运行）

在修补订阅之前，在您的 `0.14.4` 集群上运行以下检查：

1. **重写清单**：将所有 `SecretStore`、`ClusterSecretStore`、`ExternalSecret` 和 `ClusterExternalSecret` 的 YAML 文件更新为 `apiVersion: external-secrets.io/v1`。在升级切换期间暂停 GitOps 自动同步（因为 `0.14.4` 还未提供 `v1`，而 `2.15.0` 停止提供 `v1beta1`）。保持 `PushSecret` 和生成器清单为 `v1alpha1`。
   ```bash
   grep -rlE 'apiVersion:\s*external-secrets\.io/v1(beta1|alpha1)' <manifest-dir> \
     | xargs grep -lE 'kind:\s*(Cluster)?(SecretStore|ExternalSecret)\b'
   ```
2. **检查移除的提供者字段**（期望输出为空）：
   ```bash
   kubectl get secretstores.external-secrets.io,clustersecretstores.external-secrets.io -A -o json \
     | jq -r '.items[] | select(.spec.provider.alibaba or .spec.provider.device42 or (.spec.provider.fake.data // [] | any(.valueMap))) | "\(.kind) \(.metadata.namespace)/\(.metadata.name)"'
   ```
3. **检查 `PushSecret` 的 `engineVersion: v1`**（期望输出为空）：
   ```bash
   kubectl get pushsecrets.external-secrets.io -A \
     -o jsonpath='{range .items[?(@.spec.template.engineVersion=="v1")]}{.metadata.namespace}/{.metadata.name}{"\n"}{end}'
   ```
4. **验证 CRD `storedVersions` 不包含遗留的 `v1alpha1` 条目**：
   ```bash
   for c in externalsecrets secretstores clustersecretstores clusterexternalsecrets; do
     kubectl get crd "${c}.external-secrets.io" \
       -o jsonpath='{.metadata.name}: {.status.storedVersions}{"\n"}'
   done
   ```
   每行必须报告 `v1beta1`（或 `v1`），绝不能是 `v1alpha1`。如果 `v1alpha1` 仍然存在于旧安装中，OLM 将拒绝 CRD 升级，必须先迁移对象并修剪 `storedVersions`。
5. **取消固定的镜像覆盖并移除 `OperatorConfig` 中已删除的值**：移除 `image.tag`、`webhook.image.tag` 或 `certController.image.tag` 下的任何固定 `v0.14.4` 标签，并移除已删除的图表键（`webhook.fullnameOverride`、`webhook.nameOverride`、`webhook.rbac.create`、`certController.fullnameOverride`、`certController.nameOverride`）如果存在。

## 升级步骤

```bash
# 1) 将订阅渠道切换到 stable-v2（如果自定义，请替换命名空间）
kubectl -n external-secrets patch subscription external-secrets-operator --type merge \
  -p '{"spec":{"channel":"stable-v2"}}'

# 2) 如果审批为手动，找到并批准 v2.15.0 的 InstallPlan
kubectl -n external-secrets get installplan
kubectl -n external-secrets patch installplan <installplan-name> --type merge \
  -p '{"spec":{"approved":true}}'

# 3) 等待新的 CSV 达到 Succeeded 状态，旧的 CSV 清除
kubectl -n external-secrets get csv | grep external-secrets-operator
```

在升级过程中，ESO Pods 会重启一次，同时自定义的 `OperatorConfig.spec` 设置会被保留。

## 升级后验证

```bash
kubectl get externalsecrets.v1.external-secrets.io -A          # READY=True
kubectl get secretstores.v1.external-secrets.io -A
kubectl get externalsecrets.v1beta1.external-secrets.io -A     # 预期错误：v1beta1 未提供
kubectl get crd externalsecrets.external-secrets.io \
  -o jsonpath='{.status.storedVersions}{"\n"}'               # 包含 v1
```

验证后，应用您更新的 `external-secrets.io/v1` 清单并重新启用 GitOps 同步。

## 升级后存储清理（推荐）

升级后，`status.storedVersions` 显示 `["v1beta1","v1"]`。控制器在协调时会将触及的对象重写为 `v1`。在未来的上游 ESO 版本删除 `spec.versions` 中的 `v1beta1` 之前，对任何剩余的遗留对象执行无操作更新，并在每个存储对象都为 `v1` 后修剪 `v1beta1` 从 `status.storedVersions`。

## 回滚

**不支持。** 一旦升级并且对象存储为 `v1`，回滚到 `0.14.4`（其 CRD 缺少 `v1`）将被 OLM 和 Kubernetes API 验证阻止。
