# CRUD Demo App (React + Supabase + Netlify)

React, Node.js environment, Supabase, and Netlify を使用したCRUD（登録・参照・更新・削除）デモアプリです。

## セットアップ手順 (Local Development)

### 1. 依存関係のインストール

```bash
npm install
```

### 2. Supabase設定

1.  [Supabase](https://supabase.com/) で新規プロジェクトを作成します。
2.  SQLエディターで以下のSQLを実行してテーブルを作成します。

```sql
create table items (
  id uuid default gen_random_uuid() primary key,
  name text not null,
  description text,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- RLS (Row Level Security) を無効にするか、ポリシーを設定してください。
-- デモ用として一時的に無効にする場合:
alter table items disable row level security;
```

3.  Project Settings > API から `Project URL` と `anon` key (public) を取得します。

### 3. 環境変数の設定

`.env.example` をコピーして `.env.local` を作成し、先ほど取得したキーを設定します。

```bash
cp .env.example .env.local
```

`.env.local` の内容:
```
VITE_SUPABASE_URL=あなたのProject URL
VITE_SUPABASE_ANON_KEY=あなたのanon key
```

### 4. アプリの起動

```bash
npm run dev
```

ブラウザで `http://localhost:5173` にアクセスし、動作を確認してください。

## Netlifyへのデプロイ手順

1.  このプロジェクトをGitHubリポジトリにPushします。
2.  [Netlify](https://www.netlify.com/) にログインし、"Add new site" > "Import from an existing project" を選択します。
3.  GitHubを選択し、対象のリポジトリを選びます。
4.  Build settings は通常そのままでOKです (Build command: `npm run build`, Publish directory: `dist`)。
5.  **Environment variables** (Show advanced) に、`.env.local` と同じ変数を設定します。
    - `VITE_SUPABASE_URL`
    - `VITE_SUPABASE_ANON_KEY`
6.  "Deploy site" をクリックします。

以上で公開完了です。
