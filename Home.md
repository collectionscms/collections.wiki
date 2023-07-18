Welcome to the Superfast wiki!

## 起動方法

### エンドユーザーとして使う手順

~~~sh
npx create-superfast-app@latest my-app
~~~

インストールされるverが古い場合は、`npx -y clear-npx-cache` を実行してキャッシュを削除してください。


### 開発者として使う手順

~~~sh
clone project
cd superfast/

mv .env.sample .env
vi .env # edit database settings

yarn migrate:latest
yarn seed:dev

yarn dev
~~~

## コミットルール
- Semantic Commit Messages
  - https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716

## 構成
- superfast
  - CMS
- create-superfast-app
  - エンドユーザー向けアプリインストーラー

## npm

- [Superfast](https://www.npmjs.com/package/superfastcms)
- [Create Superfast App](https://www.npmjs.com/package/create-superfast-app)

## npmへのアップロード方法

1. `npm run compile` /dist が更新されていることを確認
1. `cd dist/`
1. `release=true npm publish`

## ツール
### webpack-bundle-analyzer
.env に以下を追加する
```
WEBPACK_BUNDLE_ANALYZER=true
```

## ベンチマーク
- [Payload](https://github.com/payloadcms/payload)
- [Directus](https://github.com/directus/directus)