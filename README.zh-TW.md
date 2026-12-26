<div align="center">

<img src="logo.png" width="96" alt="Loon">

# Loon

**分流規則集**

[![規則](https://img.shields.io/badge/%E8%A6%8F%E5%89%87-12%20%E4%BB%BD-blue)](#規則)
[![用戶端](https://img.shields.io/badge/%E7%94%A8%E6%88%B6%E7%AB%AF-Loon-7C4DFF)](https://nsloon.app/)
[![分支](https://img.shields.io/badge/%E5%88%86%E6%94%AF-Rule-green)](https://github.com/baozhididi/Loon/tree/Rule)

[简体中文](README.md) · [English](README.en.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md)

</div>

## 匯入

開啟 Loon，進入「**設定 → 遠端規則**」，加入下表中的訂閱連結，按建議選擇策略群組，儲存後更新。

> [!IMPORTANT]
> `AppleAI.list` 必須放在 Apple 直連（DIRECT / `17.0.0.0/8`）規則之前，否則會被直連搶先。

## 規則

### 🍎 Apple

| 規則 | 用途 | 訂閱 |
| --- | --- | :---: |
| [AppleAI.list](AppleAI.list) | Apple Intelligence、Siri 與 ChatGPT 擴充功能 | [訂閱](https://raw.githubusercontent.com/baozhididi/Loon/Rule/AppleAI.list) |
| [iCloud.list](iCloud.list) | iCloud、CloudKit、私密轉送、Apple ID 驗證與定位 | [訂閱](https://raw.githubusercontent.com/baozhididi/Loon/Rule/iCloud.list) |
| [AppStore.list](AppStore.list) | App Store 內容傳遞 | [訂閱](https://raw.githubusercontent.com/baozhididi/Loon/Rule/AppStore.list) |

### 🤖 AI

| 規則 | 用途 | 訂閱 |
| --- | --- | :---: |
| [Google-Antigravity.list](Google-Antigravity.list) | Google Antigravity 程式設計智能體 | [訂閱](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Google-Antigravity.list) |
| [Qwen.list](Qwen.list) | 通義千問與 DashScope 介面 | [訂閱](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Qwen.list) |
| [Dola.list](Dola.list) | Dola（豆包國際版） | [訂閱](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Dola.list) |
| [Grok.list](Grok.list) | Grok、Grok Bot 與 X 登入 | [訂閱](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Grok.list) |
| [WorkBuddy.list](WorkBuddy.list) | WorkBuddy 國際版 | [訂閱](https://raw.githubusercontent.com/baozhididi/Loon/Rule/WorkBuddy.list) |

### 🌏 日常與金融

| 規則 | 用途 | 訂閱 |
| --- | --- | :---: |
| [FANKA.list](FANKA.list) | 翻咔 App | [訂閱](https://raw.githubusercontent.com/baozhididi/Loon/Rule/FANKA.list) |
| [N26.list](N26.list) | N26 銀行 | [訂閱](https://raw.githubusercontent.com/baozhididi/Loon/Rule/N26.list) |
| [Qing.list](Qing.list) | Qing 相關網域 | [訂閱](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Qing.list) |
| [Simyo.list](Simyo.list) | Simyo（荷蘭） | [訂閱](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Simyo.list) |

## 注意

- **AppleAI、Google-Antigravity 選 🇺🇸 美國群組**；Antigravity 手機版排除 EEA、英國、瑞士
- **Dola 不要選 🇺🇸 美國群組**，美國、加拿大、澳洲、中國大陸不可用
- **Qwen 選 DIRECT**，不要走代理群組
- 其餘規則自選策略；部分規則含服務商共用網域，匯入後隨該規則的策略走，細節見檔案頭註解

---

<div align="center">

網域與地區限制可能隨服務商調整，不保證長期有效。其他用戶端可引用同一連結，相容性以用戶端為準。

</div>
