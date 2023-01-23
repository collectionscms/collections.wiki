Welcome to the Superfast wiki!

## 起動方法

### for Customer

~~~sh
npx create-superfast-app my-app
~~~

インストールされるverが古い場合は、`npx clear-npx-cache` を実行してキャッシュを削除してください。

### for Developer

~~~sh
clone project
cd superfast/

npm run dev
~~~

## コミットルール
- Semantic Commit Messages
  - https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716

## 構成
TBA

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