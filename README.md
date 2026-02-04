# Go + Next.js Monorepo Template

Go + Next.js のモノレポ構成テンプレート

## 技術スタック

### Frontend (apps/web)
- **Next.js 15** - React フレームワーク
- **Panda CSS** - ゼロランタイム CSS-in-JS
- **Ark UI** - ヘッドレス UI コンポーネント
- **Storybook** - コンポーネントカタログ
- **Biome** - リンター/フォーマッター

### Backend (apps/api)
- **Go** - REST API サーバー
- **PostgreSQL** - データベース
- **Docker** - コンテナ化

### Infrastructure
- **pnpm workspaces** - モノレポ管理
- **Turborepo** - ビルドキャッシュ/タスク並列化
- **Vercel** - フロントエンドデプロイ
- **Railway** - バックエンドデプロイ

## クイックスタート

### 1. テンプレートから新規プロジェクト作成

```bash
# GitHub の "Use this template" ボタンを使用
# または
git clone https://github.com/yourname/go-nextjs-monorepo-template.git my-app
cd my-app
rm -rf .git
git init
```

### 2. プロジェクト名を変更

以下のファイルを編集して `myapp` を自分のプロジェクト名に変更:

- `package.json` - `name` と `scripts` 内の `@myapp/*`
- `apps/web/package.json` - `name` を `@yourapp/web` に
- `apps/api/go.mod` - モジュールパスを変更
- `docker-compose.yml` - サービス名・DB名を変更

### 3. 依存関係のインストール

```bash
pnpm install
```

### 4. 開発サーバーの起動

```bash
# フロントエンドのみ
pnpm dev:web

# バックエンド（Docker）
docker compose up -d

# または Go 直接実行
pnpm dev:api
```

## 必要要件

- Node.js 24+ (推奨: [proto](https://moonrepo.dev/proto)で管理)
- pnpm 10+
- Go 1.23+
- Docker (ローカル開発用)

### Node.jsバージョン管理

このテンプレートは[proto](https://moonrepo.dev/proto)を使用したNode.jsバージョン管理に対応しています。

```bash
# protoのインストール（初回のみ）
curl -fsSL https://moonrepo.dev/install/proto.sh | bash

# プロジェクトディレクトリで自動的に正しいNode.jsバージョンが使用される
cd my-app
node --version  # v24.13.0
```

`.prototools`ファイルでNode.jsバージョンを管理しています。

## 開発

### ローカル開発（Docker使用）

```bash
# API + PostgreSQL を起動
docker compose up -d

# ログ確認
docker compose logs -f api

# 停止
docker compose down
```

### 個別起動

```bash
# すべてのアプリを起動
pnpm dev

# フロントエンドのみ
pnpm dev:web

# バックエンドのみ
pnpm dev:api
```

## ビルド

```bash
# すべてビルド
pnpm build

# 個別ビルド
pnpm build:web
pnpm build:api

# Docker イメージビルド
docker build -t myapp-api ./apps/api
```

## デプロイ

### フロントエンド（Vercel）

1. Vercel でプロジェクトをインポート
2. 設定:
   - Root Directory: `apps/web`
   - Framework Preset: `Next.js`
   - Install Command: `cd ../.. && pnpm install`
   - Build Command: `pnpm build`
3. 環境変数を設定:
   - `NEXT_PUBLIC_API_URL`: Railway の API URL

### バックエンド（Railway）

1. Railway でプロジェクト作成
2. PostgreSQL を追加
3. GitHub リポジトリを接続
4. 設定:
   - Root Directory: `apps/api`
   - Builder: Dockerfile
5. 環境変数は自動設定される

## ディレクトリ構成

```
.
├── .prototools           # Node.js バージョン管理（proto）
├── apps/
│   ├── web/              # Next.js フロントエンド
│   │   ├── src/
│   │   │   ├── app/      # App Router
│   │   │   └── components/
│   │   └── package.json
│   └── api/              # Go バックエンド
│       ├── main.go
│       ├── Dockerfile
│       └── go.mod
├── packages/             # 共有パッケージ（将来用）
├── docker-compose.yml    # ローカル開発環境
├── pnpm-workspace.yaml   # ワークスペース設定
├── turbo.json            # Turborepo 設定
└── package.json          # ルート設定
```

## ライセンス

MIT
