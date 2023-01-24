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

// prisma
yarn prisma:migrate
yarn prisma:seed

npm run dev
~~~

## コミットルール
- Semantic Commit Messages
  - https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716

## 構成
- superfast
  - CMS　UI層
- superfast-core
  - CMS　ビジネスロジック層
- create-superfast-app
  - エンドユーザー向けアプリインストーラー

## npm

- [Superfast](https://www.npmjs.com/package/superfastcms)
- [Superfast Core](https://www.npmjs.com/package/superfast-core)
- [Create Superfast App](https://www.npmjs.com/package/create-superfast-app)

## npmへのアップロード方法

1. `npm run compile` /dist が更新されていることを確認
1. `cd dist/`
1. `npm publish`

## ベンチマーク
- [Payload](https://github.com/payloadcms/payload)
- [Directus](https://github.com/directus/directus)