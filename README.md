# threads-coach-policies

AI寺子屋 Threads Coach の Meta App Review 提出用 公開ポリシー（Privacy / Terms / Data Deletion）を GitHub Pages でホストするためのリポジトリ用ファイル一式。

## 公開URL（デプロイ後）

| ドキュメント | URL |
|---|---|
| Top | `https://<USERNAME>.github.io/threads-coach-policies/` |
| Privacy Policy | `https://<USERNAME>.github.io/threads-coach-policies/privacy.html` |
| Terms of Service | `https://<USERNAME>.github.io/threads-coach-policies/terms.html` |
| Data Deletion Instructions | `https://<USERNAME>.github.io/threads-coach-policies/data-deletion.html` |

## デプロイ手順（要約）

```bash
# 1. GitHub で空の public リポジトリ "threads-coach-policies" を作成
# 2. このディレクトリの中身を新規リポジトリにコピーしてプッシュ
git init
git add .
git commit -m "Add Privacy / Terms / Data Deletion for Meta App Review"
git branch -M main
git remote add origin https://github.com/<USERNAME>/threads-coach-policies.git
git push -u origin main

# 3. GitHub → Settings → Pages
#    Source: Deploy from a branch
#    Branch: main / (root)
#    Save → 数分後に公開
```

詳細は本リポジトリ親側の `tools/threads_consultant/docs/sales/D2-3_publish_guide_github_pages.md` を参照。

## ファイル構成

```
gh-pages-deploy/
├── _config.yml          # Jekyll 設定
├── _layouts/
│   └── default.html     # 共通レイアウト（紫テーマ + フッターナビ）
├── index.md             # トップページ
├── privacy.md           # プライバシーポリシー
├── terms.md             # 利用規約
├── data-deletion.md     # データ削除手順
└── README.md            # 本ファイル（Jekyll 出力からは除外）
```

## ローカルプレビュー（任意）

```bash
gem install bundler jekyll
bundle init
echo 'gem "jekyll"' >> Gemfile
bundle install
bundle exec jekyll serve
# → http://127.0.0.1:4000
```

## メンテナンス

ポリシー本文を更新するときは、本リポジトリではなく親リポジトリ（`tools/threads_consultant/docs/sales/`）の `privacy_policy.md` / `terms_of_service.md` / `data_deletion_policy.md` を更新し、`gh-pages-deploy/` に再コピー → プレースホルダ再置換 → push の順で同期する。
