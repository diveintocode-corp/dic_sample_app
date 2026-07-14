# DIC Sample App

Taskの登録・表示・編集・削除を学ぶための、教材用のRuby on Railsサンプルアプリです。

## 動作環境

- Ruby 4.0.5
- Ruby on Rails 8.1.3
- Bundler 4.0.10
- PostgreSQL 18.4
- Node.js 24.18.0
- Yarn 1.22.22

## セットアップ

PostgreSQLを起動したうえで、次のコマンドを実行してください。

```bash
bundle install
yarn install --frozen-lockfile
bundle exec rails db:prepare
```

## 起動

```bash
bundle exec rails server
```

ブラウザで `http://localhost:3000` を開きます。

## テストと互換性確認

このリポジトリには自動テストファイルが含まれていません。Railsの起動、autoload、route、assetを確認するには次を実行します。

```bash
bundle exec rails runner "puts RUBY_VERSION; puts Rails.version"
bundle exec rails zeitwerk:check
bundle exec rails routes
bundle exec rake shakapacker:compile
```

## 環境変数

developmentおよびtest環境では必須の環境変数はありません。production環境では、構成に応じて次を設定します。

- `EC2_DEPLOY_APP_DATABASE_PASSWORD`: production用PostgreSQLパスワード
- `DATABASE_URL`: production用DB接続先をURLで指定する場合
- `RAILS_MASTER_KEY`: encrypted credentialsを利用する場合
- `RAILS_SERVE_STATIC_FILES`: Railsから静的ファイルを配信する場合
