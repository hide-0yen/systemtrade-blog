# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Charter（2026-12-04 制定）

1. **ゴール**: 検索経由の流入を最大化する
2. **KPI**: GSC の週次クリック数・表示回数、新規記事のインデックス登録率（公開後14日以内）
3. **最大リスク前提**: Google ペナルティからの回復は本物で、新規記事もインデックスされて表示が出る
4. **撤退基準**: 公開再開から4週（4本）の時点で新規記事のインデックス登録が2本未満、または表示が0のままなら、新規公開を止めて既存記事のリライトに集中する
5. **見直し日**: 2027-01-04（以降は毎月第1月曜）

公開計画・トピック表: `.tmp/publish_plan.md`（週1本・火曜公開・`pubDatetime` を過去日付にしない・一度に複数本を公開しない）

## Overview

システムトレードに関する個人ブログ「SystemTrade -45395-」のリポジトリ。AstroPaper テーマをベースにした Astro 製静的サイト。

**すべての作業は `nebulous-nova/` ディレクトリ内で行う。**

## Commands

すべてのコマンドは `nebulous-nova/` ディレクトリ内で実行する。

```bash
cd nebulous-nova

pnpm run dev          # 開発サーバー起動 (localhost:4321)
pnpm run build        # 本番ビルド (型チェック → astro build → pagefind インデックス生成)
pnpm run preview      # ビルド結果のプレビュー
pnpm run lint         # ESLint
pnpm run format       # Prettier フォーマット
pnpm run format:check # フォーマットチェックのみ
pnpm run sync         # Astro の TypeScript 型を生成
```

## Architecture

### Tech Stack

- **フレームワーク**: Astro 5.x (静的サイト生成)
- **スタイリング**: TailwindCSS v4 (Vite プラグイン経由)
- **型チェック**: TypeScript
- **検索**: Pagefind (ビルド時インデックス生成)
- **シンタックスハイライト**: Shiki + カスタムトランスフォーマー

### Key Files & Directories

| パス | 説明 |
|------|------|
| `nebulous-nova/src/config.ts` | サイト設定 (URL、タイトル、ページネーション等) |
| `nebulous-nova/src/content.config.ts` | Astro コンテンツコレクション定義 |
| `nebulous-nova/src/data/blog/` | ブログ記事 (Markdown) |
| `nebulous-nova/src/components/` | Astro コンポーネント |
| `nebulous-nova/src/layouts/` | ページレイアウト |
| `nebulous-nova/src/pages/` | ルーティング (ファイルベース) |
| `nebulous-nova/src/utils/` | ユーティリティ関数 |

### レイアウト階層

```
Layout.astro          ← 全ページ共通の <head>（SEO メタ、JSON-LD、OG、GA）
├─ PostDetails.astro  ← 記事詳細ページ（関連記事、前後ナビ、プログレスバー）
├─ Main.astro         ← 一覧系ページ（トップ、タグ一覧、検索）
└─ AboutLayout.astro  ← About ページ
```

- `Layout.astro` が `pubDatetime` の有無で JSON-LD の `BlogPosting` / `WebSite` を切り替える
- `PostDetails.astro` がタグベースの関連記事（最大4件）と前後記事ナビを生成

### SEO 実装

- **JSON-LD 構造化データ**: `Layout.astro` で BlogPosting / WebSite、`Breadcrumb.astro` で BreadcrumbList を出力
- **OG 画像動的生成**: `satori` + `@resvg/resvg-js` で記事ごとの OG 画像を自動生成（`SITE.dynamicOgImage` で制御）。テンプレートは `src/utils/og-templates/`
- **サイトマップ lastmod**: `astro.config.ts` の `buildLastmodMap()` がフロントマターから日付を抽出し sitemap に反映
- **画像 lazy-load**: `astro.config.ts` の `customRehypeLazyLoadImage` rehype プラグインで全 `<img>` に `loading="lazy"` + `decoding="async"` を付与
- **noindex 制御**: ページネーション2ページ目以降、検索ページ、404 に `noindex` を設定
- **GA**: `requestIdleCallback` で遅延読み込み（TBT 改善）

