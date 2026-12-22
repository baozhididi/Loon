# Routing-Rules

个人维护的分流规则集，主要供 [Loon](https://nsloon.app/) 使用。每个 `.list` 文件是一份独立的远程规则订阅，规则本身不带策略栏，导入时按表中的建议自选策略组。

## 规则列表

| 规则 | 说明 | 条数 | 建议策略 | 订阅链接 |
| --- | --- | ---: | --- | --- |
| [AppleAI.list](AppleAI.list) | Apple Intelligence、Siri 与 ChatGPT 扩展 | 31 | 美国组，必须放在 Apple 直连规则之前 | [订阅](https://raw.githubusercontent.com/baozhididi/Routing-Rules/Rule/AppleAI.list) |
| [iCloud.list](iCloud.list) | iCloud、CloudKit、私密中继、Apple ID 鉴权与定位服务 | 21 | 自选，与 AppleAI 分开订阅 | [订阅](https://raw.githubusercontent.com/baozhididi/Routing-Rules/Rule/iCloud.list) |
| [AppStore.list](AppStore.list) | App Store 内容分发（`apps.mzstatic.com`） | 1 | 自选，与 AppleAI 分开订阅 | [订阅](https://raw.githubusercontent.com/baozhididi/Routing-Rules/Rule/AppStore.list) |
| [Google-Antigravity.list](Google-Antigravity.list) | Google Antigravity 编程智能体：核心域名、Agent 执行接口、登录与静态资源 | 21 | 美国组（手机版排除 EEA、英国、瑞士） | [订阅](https://raw.githubusercontent.com/baozhididi/Routing-Rules/Rule/Google-Antigravity.list) |
| [Qwen.list](Qwen.list) | 通义千问网页、App 与 DashScope 接口 | 15 | DIRECT，不要选代理组 | [订阅](https://raw.githubusercontent.com/baozhididi/Routing-Rules/Rule/Qwen.list) |
| [Dola.list](Dola.list) | Dola（豆包国际版）核心域名、海外接口与 IP | 16 | 非美国组（美国、加拿大、澳洲、中国大陆不可用） | [订阅](https://raw.githubusercontent.com/baozhididi/Routing-Rules/Rule/Dola.list) |
| [Grok.list](Grok.list) | Grok、Grok Bot 与 X 登录 | 8 | 自选 | [订阅](https://raw.githubusercontent.com/baozhididi/Routing-Rules/Rule/Grok.list) |
| [WorkBuddy.list](WorkBuddy.list) | WorkBuddy 国际版与反欺诈检测域名 | 3 | 自选 | [订阅](https://raw.githubusercontent.com/baozhididi/Routing-Rules/Rule/WorkBuddy.list) |
| [FANKA.list](FANKA.list) | 翻咔 App | 7 | 自选 | [订阅](https://raw.githubusercontent.com/baozhididi/Routing-Rules/Rule/FANKA.list) |
| [N26.list](N26.list) | N26 银行 | 6 | 自选 | [订阅](https://raw.githubusercontent.com/baozhididi/Routing-Rules/Rule/N26.list) |
| [Qing.list](Qing.list) | Qing 相关域名 | 7 | 自选 | [订阅](https://raw.githubusercontent.com/baozhididi/Routing-Rules/Rule/Qing.list) |
| [Simyo.list](Simyo.list) | Simyo（荷兰） | 1 | 自选 | [订阅](https://raw.githubusercontent.com/baozhididi/Routing-Rules/Rule/Simyo.list) |

## 使用方法（Loon）

1. 打开 Loon，进入「配置 → 远程规则」。
2. 点击添加，粘贴上表中的订阅链接。
3. 按建议选择策略组，保存后更新远程规则。
4. 注意顺序：`AppleAI.list` 必须放在 Apple 直连（DIRECT / `17.0.0.0/8`）规则之前，否则会被直连抢先；其余规则放在 FINAL 之前即可。

其他客户端（Shadowrocket、Quantumult X、Stash、Clash 等）可按各自的规则集导入方式引用同一链接，格式兼容性以客户端为准。

## 说明

- 规则按个人实际使用情况维护，域名与地区限制可能随服务商调整而变化，不保证长期有效。
- 部分规则包含服务商的共用基础设施域名（如 Google、字节海外接口），导入后这些域名会随该规则的策略走，具体见各 `.list` 文件头注释。
- 各文件头注释写明了来源、适用范围与注意事项，导入前建议先看一眼。
