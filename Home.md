Welcome to the Superfast wiki!

## 起動方法

### for Customer

~~~sh
npx create-superfast-app my-app
~~~

### for Developer

~~~sh
clone project
cd superfast/

npm run db schema:sync
npm run dev
~~~

## 構成

### DB
接続設定を入れないと、デフォルトでsqliteが使われます。ビルドが成功すると以下にバイナリファイルが生成されます。
`superfast/superfast/.database/database.sqlite`

## npm

- [Superfast](https://www.npmjs.com/package/superfast-cms)
- [Create Superfast App](https://www.npmjs.com/package/create-superfast-app)

## npmへのアップロード方法

1. `npm run compile` /dist が更新されていることを確認
1. `npm run postcompile` /dist にLICENSE, README.md 等のドキュメントがコピーされていることを確認
1. `cd dist/`
1. `npm publish`

## ベンチマーク

- Based on
  - [burdy.io](https://github.com/burdy-io/burdy)
- Benchmark
  - [Payload](https://github.com/payloadcms/payload)
  - [Strapi](https://github.com/strapi/strapi)