<div align="center">

<img src="logo.png" width="96" alt="Loon">

# Loon

**Routing rule sets**

[![Rules](https://img.shields.io/badge/Rules-12-blue)](#rules)
[![Client](https://img.shields.io/badge/Client-Loon-7C4DFF)](https://nsloon.app/)
[![Branch](https://img.shields.io/badge/Branch-Rule-green)](https://github.com/baozhididi/Loon/tree/Rule)

[简体中文](README.md) · [English](README.en.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md)

</div>

## Import

Open Loon, go to **Config → Remote Rules**, add a subscription link from the tables below, choose a policy group as suggested, then save and update.

> [!IMPORTANT]
> `AppleAI.list` must come before the Apple direct (DIRECT / `17.0.0.0/8`) rules, otherwise direct routing will take precedence.

## Rules

### 🍎 Apple

| Rule | Purpose | Subscribe |
| --- | --- | :---: |
| [AppleAI.list](AppleAI.list) | Apple Intelligence, Siri and the ChatGPT extension | [Subscribe](https://raw.githubusercontent.com/baozhididi/Loon/Rule/AppleAI.list) |
| [iCloud.list](iCloud.list) | iCloud, CloudKit, Private Relay, Apple ID auth and location | [Subscribe](https://raw.githubusercontent.com/baozhididi/Loon/Rule/iCloud.list) |
| [AppStore.list](AppStore.list) | App Store content delivery | [Subscribe](https://raw.githubusercontent.com/baozhididi/Loon/Rule/AppStore.list) |

### 🤖 AI

| Rule | Purpose | Subscribe |
| --- | --- | :---: |
| [Google-Antigravity.list](Google-Antigravity.list) | Google Antigravity coding agent | [Subscribe](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Google-Antigravity.list) |
| [Qwen.list](Qwen.list) | Qwen and DashScope APIs | [Subscribe](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Qwen.list) |
| [Dola.list](Dola.list) | Dola (international Doubao) | [Subscribe](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Dola.list) |
| [Grok.list](Grok.list) | Grok, Grok Bot and X sign-in | [Subscribe](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Grok.list) |
| [WorkBuddy.list](WorkBuddy.list) | WorkBuddy international | [Subscribe](https://raw.githubusercontent.com/baozhididi/Loon/Rule/WorkBuddy.list) |

### 🌏 Everyday & Finance

| Rule | Purpose | Subscribe |
| --- | --- | :---: |
| [FANKA.list](FANKA.list) | FANKA app | [Subscribe](https://raw.githubusercontent.com/baozhididi/Loon/Rule/FANKA.list) |
| [N26.list](N26.list) | N26 bank | [Subscribe](https://raw.githubusercontent.com/baozhididi/Loon/Rule/N26.list) |
| [Qing.list](Qing.list) | Qing-related domains | [Subscribe](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Qing.list) |
| [Simyo.list](Simyo.list) | Simyo (Netherlands) | [Subscribe](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Simyo.list) |

## Notes

- **Use a 🇺🇸 US group for AppleAI and Google-Antigravity**; Antigravity on mobile excludes the EEA, UK and Switzerland
- **Do not use a 🇺🇸 US group for Dola**; it is unavailable in the US, Canada, Australia and mainland China
- **Use DIRECT for Qwen**, not a proxy group
- Choose policies for the other rules as you like; some rules include shared provider domains, which will follow that rule's policy — see the header comments in each file

---

<div align="center">

Domains and regional restrictions may change with providers; long-term availability is not guaranteed. Other clients can reference the same links; compatibility depends on the client.

</div>
