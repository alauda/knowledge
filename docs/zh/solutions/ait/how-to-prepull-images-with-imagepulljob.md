---
products:
  - Alauda Container Platform
kind:
  - How To
ProductsVersion:
  - 4.x
id: KB261200017
sourceSHA: a6784d57a3e466856b79ccf0c83bae2f825e8e6de1d048054f87d69a99d67dc2
---

# 如何使用 ImagePullJob 预拉取节点上的镜像

## 概述

`ImagePullJob` 会提前将一组镜像拉取到选定的节点上。应用程序 Pod 随后可以在不等待镜像拉取的情况下启动，并且发布不会同时从多个节点向镜像注册表发送大量拉取请求。

```
ImagePullJob ──▶ BroadcastJob ──每个目标节点一个──▶ 预拉取 Pod
     ▲                                │
     └──────────── 状态 ◀─────────────┘
```

在每个目标节点上，一个预拉取 Pod 会拉取 `spec.image` 中的所有镜像并立即退出。当 Pod 成功时，镜像就会在该节点上。

使用场景：

- 在升级或发布之前，将新版本的镜像拉取到节点上。
- 将应用程序的新版本拉取到运行该应用程序的节点上（`podSelector`）。`podSelector` 仅匹配作业所在命名空间中的 Pods。
- 将镜像拉取到新添加的节点上。这仅适用于在作业运行时加入的节点。作业完成后加入的节点不在覆盖范围内，因此 `ImagePullJob` 不能持续将镜像预拉取到每个新节点。

## 先决条件 {#prerequisites}

### sentry 已安装

sentry 是运行 `ImagePullJob` 和 `BroadcastJob` 的平台组件。检查其 CRD 是否存在：

```bash
kubectl get crd imagepulljobs.operator.alauda.io broadcastjobs.operator.alauda.io
```

当两个 CRD 都列出时继续。如果命令输出 `NotFound`，则表示 sentry 在该集群中未正确安装；请联系技术支持。

### 命名空间允许 `hostNetwork`

预拉取 Pods 始终使用 `hostNetwork: true`。强制 Pod 安全准入 `baseline` 或 `restricted` 级别的命名空间会拒绝它们。检查命名空间的级别：

```bash
kubectl get ns <ns> -o jsonpath='{.metadata.labels.pod-security\.kubernetes\.io/enforce}{"\n"}'
```

- `privileged`: 继续。
- 空: 集群的默认级别适用，除非管理员进行了更改，默认为 `privileged`。继续。
- `baseline` 或 `restricted`: 在另一个命名空间中创建作业，例如 `cpaas-system`。

### 拉取凭证

当节点上的 containerd 已经具有注册表凭证，或注册表允许匿名拉取时，可以跳过此步骤。否则，在与作业 **相同的命名空间** 中创建一个 Secret：

```bash
kubectl -n <ns> create secret docker-registry <pull-secret-name> \
  --docker-server=<registry-address> \
  --docker-username=<username> \
  --docker-password=<password>
kubectl -n <ns> get secret <pull-secret-name> -o jsonpath='{.type}{"\n"}'
```

当第二个命令输出 `kubernetes.io/dockerconfigjson` 时继续。

## ImagePullJob 模板

```yaml
apiVersion: operator.alauda.io/v1alpha1
kind: ImagePullJob
metadata:
  name: warmup-app-v2
  namespace: cpaas-system
spec:
  # ---------- 必填 ----------
  image:                         # 键为 image（单数）；值为列表
    - registry.example.com/app/foo:v2
    - registry.example.com/app/bar:v2

  completionPolicy:
    type: Always                 # 必须显式设置为 Always
    # 推荐，但不是必需：
    activeDeadlineSeconds: 1800  # 总超时，单位为秒。没有它，无法拉取的节点会保持作业运行
    ttlSecondsAfterFinished: 86400 # 作业、其 Pods 和结果在完成后会在此秒数后被删除

  # ---------- 可选 ----------
  # pullSecrets:                 # 与作业在同一命名空间中的 Secrets
  #   - <pull-secret-name>

  parallelism: "20%"             # 同时拉取的最大节点数：整数或百分比

  nodeSelector:
    # names: [node-1, node-2]    # 当设置 names 时，下面的标签条件会被忽略
    matchLabels:
      node-role.kubernetes.io/worker: ""
    matchExpressions:
      - key: kubernetes.io/arch
        operator: In
        values: ["amd64"]

  # podSelector:                 # 使用 podSelector 或 nodeSelector；当两者都设置时，仅 podSelector 生效。
  #                              # 仅匹配作业同一命名空间中的 Pods
  #   matchLabels:
  #     app: foo

  tolerations:
    - operator: Exists           # 容忍所有污点：包括主节点和已封锁的节点
```

