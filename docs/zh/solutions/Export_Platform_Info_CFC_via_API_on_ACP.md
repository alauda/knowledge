---
products:
  - Alauda Container Platform
kind:
  - Solution
id: KB261200039
sourceSHA: c604f0304a8625ce97d9373ff42353a076eb91e646c63ded80d0774314d6268c
---

# 通过 API 导出平台信息 (platform_info.cfc)

## 问题

在将 Alauda Container Platform (ACP) 环境导入 Alauda Customer Portal（例如，提交支持票据）时，需要平台信息文件 (`platform_info.cfc`)。

在控制台许可证页面被隐藏或无法访问的环境中（例如，国际许可证豁免部署），或者当您希望在不使用 Web 控制台的情况下自动导出时，可以通过平台 API 直接导出 `platform_info.cfc`。

## 环境

- Alauda Container Platform (ACP) 4.3 / 4.4 / 4.5

## 解决方案

### 先决条件

- 访问 `global` 集群平台的 HTTPS 访问 URL 的网络权限。
- 有效的 `global` 集群平台 Bearer 令牌（例如，在平台 Web 控制台的 **Profile** → **API Tokens** 下创建）。

### 步骤

使用 Bearer 令牌调用 `GET /lic/v2/metadata`，访问 `global` 集群平台入口点：

```bash
curl -k -H "Authorization: Bearer <TOKEN>" \
  "https://<global-platform-url>/lic/v2/metadata" \
  -o platform_info.cfc
```

- `<TOKEN>`：有效的 `global` 集群平台 Bearer 令牌。
- `<global-platform-url>`：`global` 集群平台的 HTTPS 访问 URL（不带尾部斜杠）。

### 验证

确认导出的文件是有效的 PEM 证书请求：

```bash
file platform_info.cfc
```

预期输出：

```text
platform_info.cfc: PEM certificate request
```

然后，您可以将 `platform_info.cfc` 上传到 Alauda Customer Portal 以导入环境。

## 根本原因

`GET /lic/v2/metadata` 端点在 ACP 4.3 / 4.4 / 4.5 上可用，无论控制台许可证页面是否启用或隐藏，并直接接受平台 Bearer 令牌以返回 `platform_info.cfc`。
