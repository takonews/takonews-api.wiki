## URL設計

RESTfulを指向する。またバージョンはURLに含まれる。
つまり、

* GET /api/v2/articles

のようにアクセスする。

## 返却値

返却値はレスポンスボディとレスポンスヘッダに含まれる。

### レスポンスヘッダ

X-Total-CountとLink要素がある。
X-Total-Countは返ってきた記事の総数を示す。
Linkはページング情報を示す。

### レスポンスボディ

```json
 [
    {
      id: 1, // ニュースのID 
      title: "TITLE",                    // ニュースのタイトル
      source: "SOURCE",                  // ニュースソース
      source_url: "http:..",             // 参照元リンク
      published_at: "2015-02-20 9:00:00" // rubyのdatetime型
    },
    // ...
  ]
```

## 認証

ベーシック認証を使っている。
このことに伴ってhttpsでのアクセスしか受け付けていない。

## クエリパラメータ

現在sort, fields, start-date, end-date, titleが使用可能。

### sort

例えばidについて昇順でソートしたい場合は?sort=-idとする。
逆に降順でソートしたい場合は?sort=idとする。
デフォルトでは?sort=-published_atでソートされる。

### start-date, end-date

start-dateは開始日、end-dateは終了日を示す。
指定する日付は2000-01-01のようにする。
デフォルトでは今日のarticlesを返すようになっている。

### title

titleについて検索をかける。
現状1単語の部分一致検索のみである。

### page[offset]

オフセット値を定める。デフォルトは0

### page[limit]

リミットを定める。デフォルトは20。

## リファレンス

[翻訳: WebAPI 設計のベストプラクティス](http://qiita.com/mserizawa/items/b833e407d89abd21ee72#restful-%E3%81%AA-url-%E3%81%AB%E3%81%97%E3%82%88%E3%81%86)

[GoogleのWebAPI設計とWebAPI設計のベストプラクティスを比較してみる](http://qiita.com/howdy39/items/3b2b14ce73ec44c54f7b#%E3%81%84%E3%81%A4%E4%BD%95%E6%99%82%E3%82%82ssl-%E9%80%9A%E4%BF%A1%E3%82%92%E4%BD%BF%E3%81%8A%E3%81%86)

[Core Reporting API - リファレンス ガイド](https://developers.google.com/analytics/devguides/reporting/core/v3/reference?hl=ja#filters)

[json-api](http://jsonapi.org/format/)

## 現状
|項目|Takonews|補足|
|------|:---:|---|
|RESTful な URL にしよう|○||
|いつ何時も、SSL 通信を使おう|○||
|かっこいい仕様書を作ろう|○||
|バージョンは URL に含めよう|○||
|フィルタ・ソート・検索はリクエストパラメータでやろう|○||
|レスポンスのフィールドを絞れるようにしよう|○||
|作成・更新の後は変更後の情報をフルで返そう|○||
|HATEOAS を採用するのは待とう|○||
|可能な限り JSON で返そう|○||
-|フィールドの命名規則を考えよう|☓|キャメルケース|
+|フィールドの命名規則を考えよう|×|キャメルケース|
|JSON はデフォルトで整形しよう|○||
|要素はラップせずに返そう|○||
|追加・更新時のリクエストボディには JSON を使おう|○||
-|ページング情報はレスポンスヘッダに入れよう|☓|レスポンスボディ内のpageTokenを使用|
-|関連データを埋め込む手段を作ろう|☓|Google内のデータの持ち方的に難しいと思われる|
+|ページング情報はレスポンスヘッダに入れよう|×|レスポンスボディ内のpageTokenを使用|
+|関連データを埋め込む手段を作ろう|×|Google内のデータの持ち方的に難しいと思われる|
|HTTP メソッドを上書きしよう|○||
|リクエスト制限情報はレスポンスヘッダに入れよう|△|Google Developer Consoleを使用|
|トークン認証を使おう|○||
|キャッシュの情報をレスポンスヘッダに入れよう|○||
|ちゃんとしたエラーメッセージを返そう|○||
|HTTP ステータスコードを有効活用しよう|○||