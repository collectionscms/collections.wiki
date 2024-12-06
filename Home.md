Welcome to the Collections wiki!

## 起動方法

### 開発者として使う手順

~~~sh
clone project
cd collections/

mv .env.sample .env
vi .env # edit database settings

yarn migrate:latest
yarn seed:dev

vim /etc/hosts

サブドメインログインをするため以下を追加
ref: https://github.com/nextauthjs/next-auth/discussions/4089#discussioncomment-2290660

127.0.0.1       test.com
127.0.0.1       app.test.com
127.0.0.1       us.test.com
127.0.0.1       ja.test.com

yarn dev
~~~

### Docker で起動する方法

- `*.test.com` の自己証明書取得
  - https://qiita.com/ohakutsu/items/814825a76b5299a96661
- ホストマシンの /etc/ssl に配置

※ localhost でつなぎたいけど Auth.js が動かない

~~~sh
Docker を起動
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up

HTTPS でログイン
https://app.test.com/admin/auth/login

Docker を落とす
docker-compose -f docker-compose.yml -f docker-compose.dev.yml down
~~~

## コミットルール
- Semantic Commit Messages
  - https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716

## 構成
- collections
  - CMS
- /docs
  - HP、ドキュメント
- /templates
  - CMS拡張のテンプレート

## npm

- [Plugin text generator](https://www.npmjs.com/package/@collectionscms/plugin-text-generator)

## npmへのアップロード方法

1. `npm run compile` /dist が更新されていることを確認
1. `cd dist/`
1. `RELEASE=true npm publish`

## ベンチマーク
- [Payload](https://github.com/payloadcms/payload)
- [Directus](https://github.com/directus/directus)