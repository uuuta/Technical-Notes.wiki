# Elastic系の覚書き

## ■セットアップ
### 関連ツール
**elasticsearch-head**  
elasticsearch-headというプラグインが使いやすいようだ。WebUIでElasticSearchの中身を確認できる。  
5.xからはpluginでインストールできない。
インストール方法は以下が参考になる。  
-  [Elasticserach 5.2.1 で elasticsearch-head を利用する](http://goodbyegangster.hatenablog.com/entry/2017/03/16/084924)
-  [GitHub - mobz/elasticsearch-head: A web front end for an elastic search cluster](https://github.com/mobz/elasticsearch-head)※公式

**Sence**  
SenseはElasticsearchを開発しているElastic社が提供するAPI発行するための便利機能が詰まったWEBツール。  
Kibana5.xはブラグインとしてデフォルトで入っている。  
devtoolメニューから利用可能。

---
## ■ElasticSearchとKibanaの連携について
KibanaはElasticSearchに格納されているデータの可視化ツール。  
Kibanaに可視化対象のIndexを指定することで、RESTを使って、ElasticSearchへアクセスを行い、データを可視化する。  
この時、適切なデータタイプでElasticSearchにデータ格納しおけば、地理情報を地図上に表示できる。

---
## ■index,type定義
- **index(索引)**  
  「my_index」にindexの名前を入れる。
  ```text
  $ curl -XPUT http://localhost:9200/my_index/
  {"ok":true,"acknowledged":true}
  ```
- **type(種類) mapping**  
  「my_type」にtypeの名前を入れる。  
  「properties」がRDBで言うテーブルのカラム定義であり、「field1-2,add_date」等が個々のカラム定義にあたる。  
  個々のカラムはデータタイプ（属性）を定義する。
  ```text
  $ curl -XPUT http://localhost:9200/my_index/my_type/_mapping -d '{
  >        "my_type" : {
  >            "properties"   : {
  >                "field1"   : { "type" : "string" },
  >                "field2"   : { "type" : "string" },
  >                "add_date" : { "type" : "date", "format":"yyyy/MM/dd"}
  >            }
  >        }
  >    }'
  {"ok":true,"acknowledged":true}
  ```

---
## ■documentの登録
- **PUT（documentのidを指定）で登録**  
  PUTはURLでdocment-idを指定する。（PUTはURLを指定してオブジェクトを作成する用途なので）
  ```text
  $ curl -XPUT http://localhost:9200/my_index/my_type/1 -d '
  >     {
  >       "field1"    : "ID1のフィールド１※例なので特に意味なし",
  >       "field2"    : "ID1のフィールド２※例なので特に意味なし",
  >       "add_date"  : "'`/bin/date +%Y/%m/%d`'"
  >     }'
  {"ok":true,"_index":"my_index","_type":"my_type","_id":"1","_version":1}
  ```
  ```text
  $ curl -XPUT http://localhost:9200/my_index/my_type/2 -d '
  >     {
  >       "field1"    : "ID2のフィールド１※例なので特に意味なし",
  >       "field2"    : "ID2のフィールド２※例なので特に意味なし",
  >       "add_date"  : "'`/bin/date +%Y/%m/%d`'"
  >     }'
  {"ok":true,"_index":"my_index","_type":"my_type","_id":"1","_version":1}
  ```

- **POST（documentのidは自動付与）で登録**  
  POSTはidを指定しない。（POSTはURL上のオブジェクト更新（※無ければ作成）する用途なので）
  ```text
  $ curl -XPOST http://localhost:9200/my_index/my_type/ -d '
  >     {
  >       "field1"    : "自動IDのフィールド１※例なので特に意味なし",
  >       "field2"    : "自動IDのフィールド２※例なので特に意味なし",
  >       "add_date"  : "'`/bin/date +%Y/%m/%d`'"
  >     }'
  {"ok":true,"_index":"my_index","_type":"my_type","_id":"7dMvxc7iSZmkFVU2hVoOKw","_version":1}
  ```
---
## ■documentの取得
- **document-idを指定して取得**  
  ```text
  $ curl -XGET http://localhost:9200/my_index/my_type/1
  {"_index":"my_index","_type":"my_type","_id":"1","_version":1,"exists":true, "_source" :
    {
      "field1"    : "ID1のフィールド１※例なので特に意味なし",
      "field2"    : "ID1のフィールド２※例なので特に意味なし",
      "add_date"  : "2013/11/01"
    }
  }
  ```
- **fieldのみを指定して取得**  
  ```text
  $ curl -XGET http://localhost:9200/my_index/my_type/1?fields=field1,add_date
  {"_index":"my_index","_type":"my_type","_id":"1","_version":1,"exists":true, "fields":
    {
      "field1"    : "ID1のフィールド１※例なので特に意味なし",
      "add_date"  : "2013/11/01"
    }
  }
  ```
---
## ■documentの更新
更新はdocument idを指定して再度PUTすることで更新される。また"_version"がカウントアップされる。

---
## ■documentの検索
search apiを使うことで検索ができる。  
以下はfield1に「ID1のフィールド１」を含むdocumentを検索。
```text
$ curl -XGET http://localhost:9200/my_index/my_type/_search -d`
> {
>     "query" : { "match":{"field1":"ID1のフィールド１"}}
> }'
``` 

---
## ■documentの削除
削除はdocumentのidを指定してDELETEメソッドにて行う。
```text
$ curl -XDELETE http://localhost:9200/my_index/my_type/2
{"ok":true,"found":true,"_index":"my_index","_type":"my_type","_id":"2","_version":1}
``` 


---
## ■参考サイト
- [公式サイト](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping.html)  
  ⇒公式サイト。英語だけど読んどいた方が良い
- [データ構造について – AWSで始めるElasticSearch(4)](http://dev.classmethod.jp/cloud/aws/use-elasticsearch-4-data-structure/)  
  ⇒構造がわかる
- [Elasticsearch Sever勉強メモ基本的な概念や基本API、マッピングについて](http://morizyun.github.io/blog/elasticsearch-server-basic-api/index.html)  
  ⇒個人メモとして参考になる
