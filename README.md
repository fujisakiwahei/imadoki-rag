# AI Knowledge Base

制作・運用業務における属人化を減らし、新人エンジニアが社内ナレッジへ自力でアクセスできるようにするための AI ナレッジベースである。

v0.1 の主目的は、完璧なナレッジ管理システムではなく、実運用で使われる検索・回答体験を最短で検証することに置く。

## 目的

- Git、環境構築、社内ルール、ドメイン・サーバ契約などのオンボーディング質問に答える。
- Fujisaki さんの頭の中、Slack、メールに散在している情報を、まずは手動で Markdown ナレッジ化する。
- 濱川さんが実際に投げる質問に対して、社内ナレッジを根拠に回答できるかを検証する。
- 将来の SaaS 化を見据え、最初から `org_id` を持つマルチテナント骨組みにする。

## MVP スコープ

含むもの:

- Supabase Auth によるログイン
- 管理者によるナレッジ追加・編集・論理削除
- Markdown textarea + リアルタイムプレビュー
- Agentic Search による質問回答
- 回答の進捗ストリーミング
- 引用元表示
- 👍 / 👎 フィードバック
- 未回答キュー
- 簡易ダッシュボード

含まないもの:

- Slack 連携
- PDF / ファイル取り込み
- ナレッジ自動生成
- 課金・プラン
- セルフサインアップ UI
- pgvector / embedding pipeline

## 技術スタック

| 領域 | 採用 |
|---|---|
| Framework | Nuxt 4 / Vue 3 / TypeScript |
| Package manager | pnpm |
| Styling | Pure CSS / CSS Variables / Native Nesting / scoped style |
| Validation | Zod |
| Markdown | markdown-it + isomorphic-dompurify |
| Auth | Supabase Auth |
| Database | Supabase PostgreSQL |
| Search | PostgreSQL pg_trgm + GIN index |
| AI | Gemini API / `@google/genai` |
| Hosting | Cloudflare Pages + Cloudflare Workers |
| Test | Vitest |

## 起動方法

実装前の設計フェーズでは、このリポジトリにはドキュメントのみを置く。Nuxt 実装後は以下を標準コマンドにする。

```bash
pnpm install
pnpm dev
```

Cloudflare Workers runtime に近い状態で確認する場合:

```bash
pnpm build
pnpm dlx wrangler dev
```

Cloudflare Pages の preview / deploy を使う場合:

```bash
pnpm build
pnpm dlx wrangler pages dev
pnpm dlx wrangler pages deploy
```

## 関連ドキュメント

- [requirements.md](requirements.md): 機能要件・非機能要件
- [architecture.md](architecture.md): システム構成・技術選定理由・設計方針
- [data-model.md](data-model.md): DB 設計・主要テーブル・RLS 方針
- [directory-map.md](directory-map.md): ディレクトリ構成と責務
- [api.md](api.md): API 一覧・入出力・認証要否
- [auth-security.md](auth-security.md): 認証・権限・秘密情報の扱い
- [operations.md](operations.md): デプロイ・環境変数・障害時対応

# imadoki-rag