### 記事の文体

- **文体**: ブログ記事は**ですます調**を使用する。「〜だ。」「〜である。」「〜する。」ではなく「〜です。」「〜します。」「〜になります。」で統一する

### Blog Post Frontmatter

`src/data/blog/*.md` に記事を配置する。必須・任意フィールド:

```yaml
---
author: "45395"          # 省略可 (デフォルト値あり)
pubDatetime: 2025-01-01T10:00:00+09:00  # 必須
modDatetime: 2025-01-01T10:00:00+09:00  # 任意
title: "記事タイトル"    # 必須
featured: false          # 任意 (トップページ表示)
draft: false             # 任意 (true なら非公開)
tags:
  - タグ名               # 任意 (省略時は "others")
description: "説明文"    # 必須 (200文字以内)
ogImage: ""              # 任意 (省略時は動的生成)
hideEditPost: false      # 任意
timezone: "Asia/Tokyo"   # 任意 (省略時はサイト設定値)
---
```

ファイル名の先頭が `_` のものはコレクションから除外される。

### Content Collection

`content.config.ts` で `blog` コレクションを定義。`src/data/blog/` 以下の `*.md` ファイルが対象。`astro:content` の型安全な API でアクセスする。

### Markdown 機能

- **目次**: `## Table of contents` を記事内に書くと自動生成・折りたたみ対応
- **コードブロック**: Shiki による差分表示 (`// [!code ++]`)、ハイライト、ファイル名表示をサポート

## Deployment & CI/CD

### ホスティング

Firebase Hosting (Spark プラン・無料) + Cloudflare DNS。ドメイン `systemtrade.blog` の DNS は Xserver で管理し、A レコードを Firebase の IP に向けている。

### GitHub Actions ワークフロー

GitHub が読むのはリポジトリ直下の `.github/workflows/` だけ（`nebulous-nova/.github/` に置いても実行されない）。

| ファイル | トリガー | 内容 |
|----------|----------|------|
| `.github/workflows/firebase-hosting-merge.yml` | `main` push | build → Firebase deploy（live）→ 変更記事の Indexing API リクエスト |
| `.github/workflows/firebase-hosting-pull-request.yml` | PR | build → Firebase プレビューチャネルへ deploy |

どちらも `working-directory: nebulous-nova`・pnpm 10.11.1 で実行し、`FirebaseExtended/action-hosting-deploy@v0`（`entryPoint: ./nebulous-nova`）で `dist/` をデプロイする。lint / format:check は CI に入れていない。

### 必要な GitHub Secrets

| Secret 名 | 用途 |
|-----------|------|
| `FIREBASE_SERVICE_ACCOUNT_SYSTEMTRADE_C9D0B` | Firebase Hosting へのデプロイ権限（`github-action-1052094374@systemtrade-c9d0b` の鍵 JSON） |
| `GSC_INDEXING_SERVICE_ACCOUNT` | Indexing API 用（失敗してもデプロイは止めない） |

> 2026-03-31〜12-04 は、このシークレットに別プロジェクト（systemtrade-487101）の鍵が入っていたため、CI デプロイがすべて `Invalid JWT Signature` で失敗していた。デプロイが失敗したら、まずシークレットの `project_id` を疑う。

### Firebase 設定ファイル

| ファイル | 内容 |
|----------|------|
| `nebulous-nova/firebase.json` | `dist/` を公開、キャッシュヘッダー設定 |
| `nebulous-nova/.firebaserc` | プロジェクト ID `systemtrade-c9d0b` にバインド |

### 記事公開フロー

```bash
# 記事を追加・更新して push するだけで自動デプロイ
git add nebulous-nova/src/data/blog/記事.md
git commit -m "post: 記事タイトル"
git push origin main
```
