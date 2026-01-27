# My AI App

RIZAP産学連携TechJam「AIアプリ」

## 技術スタック

- **フロントエンド**: Next.js
- **バックエンド**: Python, FastAPI
- **データベース**: Supabase
- **インフラ**: Docker
- **バージョン管理**: Git (GitHub)

## セットアップ方法

### 必要な環境
- Docker
- Node.js 24.x
- Python 3.12.x

### 起動手順（仮）

1. リポジトリをクローン
```bash
git clone https://github.com/wkbys01/TechJam-RIZAP-app.git
cd ai-app
```

2. 環境変数を設定
```bash
cp .env.example .env
# .envファイルを編集してSupabaseの情報を入力
```

3. Dockerで起動
```bash
docker-compose up --build
```

4. アクセス
- フロントエンド: http://localhost:3100
- バックエンドAPI: http://localhost:8100

## ブランチ命名規則

ブランチ名はプレフィックス、作業者名、簡潔な説明で構成します：

### 形式
```
プレフィックス/作業者名/機能名
```

### プレフィックス
- `feature/` 新機能の開発
- `fix/` バグ修正
- `docs/` ドキュメントのみの変更
- `refactor/` リファクタリング

### 命名例
```bash
feature/tanaka/user-login
feature/suzuki/ai-chat-interface
fix/sato/login-error
fix/tanaka/api-connection
docs/yamada/setup-guide
refactor/suzuki/api-structure
```

## コミットメッセージ規約

プレフィックスを使用してコミットの種類を明確にします：

- `feat:` 新機能の追加
- `fix:` バグ修正
- `docs:` ドキュメントのみの変更
- `chore:` その他の変更（設定、依存関係など）

例: `git commit -m "feat: ユーザー登録機能を追加"`


## 開発メンバー

- メンバー名を追加予定