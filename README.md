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

## 開発メンバー

- メンバー名を追加予定