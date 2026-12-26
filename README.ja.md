<div align="center">

<img src="logo.png" width="96" alt="Loon">

# Loon

**ルーティングルール集**

[![ルール](https://img.shields.io/badge/%E3%83%AB%E3%83%BC%E3%83%AB-12%E4%BB%B6-blue)](#ルール)
[![クライアント](https://img.shields.io/badge/%E3%82%AF%E3%83%A9%E3%82%A4%E3%82%A2%E3%83%B3%E3%83%88-Loon-7C4DFF)](https://nsloon.app/)
[![ブランチ](https://img.shields.io/badge/%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81-Rule-green)](https://github.com/baozhididi/Loon/tree/Rule)

[简体中文](README.md) · [English](README.en.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md)

</div>

## インポート

Loon を開き、「**設定 → リモートルール**」で下表の購読リンクを追加し、おすすめに従ってポリシーグループを選んで保存・更新してください。

> [!IMPORTANT]
> `AppleAI.list` は Apple の直接接続（DIRECT / `17.0.0.0/8`）ルールより前に置いてください。後ろだと直接接続が優先されます。

## ルール

### 🍎 Apple

| ルール | 用途 | 購読 |
| --- | --- | :---: |
| [AppleAI.list](AppleAI.list) | Apple Intelligence、Siri、ChatGPT 拡張 | [購読](https://raw.githubusercontent.com/baozhididi/Loon/Rule/AppleAI.list) |
| [iCloud.list](iCloud.list) | iCloud、CloudKit、プライベートリレー、Apple ID 認証と位置情報 | [購読](https://raw.githubusercontent.com/baozhididi/Loon/Rule/iCloud.list) |
| [AppStore.list](AppStore.list) | App Store のコンテンツ配信 | [購読](https://raw.githubusercontent.com/baozhididi/Loon/Rule/AppStore.list) |

### 🤖 AI

| ルール | 用途 | 購読 |
| --- | --- | :---: |
| [Google-Antigravity.list](Google-Antigravity.list) | Google Antigravity コーディングエージェント | [購読](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Google-Antigravity.list) |
| [Qwen.list](Qwen.list) | Qwen と DashScope API | [購読](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Qwen.list) |
| [Dola.list](Dola.list) | Dola（Doubao 国際版） | [購読](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Dola.list) |
| [Grok.list](Grok.list) | Grok、Grok Bot、X ログイン | [購読](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Grok.list) |
| [WorkBuddy.list](WorkBuddy.list) | WorkBuddy 国際版 | [購読](https://raw.githubusercontent.com/baozhididi/Loon/Rule/WorkBuddy.list) |

### 🌏 日常・金融

| ルール | 用途 | 購読 |
| --- | --- | :---: |
| [FANKA.list](FANKA.list) | FANKA アプリ | [購読](https://raw.githubusercontent.com/baozhididi/Loon/Rule/FANKA.list) |
| [N26.list](N26.list) | N26 銀行 | [購読](https://raw.githubusercontent.com/baozhididi/Loon/Rule/N26.list) |
| [Qing.list](Qing.list) | Qing 関連ドメイン | [購読](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Qing.list) |
| [Simyo.list](Simyo.list) | Simyo（オランダ） | [購読](https://raw.githubusercontent.com/baozhididi/Loon/Rule/Simyo.list) |

## 注意

- **AppleAI と Google-Antigravity は 🇺🇸 米国グループ**を選択。Antigravity モバイル版は EEA・英国・スイスを除外
- **Dola は 🇺🇸 米国グループを選ばない**こと。米国・カナダ・オーストラリア・中国本土では利用不可
- **Qwen は DIRECT** を選択し、プロキシグループを使わない
- その他のルールは自由に選択可能。一部のルールには事業者の共有ドメインが含まれ、そのルールのポリシーに従います。詳細は各ファイル冒頭のコメントを参照

---

<div align="center">

ドメインや地域制限は事業者の都合で変わる場合があり、長期的な有効性は保証されません。他のクライアントでも同じリンクを参照できますが、互換性はクライアントによります。

</div>
