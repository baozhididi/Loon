<div align="center">

<img src="logo.png" width="96" alt="Loon">

# Loon

**分流规则集**

[![规则](https://img.shields.io/badge/%E8%A7%84%E5%88%99-12%20%E4%BB%BD-blue)](#规则)
[![客户端](https://img.shields.io/badge/%E5%AE%A2%E6%88%B7%E7%AB%AF-Loon-7C4DFF)](https://nsloon.app/)
[![分支](https://img.shields.io/badge/%E5%88%86%E6%94%AF-Rule-green)](https://github.com/baozhididi/Loon/tree/Rule)

[简体中文](README.md) · [English](README.en.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md)

</div>

## 导入

打开 Loon，进入「**配置 → 远程规则**」，添加下表中的订阅链接，按建议选择策略组，保存后更新。

> [!IMPORTANT]
> `AppleAI.list` 必须放在 Apple 直连（DIRECT / `17.0.0.0/8`）规则之前，否则会被直连抢先。

## 规则

### 🍎 Apple

| 规则 | 用途 | 订阅 |
| --- | --- | :---: |
| [AppleAI.list](AppleAI.list) | Apple Intelligence、Siri 与 ChatGPT 扩展 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/AppleAI.list) |
| [iCloud.list](iCloud.list) | iCloud、CloudKit、私密中继、Apple ID 鉴权与定位 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/iCloud.list) |
| [AppStore.list](AppStore.list) | App Store 内容分发 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/AppStore.list) |

### 🤖 AI

| 规则 | 用途 | 订阅 |
| --- | --- | :---: |
| [Google-Antigravity.list](Google-Antigravity.list) | Google Antigravity 编程智能体 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Google-Antigravity.list) |
| [Qwen.list](Qwen.list) | 通义千问与 DashScope 接口 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Qwen.list) |
| [Dola.list](Dola.list) | Dola（豆包国际版） | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Dola.list) |
| [Grok.list](Grok.list) | Grok、Grok Bot 与 X 登录 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Grok.list) |
| [WorkBuddy.list](WorkBuddy.list) | WorkBuddy 国际版 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/WorkBuddy.list) |

### 🌏 日常与金融

| 规则 | 用途 | 订阅 |
| --- | --- | :---: |
| [FANKA.list](FANKA.list) | 翻咔 App | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/FANKA.list) |
| [N26.list](N26.list) | N26 银行 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/N26.list) |
| [Qing.list](Qing.list) | Qing 相关域名 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Qing.list) |
| [Simyo.list](Simyo.list) | Simyo（荷兰） | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Simyo.list) |

## 注意

- **AppleAI、Google-Antigravity 选 🇺🇸 美国组**；Antigravity 手机版排除 EEA、英国、瑞士
- **Dola 不要选 🇺🇸 美国组**，美国、加拿大、澳洲、中国大陆不可用
- **Qwen 选 DIRECT**，不要走代理组
- 其余规则自选策略；部分规则含服务商共用域名，导入后随该规则的策略走，细节见文件头注释

---

<div align="center">

域名与地区限制可能随服务商调整，不保证长期有效。其他客户端可引用同一链接，兼容性以客户端为准。

</div>
