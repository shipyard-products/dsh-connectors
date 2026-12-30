[English](./README.md) | [简体中文](./README.zh.md)

# @ai-workspace-lab/dsh-connectors

![XWorkmate v1.2.7](https://img.shields.io/badge/XWorkmate-v1.2.7-1455aa) ![DSH 0.4.0-rc.1](https://img.shields.io/badge/DSH-0.4.0--rc.1-1455aa) ![Apache-2.0 AND MITNC-1.0](https://img.shields.io/badge/License-Apache--2.0%20AND%20MITNC--1.0-087554) ![No-Anthropic](https://img.shields.io/badge/No--Anthropic-087554) ![Desktop / Cloud-Web](https://img.shields.io/badge/Desktop-Cloud--Web-485569)

Connect remote MCP and cloud services from a credential-backed XWorkmate settings panel.

## 插件展示

**NEED_SCREENSHOT** — 请使用合成数据拍摄 1–3 张真实 XWorkmate UI 截图。使用浅色主题、16:9 或 16:10 画幅，并清除密钥、Token、Cookie、内网地址和个人标识。详见[截图清单](docs/screenshots/README.md)。

## 插件特性

- Configure built-in GitHub, Gitea, GitLab, Gmail, workspace, Vault and cloud connectors from the native Settings panel.
- Use the DSH Credential Store for API keys and OAuth grants; the browser receives masked credential views.
- Connect custom Streamable HTTP or SSE MCP servers and expose discovered tools to DSH sessions.
- Run OAuth 2.0 PKCE flows and connectivity probes through host routes protected by DSH host verification.

## 安装与启用

```sh
dsh plugin add @ai-workspace-lab/dsh-connectors
```

在 DSH Market（`dshmarket`）搜索 `@ai-workspace-lab/dsh-connectors`，安装到当前配置并启用。

最小 `cordis.patch.yml` 注册示例：

```yaml
- insert:
    - id: connectors
      name: '@ai-workspace-lab/dsh-connectors'
```

通过 DSH 凭据库或宿主 Vault 集成配置凭据，不要在补丁文件中填写秘密值。

## 兼容性

| 组件 | 目标 |
| --- | --- |
| DSH | 0.4.0-rc.1 |
| XWorkmate | v1.2.7 |
| Node.js | ≥22 |
| Desktop | 通过 DSH 宿主支持 |
| Cloud-Web | Settings client uses the DSH host routes and web client injection. Confirmed support is subject to the host deployment exposing those routes. |

## 协议与合规

项目原创作品许可为 **Apache-2.0 AND LicenseRef-MITNC-1.0**（[Apache-2.0](./LICENSE) 与 [MITNC-1.0](./LICENSE-MITNC-1.0)）。MITNC 对 Anthropic 及其定义的关联用途增加来源可见限制，因此组合条款不属于 OSI 认可的开源许可。第三方组件继续适用其原始许可和声明。本插件不依赖 Anthropic SDK 或模型。

## 关于 XWorkmate

本插件是面向 DSH 0.4.0-rc.1 的可选 XWorkmate v1.2.7 扩展。本项目原创作品采用 Apache-2.0 AND LicenseRef-MITNC-1.0；MITNC 附加条款限制 Anthropic 及其定义的关联用途，因此组合许可属于带来源可见限制的许可，不应描述为 OSI 认可的开源许可。第三方组件继续适用各自的许可与声明。插件面向 XWorkmate Desktop 与 Cloud-Web；Cloud-Web 需要具备上文所述的宿主路由支持。本插件不依赖 Anthropic SDK 或模型。参见 [XWorkmate 官网](https://xworktech.com/products/xworkmate/)。