如果应用程序在另一个命名空间中运行，可以在该命名空间中创建作业，前提是它 [允许 `hostNetwork`](#prerequisites)，或者使用 `nodeSelector` 选择节点。

## 操作步骤

### 创建作业

```bash
kubectl apply -f warmup-app-v2.yaml
```

### 监视进度 {#watch_progress}

```bash
# 概要：TOTAL / ACTIVE / SUCCEED / FAILED / AGE / PHASE
kubectl -n cpaas-system get imagepulljob warmup-app-v2 -w

# 每个节点上的预拉取 Pods
BCJ=$(kubectl -n cpaas-system get broadcastjob -l imagepulljob-name=warmup-app-v2 -o jsonpath='{.items[0].metadata.name}')
kubectl -n cpaas-system get pod -l broadcastjob-name=$BCJ -o wide
```

| `PHASE`     | 含义                                                             | 下一步                                                                                           |
| ----------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `running`   | 进行中                                                           | 继续监视。如果 `SUCCEED` 停止增加，请参见 [查找失败的节点](#failed_nodes)。                       |
| `completed` | 所有目标节点上的 Pods 已完成                                    | 如果 `FAILED` 为 `0`，则所有节点成功。否则，请参见 [查找失败的节点](#failed_nodes)。           |
| `failed`    | 超过了 `activeDeadlineSeconds`，或 BroadcastJob 已消失        | 请参见 [查找失败的节点](#failed_nodes) 和 [故障排除](#troubleshooting)。                       |

### 查找失败的节点 {#failed_nodes}

```bash
# 失败的节点
kubectl -n cpaas-system get imagepulljob warmup-app-v2 -o jsonpath='{.status.failedNodes}{"\n"}'

# 哪个镜像在节点上失败：查看事件和每个 image-N 容器的状态
BCJ=$(kubectl -n cpaas-system get broadcastjob -l imagepulljob-name=warmup-app-v2 -o jsonpath='{.items[0].metadata.name}')
POD=$(kubectl -n cpaas-system get pod -l broadcastjob-name=$BCJ --field-selector spec.nodeName=<node> -o jsonpath='{.items[0].metadata.name}')
kubectl -n cpaas-system describe pod $POD
```

`status` 仅按节点报告结果。要检查每个镜像的结果，请查看 Pod。

检查在作业 `running` 时无法拉取的节点的 Pods。当 `activeDeadlineSeconds` 到期时，尚未完成的 Pods 会被删除，只有节点名称保留在 `failedNodes` 中。

要确认镜像是否存在，请登录到目标节点，例如通过 SSH，并以 root 身份运行：

```bash
crictl images | grep <image-name>
```

### 停止并清理

```bash
kubectl -n cpaas-system delete imagepulljob warmup-app-v2
```

BroadcastJob 和预拉取 Pods 会随之删除。设置 `ttlSecondsAfterFinished` 后，作业完成后会自动清理。

### 再次运行 {#run_again}

对已创建作业的 spec 的更改不会生效。要更改镜像、节点或并行度，或重试失败的节点，请删除作业并重新创建。

1. 如果只想重试那些节点，请记录 `failedNodes`；参见 [查找失败的节点](#failed_nodes)。
2. 将 `warmup-app-v2.yaml` 复制到 `warmup-app-v2-retry.yaml`，并编辑副本。要仅重试失败的节点，请在 `nodeSelector.names` 中列出它们并移除 `podSelector`，因为 `podSelector` 优先级更高。
3. 删除旧作业并创建新作业。如果 `ttlSecondsAfterFinished` 已经删除了旧作业，`--ignore-not-found` 会跳过删除。

```bash
kubectl -n cpaas-system delete imagepulljob warmup-app-v2 --ignore-not-found
kubectl apply -f warmup-app-v2-retry.yaml
```

## 并行度和多个镜像

### 并行度

- `parallelism` 限制同时拉取的 **节点** 数量。
- 没有带宽或注册表级别的速率限制。当注册表压力较大时，降低 `parallelism` 或分批创建作业。
- **无法拉取的节点会占用其插槽。** 设置 `parallelism: 5` 时，五个无法拉取的节点会使整个作业停滞，直到 `activeDeadlineSeconds` 到期。限制并行度时始终设置超时。
- 推荐值：大型集群为 `10%` 到 `20%`；当注册表较慢时，使用小的固定数字，例如 `5` 到 `10`。
- 每个运行的 `ImagePullJob` 应用其自己的 `parallelism`。请自行控制作业之间的总数。

### 多个镜像

| 情况                                                       | 推荐                                                                                                                                                     |
| ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 从一个可靠的注册表中拉取少量镜像                          | 将它们放在一个 `ImagePullJob` 中。                                                                                                                       |
| 拉取多个镜像，或者需要每个镜像的结果                      | 将它们拆分为多个 `ImagePullJob`，每个镜像或每小组一个，以便一个失败的镜像不会将整个节点的预拉取 Pod 标记为失败。                                     |
| 从多个需要身份验证的注册表中拉取镜像                   | 在 `pullSecrets` 中列出所有 Secrets。                                                                                                                  |

## 故障排除 {#troubleshooting}

| 症状                                                                  | 可能原因                                                                                                                                           | 操作                                                                                                                                             |
| ------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `spec.image` 已设置，但 Pods 没有镜像容器                             | 键写成了 `images`                                                                                                                               | 将其更改为 `image`，然后删除并重新创建作业。                                                                                                    |
| `TOTAL` 为 `0`，且阶段保持 `running`                                   | 没有节点匹配：选择器匹配不到，污点未被容忍，或节点被封锁；或 `podSelector` 在作业的命名空间中没有匹配到 Pod                                          | 检查选择器，添加 `tolerations`，并确保 `podSelector` 目标是与作业同一命名空间中的 Pods。                                                          |
| `TOTAL` 低于预期，例如缺少主节点                                     | 它们的污点未被容忍                                                                                                                               | 添加 `tolerations: [{operator: Exists}]`。                                                                                                       |
| 作业保持 `running`                                                      | 一些节点处于 `ImagePullBackOff` 或 `ErrImagePull` 状态，并且未设置 `activeDeadlineSeconds`                                                       | 设置超时并重新创建作业。运行 `describe pod` 查找原因：错误的镜像地址或标签、身份验证失败或没有网络访问。                                          |
| `ACTIVE` 保持与并行度相等，且 `SUCCEED` 不增加                       | 无法拉取的 Pods 占用了所有插槽                                                                                                                   | 如上所述。要更改并行度，请删除并重新创建作业；参见 [再次运行](#run_again)。                                                                        |
| Pod 创建失败，事件显示 `违反 PodSecurity`                               | 命名空间强制执行 PSA `baseline` 或 `restricted` 级别                                                                                             | 使用允许 `hostNetwork` 的命名空间；参见 [先决条件](#prerequisites)。                                                                             |
| 身份验证失败（`unauthorized` 或 `401`）                               | `pullSecrets` 在另一个命名空间中，类型错误或凭证错误                                                                                             | `kubectl -n <ns> get secret <name> -o jsonpath='{.type}'` 必须输出 `kubernetes.io/dockerconfigjson`。                                             |
| 阶段为 `failed`，且 BroadcastJob 不再存在                               | `completionPolicy.type` 不是 `Always`                                                                                                            | 设置 `type: Always`，然后重新创建作业。                                                                                                          |
| 阶段为 `completed`，但 `FAILED` 大于 `0`                               | 一些节点上的 Pods 失败                                                                                                                           | 按照 [查找失败的节点](#failed_nodes) 中描述的方法找到它们，并按照 [再次运行](#run_again) 中描述的方法重试它们。                                   |
| 对 spec 的更改没有效果                                                 | 创建后对 spec 的更改不会生效                                                                                                                     | 删除并重新创建作业；参见 [再次运行](#run_again)。                                                                                                  |

要检查 sentry 日志，首先找到 sentry 的命名空间，并将其用作 `<sentry-ns>`：

```bash
kubectl get deploy -A | grep -w sentry
kubectl -n <sentry-ns> logs deploy/sentry | grep -Ei 'imagepulljob|broadcastjob'
```
