# いどばた政策

> **この repo は、[いどばた本家](https://github.com/digitaldemocracy2030/idobata) の `policy/` を履歴ごと分けたものです（2026-12-23）。**
> 今後の扱い（開発を続けるか、public archive にするか）は検討中です。開発の中心は、[いどばたビジョン](https://github.com/digitaldemocracy2030/idobata)に移っています。

いどばた全体の案内（活用事例や、目的に合うアプリケーションの探し方）は、[dd2030.org のいどばたのページ](https://dd2030.org/idobata/)にあります。

Web で公開した文書（Markdown）を読みながら AI と話し、改善の提案を GitHub の Pull Request として出せるアプリケーションです。政策の案に限らず、「叩き台をみんなで更新する」使い方ができます。[デジタル民主主義2030](https://dd2030.org/) のプロジェクトで作られました。

1. 文書を Web で公開し、誰でも読めるようにする
2. 利用者が AI と話しながら、考えを深め、文案を整える
3. 提案が GitHub の Pull Request になり、議論を経て文書に反映される

## 構成

```
.
├── frontend/  # 画面（React + TypeScript、Vite）。GitHub からは読むだけ
├── backend/   # バックエンド（Node.js、Express、PostgreSQL）。commit と PR の作成は、ここから GitHub に直接行う
├── project/   # 開発時の設計のメモ（2025 年。フォルダ名などは当時のまま）
└── docs/      # 開発者向けの文書
```

## 動かす

GitHub App が無くても、モックの構成で画面と AI のチャットを試せます。[開発環境構築ガイド](./docs/development-setup.md)を見てください。

## 本家から移ってきた方へ

- **安定した版を使いたい**: 本家の [v1.0](https://github.com/digitaldemocracy2030/idobata/releases) にも、いどばた政策が入っています。次の版が出るまでの間、重大な不具合と脆弱性の修正はそちらにも入ります
- **この repo に移る**: フォルダが 1 段上がりました（`policy/backend` → `backend`、`policy/frontend` → `frontend`）。`.env` と秘密鍵、DB のデータの移し方は、[開発環境構築ガイド](./docs/development-setup.md#本家の-repo-から移る)にあります
- **commit メッセージの `idobata-123`**: 本家の Issue・PR の 123 番のことです。例: `idobata-544` は https://github.com/digitaldemocracy2030/idobata/pull/544
- **これまでの Issue**: 本家の [`policy-editor` のラベル](https://github.com/digitaldemocracy2030/idobata/issues?q=is%3Aissue+label%3Apolicy-editor)にあります。扱いが決まるまで、いどばた政策の Issue は本家に立ててください

## 貢献とライセンス

- 貢献のしかた: [docs/CONTRIBUTING.md](./docs/CONTRIBUTING.md)
- 脆弱性の報告: [SECURITY.md](./SECURITY.md)
- ライセンス: [GNU General Public License v3.0](./LICENSE)
