# 開発環境構築ガイド

Docker Compose でいどばた政策を動かす手順です。[Docker](https://www.docker.com/get-started) と、migration のために Node.js 24 が要ります。

## 試す（GitHub App なし）

画面と AI のチャットを試せます。GitHub への書き込み（commit や PR の作成）はできません。

1. `.env` を用意します。

   ```bash
   git clone https://github.com/digitaldemocracy2030/idobata-policy.git
   cd idobata-policy
   cp .env.template .env
   ```

   次の 2 つを設定します。
   - `OPENROUTER_API_KEY`: [OpenRouter](https://openrouter.ai/) の API キー
   - `VITE_USE_MOCK_GITHUB_CLIENT=true`

2. イメージのビルドに秘密鍵のファイルが要るので、ダミーを置きます。

   ```bash
   mkdir -p backend/secrets
   openssl genrsa -out backend/secrets/github-key.pem 2048
   ```

3. 起動します。

   ```bash
   docker compose up --build -d
   ```

4. DB のテーブルを作ります（初回だけ）。

   ```bash
   npm ci
   cd backend
   DATABASE_URL=postgresql://postgres:password@localhost:5433/policy_db npm run db:migrate
   cd ..
   ```

5. [http://localhost:5174](http://localhost:5174) を開きます。

## GitHub とつなぐ

1. GitHub App を作り、対象のリポジトリにインストールします。権限は Contents と Pull requests の Read & write、Metadata の Read-only です。
2. ダウンロードした秘密鍵を `backend/secrets/github-key.pem` に置きます。
3. `.env` で次を設定します。
   - `VITE_USE_MOCK_GITHUB_CLIENT=false`
   - `GITHUB_APP_ID`・`GITHUB_INSTALLATION_ID`
   - `GITHUB_TARGET_OWNER`・`GITHUB_TARGET_REPO`: 対象のリポジトリ
   - `GITHUB_BASE_BRANCH`: PR を出す先のブランチ
   - `GITHUB_TARGET_PATH`（任意）: 閲覧と編集を、特定のフォルダの下に限るとき
4. `docker compose up --build -d` で作り直します。秘密鍵はビルドの時にイメージに入るので、**このイメージを公開の場所に置かないでください**。

ほかの変数（サイト名、色、最初の挨拶など）は `.env.template` に説明があります。

## 本家の repo から移る

本家（digitaldemocracy2030/idobata）の `policy/` で動かしていた環境を移す手順です。DB には AI との対話のログが入っています。残さなくてよければ、2 と 4 は飛ばせます。

1. 本家のフォルダで、`policy/` のある版にいることを確かめます。`git pull` で消えていたら、`git fetch origin && git switch v1.0` で戻します。

2. 本家のフォルダで、DB を書き出します。

   ```bash
   docker compose up -d --wait postgres-policy
   docker compose exec -T postgres-policy pg_dump -U postgres policy_db > ../policy_db.sql
   ```

3. 本家の側のいどばた政策のコンテナを止めて消します（コンテナの名前とポートが同じため）。データのボリュームは消えません。

   ```bash
   docker compose rm -sf policy-frontend policy-backend postgres-policy
   ```

4. この repo のフォルダで、DB に読み込みます。

   ```bash
   cp ../idobata/.env .env   # 本家のフォルダの場所に合わせてください
   docker compose up -d --wait postgres-policy
   docker compose exec -T postgres-policy psql -U postgres -d policy_db < ../policy_db.sql
   ```

5. 秘密鍵を移して、起動します。migration は要りません（2 と 4 を飛ばしたときは「試す」の 4 を実行します）。

   ```bash
   mkdir -p backend/secrets
   cp ../idobata/policy/backend/secrets/github-key.pem backend/secrets/
   docker compose up --build -d
   ```

## うまく動かないとき

- **チャットが 500 になる**: LLM のモデルの提供が終わっているかもしれません。`docker compose logs policy-backend` に 404 が出ていたら、`.env` の `POLICY_LLM_MODEL` を [OpenRouter で今あるモデル](https://openrouter.ai/models)に替え、`docker compose up -d policy-backend` で作り直します
- **イメージのビルドが失敗する**: `backend/secrets/github-key.pem` があるかを確かめます
- **`relation "interaction_logs" does not exist` と出る**: migration を実行します。ログの保存に失敗しても、チャットの返事は返ります
- **backend のコードを変えても反映されない**: backend はビルドしたものを動かしています。`docker compose up --build -d policy-backend` で作り直します。画面は自動で反映されます
