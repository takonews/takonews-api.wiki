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

__【論拠】__

従来のAPIではhttpのstatusコードはレスポンスボディに含まれていることが多かった。
しかし、本来statusコードはレスポンスヘッダに存在するものである。
このことからレスポンスヘッダには状態を表すデータが入るべきであるので、ページ情報やstatusコード等は
積極的にレスポンスヘッダに含むことにする。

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

__【論拠】__

公開APIでもない限り認証は必須。ベーシック認証では不安は残るが、扱う情報には機密情報は含まれないので楽さをとった。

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

ページングについてはページベース、オフセットベース、カーソルベースがあるがここでは
オフセットベースを選択した。ページベースとオフセットベースは正直好みの違いでしかない。
カーソルベースは実際にUIでページングを行う時に気持ち悪い気がする。

### page[limit]

リミットを定める。デフォルトは20。

## リファレンス

[翻訳: WebAPI 設計のベストプラクティス](http://qiita.com/mserizawa/items/b833e407d89abd21ee72#restful-%E3%81%AA-url-%E3%81%AB%E3%81%97%E3%82%88%E3%81%86)

[GoogleのWebAPI設計とWebAPI設計のベストプラクティスを比較してみる](http://qiita.com/howdy39/items/3b2b14ce73ec44c54f7b#%E3%81%84%E3%81%A4%E4%BD%95%E6%99%82%E3%82%82ssl-%E9%80%9A%E4%BF%A1%E3%82%92%E4%BD%BF%E3%81%8A%E3%81%86)

[Core Reporting API - リファレンス ガイド](https://developers.google.com/analytics/devguides/reporting/core/v3/reference?hl=ja#filters)

[json-api](http://jsonapi.org/format/)
