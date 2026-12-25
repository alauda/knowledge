---
kind:
  - How To
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.4.x and later
tags:
  - LB
id: KB261200042
sourceSHA: 44e26db3f45f5c8a51253cebfadd098f9508fc541c6a441c6305ea13f6c9ea1c
---

# 如何在 ACP 上为系统 LB 配置后量子 TLS

## 概述

从 ACP 4.4 开始，系统 LB 是由 `chart-alauda-alb2` 图表渲染的 ingress-nginx 实例（`defaultAlb: false`，`defaultIngressNginx: true`）。它不由 `IngressNginx` 自定义资源管理。该图表在 `cpaas-system` 命名空间中生成控制器 Deployment 和 ConfigMap：

- 全球集群系统 LB：IngressClass `global-alb2`
- 业务集群系统 LB：IngressClass `cpaas-system`
- 生成的资源：`cpaas-system/alauda-alb2-controller` Deployment 和 ConfigMap

随 ACP 4.4 及更高版本提供的 ingress-nginx 控制器使用 OpenSSL 3.5.x。该图表默认不设置 `ssl-ecdh-curve` 或 `ssl-protocols`，因此适用 ingress-nginx 的默认值：

- `ssl-ecdh-curve: auto`，包括 `X25519MLKEM768` 以及 `X25519` 和 `P-256`
- `ssl-protocols: TLSv1.2 TLSv1.3`

因此，后量子混合密钥交换默认启用。提供 `X25519MLKEM768` 的客户端在没有任何配置的情况下通过 TLS 1.3 协商，而传统客户端继续使用经典曲线和 TLS 1.2。无需配置即可在系统 LB 上启用后量子混合密钥交换。

本文描述了在需要限制连接时如何更改系统 LB 曲线或 TLS 版本策略，例如拒绝非后量子客户端。

:::note
本文仅适用于系统 LB ingress-nginx 实例。它不涵盖通过 `IngressNginx.spec.controller.config` 配置的用户创建的 `IngressNginx` 实例，或不支持后量子密钥交换的用户创建的 ALB2 实例。

此配置所涵盖的后量子支持仅为 TLS 1.3 混合密钥交换。后量子证书和签名算法，如 ML-DSA，不在此范围内。
:::

## 先决条件

1. ACP 4.4.x 或更高版本。
2. 对存储 `ModuleInfo` 资源的 `global` 集群的 `kubectl` 访问。
3. 对要配置其系统 LB 的目标集群的 `kubectl` 访问。
4. 用于握手验证的 OpenSSL 3.5 或更高版本客户端。
5. 由目标系统 LB 提供的用于验证的 HTTPS 主机名。

## 配置选项

系统 LB 设置是图表值。通过 ALB `ModuleInfo` 的 `spec.valuesOverride` 字段进行配置，位于 `acp/chart-alauda-alb2` 图表键下。`controller.config` 映射合并到生成的 `alauda-alb2-controller` ConfigMap 中。

| 目标                                                              | `controller.config` 设置                                                    |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| 保持默认：启用 PQC 混合并支持传统客户端 | 不配置 `controller.config`                                           |
| 显式固定混合曲线列表                               | `ssl-ecdh-curve: "X25519MLKEM768:X25519:P-256"`                                |
| 仅允许 TLS 1.3，但在 TLS 1.3 中保留经典曲线          | `ssl-protocols: "TLSv1.3"`                                                     |
| 拒绝非后量子客户端                                   | `ssl-ecdh-curve: "X25519MLKEM768"`（可选择添加 `ssl-protocols: "TLSv1.3"`） |

当 `ssl-ecdh-curve` 仅包含 `X25519MLKEM768` 时，仅提供 `X25519` 或 `P-256` 的客户端将因 TLS 告警 40 而握手失败。TLS 1.2 客户端也会失败，因为 `X25519MLKEM768` 不能与 TLS 1.2 一起使用。设置 `ssl-protocols: "TLSv1.3"` 明确要求仅使用 TLS 1.3。

:::warning
系统 LB 提供平台入口点，如控制台、API 和集群代理。应用仅支持 PQC 的策略可能会破坏不支持 `X25519MLKEM768` 的客户端，包括旧版浏览器、自动化工具和内部服务。仅在所有集群客户端受控并经过验证时启用 PQC-only。
:::

## 操作步骤

### 步骤 1：查找目标集群的 ALB ModuleInfo

`ModuleInfo` 资源存储在 `global` 集群中，并通过 `cpaas.io/cluster-name` 标签识别目标集群。

```bash
kubectl get moduleinfo -l cpaas.io/module-name=alb -o wide
```

设置目标集群名称。对于全球集群系统 LB 使用 `global`，对于业务集群系统 LB 使用业务集群名称：

