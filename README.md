<div align="center">

<img src="logo.png" width="110" alt="Loon">

# Loon

**个人维护的 Loon 分流规则集**

12 份独立规则 · 共 137 条 · 导入时自选策略组

[![规则](https://img.shields.io/badge/%E8%A7%84%E5%88%99-12%20%E4%BB%BD-blue)](#-规则一览)
[![客户端](https://img.shields.io/badge/%E5%AE%A2%E6%88%B7%E7%AB%AF-Loon-7C4DFF)](https://nsloon.app/)
[![分支](https://img.shields.io/badge/%E5%88%86%E6%94%AF-Rule-green)](https://github.com/baozhididi/Loon/tree/Rule)

</div>

---

## ✨ 这是什么

为 [Loon](https://nsloon.app/) 维护的一组远程分流规则，按个人实际使用情况持续调整。

- 📦 每份 `.list` 都是一条**独立订阅**，只装你需要的，不用整包导入
- 🎛️ 规则本身**不带策略栏**，导入时按表中的建议自选策略组
- 🧭 每份规则的用途、条数和建议策略都写在下表，点「订阅」即可复制链接

## 🚀 快速导入

1. 打开 Loon，进入「**配置 → 远程规则**」
2. 点添加，粘贴下表中的订阅链接
3. 按建议选择策略组，保存后更新远程规则

> [!IMPORTANT]
> `AppleAI.list` 必须放在 Apple 直连（DIRECT / `17.0.0.0/8`）规则**之前**，否则会被直连抢先，Siri 能用但 ChatGPT 扩展会报错。其余规则放在 FINAL 之前即可。

## 📋 规则一览

### 🍎 Apple

| 规则 | 用途 | 条数 | 建议策略 | 订阅 |
| --- | --- | ---: | --- | :---: |
| [AppleAI.list](AppleAI.list) | Apple Intelligence、Siri 与 ChatGPT 扩展 | 31 | 🇺🇸 美国组 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/AppleAI.list) |
| [iCloud.list](iCloud.list) | iCloud、CloudKit、私密中继、Apple ID 鉴权与定位 | 21 | 自选 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/iCloud.list) |
| [AppStore.list](AppStore.list) | App Store 内容分发 | 1 | 自选 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/AppStore.list) |

### 🤖 AI

| 规则 | 用途 | 条数 | 建议策略 | 订阅 |
| --- | --- | ---: | --- | :---: |
| [Google-Antigravity.list](Google-Antigravity.list) | Google Antigravity 编程智能体 | 21 | 🇺🇸 美国组 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Google-Antigravity.list) |
| [Qwen.list](Qwen.list) | 通义千问网页、App 与 DashScope 接口 | 15 | DIRECT | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Qwen.list) |
| [Dola.list](Dola.list) | Dola（豆包国际版）核心域名与海外接口 | 16 | 非美国组 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Dola.list) |
| [Grok.list](Grok.list) | Grok、Grok Bot 与 X 登录 | 8 | 自选 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Grok.list) |
| [WorkBuddy.list](WorkBuddy.list) | WorkBuddy 国际版与反欺诈检测 | 3 | 自选 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/WorkBuddy.list) |

### 🌏 日常与金融

| 规则 | 用途 | 条数 | 建议策略 | 订阅 |
| --- | --- | ---: | --- | :---: |
| [FANKA.list](FANKA.list) | 翻咔 App | 7 | 自选 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/FANKA.list) |
| [N26.list](N26.list) | N26 银行 | 6 | 自选 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/N26.list) |
| [Qing.list](Qing.list) | Qing 相关域名 | 7 | 自选 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Qing.list) |
| [Simyo.list](Simyo.list) | Simyo（荷兰） | 1 | 自选 | [订阅](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Simyo.list) |

## ⚠️ 注意事项

- 🇺🇸 **AppleAI / Google-Antigravity 选美国组**：Antigravity 手机版排除 EEA、英国、瑞士，别选这三个地区的节点
- 🚫 **Dola 不要选美国组**：美国、加拿大、澳洲、中国大陆不可用，选新加坡 / 英国等地区
- 🏠 **Qwen 选 DIRECT**：不要走代理组
- 🔀 部分规则包含服务商的共用基础设施域名（如 Google、字节海外接口），导入后这些域名会随该规则的策略走，细节见各 `.list` 文件头注释

## 🔗 其他客户端

Shadowrocket、Quantumult X、Stash、Clash 等客户端可按各自的规则集导入方式引用同一链接，格式兼容性以客户端为准。

---

<div align="center">

个人维护 · 域名与地区限制可能随服务商调整而变化 · 不保证长期有效

</div>
