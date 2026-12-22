# AGENTS.md

AI のコーディングエージェント向けの、このリポジトリで作業するときの約束と注意点です。Claude Code は `CLAUDE.md`（`@AGENTS.md` の 1 行）を経由してこのファイルを読みます。人間向けの説明は [README](./README.md) と [docs/](./docs/) にあります。

いどばた政策のリポジトリです。2026-12-23 に [いどばた本家](https://github.com/digitaldemocracy2030/idobata) の `policy/` から分けました。npm workspaces で、`frontend`（React + TypeScript、Vite）と `backend`（Node.js、Express、PostgreSQL／drizzle）の 2 つがあります。

## よく使うコマンド

```bash
npm ci              # 依存を入れる（CI と同じ。node 24）
npm run check       # lint（Biome）+ 型検査 + テスト。CI はこれを走らせる
npm run format      # Biome で整形
```

## 作業の約束

- 文書・コメント・コミットメッセージ・PR は日本語で書いてください
- 変更を出す前に `npm run check` を通してください
- PR テンプレートの CLA への同意のチェックは、コントリビュータ本人が読んで付けるものです。エージェントが代わりに付けないでください
- `.env` や鍵のファイルをコミットしないでください。脆弱性は [SECURITY.md](./SECURITY.md) の方法で知らせてください

## つまずきやすい点

- **commit メッセージの `idobata-123` は、本家の Issue・PR の 123 番です。** `project/` と古い Issue のパス（`policy-edit/`、`policy/`、`mcp/`）は当時のままです
- **backend のイメージのビルドには `backend/secrets/github-key.pem` が要ります。** 試すだけならダミーの鍵で構いません
- **テーブルは自動では作られません。** 初回は migration を実行します（[開発環境構築ガイド](./docs/development-setup.md)）
- **既定の LLM モデルは提供終了することがあります。** チャットが 500 になったら、`.env` の `POLICY_LLM_MODEL` で差し替えます
- **Safari の日本語入力では、変換を確定する Enter の `isComposing` が `false` で届きます。** Enter で送信する入力欄では、`keyCode` の 229 も見てください
