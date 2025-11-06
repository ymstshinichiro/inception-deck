# Inception Deck

Next.jsとSupabaseを使ったインセプションデッキ作成サービス

## 📋 概要

「アジャイルサムライ」に登場するインセプションデッキをオンラインで作成・管理できるサービスです。

### 主な機能
- ユーザー認証（メールリンク方式）
- 複数のインセプションデッキを作成・管理
- 10項目のセクションごとに編集・保存
- ダッシュボードでデッキ一覧表示

## 🛠 技術スタック

- **フロントエンド**: Next.js 16 (App Router), TypeScript, Tailwind CSS
- **バックエンド**: Supabase (認証、データベース、API)
- **インフラ**: Docker Compose

## 🚀 ローカル開発環境のセットアップ

### 必要な環境

- Docker Desktop (macOS / Windows) または Docker Engine (Linux)
- Git

### 起動手順

1. **リポジトリをクローン**

```bash
git clone <repository-url>
cd inception_deck
```

2. **環境変数の設定**

`.env`ファイルはすでに`docker/.env.example`からコピー済みです。
必要に応じて以下の値を変更してください：

```bash
# メール認証設定（開発環境では Inbucket を使用）
SITE_URL=http://localhost:3000
ADDITIONAL_REDIRECT_URLS=http://localhost:3000/auth/callback

# パスワード（本番環境では必ず変更すること）
POSTGRES_PASSWORD=your-super-secret-and-long-postgres-password
DASHBOARD_USERNAME=supabase
DASHBOARD_PASSWORD=this_password_is_insecure_and_should_be_updated
```

3. **Dockerコンテナを起動**

```bash
docker compose up -d
```

初回起動時は以下のイメージがダウンロードされ、時間がかかります：
- Supabase 関連サービス（約 10 個）
- Next.js アプリケーション

4. **起動確認**

すべてのサービスが起動したか確認：

```bash
docker compose ps
```

すべてのサービスが `healthy` または `running` になっていればOKです。

### アクセス方法

- **Next.js アプリケーション**: http://localhost:3000
- **Supabase Studio (管理画面)**: http://localhost:8000
  - ユーザー名: `supabase`
  - パスワード: `this_password_is_insecure_and_should_be_updated`
- **Supabase API**: http://localhost:8000/rest/v1/
- **Inbucket (メール確認用)**: http://localhost:54324

### 停止方法

```bash
docker compose down
```

データを完全に削除する場合：

```bash
docker compose down -v
rm -rf docker/volumes/db/data
```

## 📊 データベース構成

### テーブル設計

#### `inception_decks`
ユーザーが作成したインセプションデッキを管理

| カラム | 型 | 説明 |
|--------|------|------|
| id | uuid | 主キー |
| user_id | uuid | ユーザーID（auth.users への外部キー） |
| title | text | デッキのタイトル |
| summary | text | 短い説明（任意） |
| status | text | ステータス（draft/published） |
| created_at | timestamptz | 作成日時 |
| updated_at | timestamptz | 更新日時 |

#### `deck_sections`
各デッキの10項目を管理

| カラム | 型 | 説明 |
|--------|------|------|
| id | uuid | 主キー |
| deck_id | uuid | デッキID |
| section_key | deck_section_key | セクション識別子（enum型） |
| title | text | セクション見出し |
| content | text | 編集内容 |
| order_index | int | 並び順（0〜9） |
| updated_at | timestamptz | 更新日時 |

### セクション一覧（10項目）

1. `why_are_we_here` - 我々はなぜここにいるのか
2. `elevator_pitch` - エレベーターピッチ
3. `product_box` - パッケージデザイン
4. `neighbors` - ご近所さんを探せ
5. `problems` - 解決すべき課題
6. `risks` - 夜も眠れない理由
7. `history` - これまでのあらすじ
8. `goals` - ゴールを描こう
9. `roles` - 誰が何をするのか
10. `first_steps` - 最初の一歩

## 🔧 開発コマンド

### Next.jsアプリの再ビルド

```bash
docker compose up --build app
```

### ログの確認

```bash
# 全サービスのログ
docker compose logs -f

# 特定サービスのログ
docker compose logs -f app
docker compose logs -f db
```

### データベースへの接続

```bash
# psqlで接続
docker exec -it supabase-db psql -U postgres -d postgres
```

### Supabase Studioでのテーブル作成

1. http://localhost:8000 にアクセス
2. SQL Editorを開く
3. 以下のSQLを実行：

```sql
-- deck_section_key enum型の作成
CREATE TYPE deck_section_key AS ENUM (
  'why_are_we_here',
  'elevator_pitch',
  'product_box',
  'neighbors',
  'problems',
  'risks',
  'history',
  'goals',
  'roles',
  'first_steps'
);

-- inception_decksテーブル
CREATE TABLE inception_decks (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  summary TEXT,
  status TEXT DEFAULT 'draft',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- deck_sectionsテーブル
CREATE TABLE deck_sections (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  deck_id UUID NOT NULL REFERENCES inception_decks(id) ON DELETE CASCADE,
  section_key deck_section_key NOT NULL,
  title TEXT NOT NULL,
  content TEXT NOT NULL DEFAULT '',
  order_index INT NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE (deck_id, section_key)
);

-- Row Level Security (RLS) の有効化
ALTER TABLE inception_decks ENABLE ROW LEVEL SECURITY;
ALTER TABLE deck_sections ENABLE ROW LEVEL SECURITY;

-- RLS ポリシー: ユーザーは自分のデータのみアクセス可能
CREATE POLICY "Users can CRUD their own decks"
  ON inception_decks
  FOR ALL
  USING (auth.uid() = user_id);

CREATE POLICY "Users can CRUD their own sections"
  ON deck_sections
  FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM inception_decks
      WHERE inception_decks.id = deck_sections.deck_id
      AND inception_decks.user_id = auth.uid()
    )
  );

-- インデックス作成
CREATE INDEX idx_decks_user_id ON inception_decks(user_id);
CREATE INDEX idx_sections_deck_id ON deck_sections(deck_id);
```

## 🔐 認証フロー

1. ユーザーがメールアドレスを入力
2. Supabase AuthがMagic Linkを送信
3. ユーザーがメールのリンクをクリック
4. `/auth/callback`でセッション確立
5. `/dashboard`にリダイレクト

開発環境では Inbucket (http://localhost:54324) で送信メールを確認できます。

## 📝 今後の開発タスク

- [ ] 認証UI実装（ログイン/ログアウト）
- [ ] ダッシュボードページ実装
- [ ] デッキ一覧表示
- [ ] デッキ作成機能
- [ ] セクション編集画面
- [ ] プレビュー/印刷機能
- [ ] エクスポート機能（Markdown/PDF）

## 🤝 コントリビューション

プルリクエストを歓迎します！大きな変更の場合は、まずIssueを開いて変更内容を議論してください。

## 📄 ライセンス

MIT