```bash
export TARGET_CLUSTER="global"
kubectl get moduleinfo -l cpaas.io/module-name=alb,cpaas.io/cluster-name="${TARGET_CLUSTER}"
```

### 步骤 2：更新图表值覆盖

编辑 `ModuleInfo` 资源：

```bash
kubectl edit moduleinfo <moduleinfo-name>
```

在 `spec.valuesOverride.acp/chart-alauda-alb2` 下添加 `controller.config` 设置，保留任何现有的 `valuesOverride` 条目。

要要求仅进行后量子密钥交换：

```yaml
spec:
  valuesOverride:
    acp/chart-alauda-alb2:
      controller:
        config:
          ssl-protocols: "TLSv1.3"
          ssl-ecdh-curve: "X25519MLKEM768"
```

要显式固定默认混合曲线列表：

```yaml
spec:
  valuesOverride:
    acp/chart-alauda-alb2:
      controller:
        config:
          ssl-ecdh-curve: "X25519MLKEM768:X25519:P-256"
```

请勿直接编辑生成的 `alauda-alb2-controller` ConfigMap。它由 `alauda-alb2` AppRelease 管理，并将在协调期间被覆盖。

### 步骤 3：等待协调并验证 ConfigMap

检查 `ModuleInfo` 是否返回到 `Running` 状态，并且检查条件成功：

```bash
kubectl get moduleinfo <moduleinfo-name> \
  -o jsonpath='{.status.phase} {.status.conditions[?(@.type=="CheckStatus")].status}{"\n"}'
```

预期输出：

```text
Running Success
```

在目标集群上，验证生成的 ConfigMap 是否包含配置的值：

```bash
kubectl -n cpaas-system get configmap alauda-alb2-controller \
  -o jsonpath='{.data.ssl-ecdh-curve}{"\n"}{.data.ssl-protocols}{"\n"}'
```

ingress-nginx 控制器监视此 ConfigMap 并重新加载其配置。如果键为空，则默认值（`ssl-ecdh-curve: auto` 和 `ssl-protocols: TLSv1.2 TLSv1.3`）生效。

### 步骤 4：验证 TLS 握手

使用目标系统 LB 提供的 HTTPS 主机名。设置系统 LB 地址、HTTPS 端口和 SNI 主机名：

```bash
export SYSTEM_LB_HOST="<system-lb-host>"
export SYSTEM_LB_HTTPS_PORT="<https-port>"
export INGRESS_HOST="<host>"
```

测试一个支持后量子的客户端：

```bash
openssl s_client \
  -connect "${SYSTEM_LB_HOST}:${SYSTEM_LB_HTTPS_PORT}" \
  -servername "${INGRESS_HOST}" \
  -tls1_3 -groups X25519MLKEM768 -brief
```

预期结果：

```text
Negotiated TLS1.3 group: X25519MLKEM768
```

测试一个传统客户端：

```bash
openssl s_client \
  -connect "${SYSTEM_LB_HOST}:${SYSTEM_LB_HTTPS_PORT}" \
  -servername "${INGRESS_HOST}" \
  -tls1_3 -groups X25519 -brief
```

使用默认或混合曲线列表，此握手成功并协商 `X25519`。使用 `ssl-ecdh-curve: "X25519MLKEM768"`，则因 TLS 告警 40 而失败。您还可以通过在传统客户端命令中添加 `-tls1_2` 来验证 TLS 1.2 被拒绝。

## 回滚

编辑相同的 `ModuleInfo` 资源，删除您添加的 `controller.config.ssl-ecdh-curve` 和 `controller.config.ssl-protocols` 条目。如果您固定了混合列表，删除 `ssl-ecdh-curve` 将使控制器返回默认的 `auto` 值。

等待 `ModuleInfo` 返回到 `Running`，然后在目标集群上验证 ConfigMap 不再包含限制，并且传统客户端握手成功：

```bash
openssl s_client \
  -connect "${SYSTEM_LB_HOST}:${SYSTEM_LB_HTTPS_PORT}" \
  -servername "${INGRESS_HOST}" \
  -tls1_2 -groups X25519 -brief
```

## 注意事项

- `spec.valuesOverride` 配置在 ALB 图表升级中保持不变。如果平台默认行为发生变化，请在 ACP 升级后重新检查。
- 默认的 ACP 4.4 及更高版本系统 LB 已经支持 `X25519MLKEM768` 及经典回退；您无需添加任何配置来启用后量子混合密钥交换。
- 用户创建的 Ingress NGINX 实例使用 `IngressNginx.spec.controller.config`，而不是 ALB `ModuleInfo`。相同的 `ssl-ecdh-curve` 和 `ssl-protocols` 设置适用于这些实例。
- 用户创建的 ALB2 实例不支持后量子密钥交换。
