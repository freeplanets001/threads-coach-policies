---
layout: default
title: データ削除ポリシー — AI寺子屋 Threads Coach
description: Meta App Review 必須要件のユーザーデータ削除手順
last_updated: 2026-05-04
version: 1.0.0
---

# データ削除ポリシー / Data Deletion Instructions

**最終更新日**: 2026-05-04
**バージョン**: 1.0.0
**事業者名**: AI寺子屋 Craft Lab
**サービス名**: AI寺子屋 Threads Coach（以下「本サービス」）

---

## 概要 / Overview

本ページは、Meta社のプラットフォーム規約に基づき、利用者がいつでも自身のデータを削除できる手順を明示するものです。

This page describes how users can delete their data from AI寺子屋 Threads Coach at any time, in compliance with Meta Platform Terms.

---

## 重要な前提

**本サービスはサーバーレス型のローカルアプリケーションです。** Meta から取得したデータはすべて利用者のローカルマシン（macOS）にのみ保存され、当方（AI寺子屋 Craft Lab）のサーバーには送信・保管されません。

つまり、利用者がローカルマシン上のデータを削除すれば、本サービスに関するデータは完全に消去されます。

**Important**: This is a serverless local application. All data fetched from Meta is stored ONLY on the user's local machine. We do NOT receive or store any user data on our servers. Deleting local data fully removes all data related to this service.

---

## データ削除手順 / Deletion Instructions

### Step 1: Meta側で OAuth 連携を解除

利用者ご自身の意思で、Meta 側のアプリ連携を即座に解除できます。

#### スマートフォン版 Threads アプリから

1. **Threads アプリ**を開く
2. **プロフィール** → 右上の **☰（メニュー）**
3. **「設定」** → **「プライバシー」** → **「ウェブサイトの権限」**
4. 連携アプリ一覧から **「AI寺子屋 Threads Coach」** を探す
5. **「削除」** または **「アクセスを取り消す」** をタップ

#### Web 版から

1. <https://www.threads.com/> にログイン
2. **設定** → **アプリとウェブサイト**
3. 「AI寺子屋 Threads Coach」を選択
4. **「削除」** をクリック

→ これにより、本サービスから新規データの取得は不可能になります。

---

### Step 2: ローカルマシン上のデータを削除

利用者ご自身のローカルマシンのターミナルで、以下を実行してください：

```bash
# 1. インストールディレクトリに移動
cd ~/threads-consultant   # または任意のインストール先

# 2. データベース・ログ・キャッシュを削除
rm -rf tools/threads_consultant/data/
rm -rf tools/threads_consultant/logs/
rm -rf tools/threads_consultant/__pycache__/

# 3. OAuth トークン保存ファイルを削除
rm -f ~/.threads-consultant/tokens.enc
rm -f ~/.threads-consultant.env

# 4. 生成されたレポート・ダッシュボードを削除（Obsidian Vault 内）
# Vault のパスは config.yaml の vault_root を参照
rm -rf "~/Documents/SyncObsidian/08 System/Threads Coach/"

# 5. launchd 自動実行を停止
launchctl unload ~/Library/LaunchAgents/com.example.threads-consultant.plist
rm ~/Library/LaunchAgents/com.example.threads-consultant.plist

# 6. アプリケーション本体を削除（任意）
rm -rf ~/threads-consultant
```

---

### Step 3: 完全削除の確認

以下のファイル/ディレクトリが**存在しない**ことを確認してください：

```bash
ls -la ~/.threads-consultant/        # ディレクトリ自体が無いはず
ls -la ~/threads-consultant/         # ディレクトリ自体が無いはず
launchctl list | grep threads        # 何も出力されないはず
```

---

## サポートが必要な場合 / Need Help?

データ削除に関するご質問や、削除をご自身で行えない場合は、以下までご連絡ください：

- **Email**: `t.ueda@difyterakoya.com`
- **対応時間**: 平日 10:00-18:00（日本時間）

利用者ご本人確認のうえ、**5営業日以内**に削除手順のご案内または削除完了確認を返信します。

For data deletion support:
- Email: `t.ueda@difyterakoya.com`
- Response time: Within 5 business days, weekdays 10:00-18:00 (JST)

---

## 当方が保管しないことの保証 / What We Don't Store

当方（AI寺子屋 Craft Lab）のサーバーには、以下を**一切保管していません**：

- 利用者の Threads ユーザー名・プロフィール画像
- 利用者の投稿・Insights・返信内容
- 利用者の OAuth トークン
- 利用者のローカルマシン上の任意の情報

We do NOT store any of the following on our servers:
- User's Threads username or profile image
- User's posts, Insights, or reply content
- User's OAuth tokens
- Any data from the user's local machine

---

## Meta App Review 用の連絡先 URL

このページの公開URL（App Review 提出用）：

```
https://freeplanets001.github.io/threads-coach-policies/data-deletion.html
```

この URL を Meta App Review の **Data Deletion Instructions URL** フィールドに登録します。

---

## 改定履歴 / Revision History

| バージョン | 日付 | 変更内容 |
|---|---|---|
| 1.0.0 | 2026-05-04 | 初版公開 |
