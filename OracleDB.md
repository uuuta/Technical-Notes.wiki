# Oracle Database 概要
- SQL DeveloperというOracle純正のSQLクライアントがある。これはノーラインセンスでインストールできる
- SQL*Plusも同様（win版もある）
- NLS_LANGってOracleのクライアント用文字コード定義の環境変数
- 文字列型
  - char/nchar ⇒ 固定長
  - varchar/nvarchar ⇒ 可変長
  - n付 ⇒ Unicode 対応（全角文字がある場合に推奨）
  - n無 ⇒ ASCII 対応（半角英数字記号）
 
- varcharとvarchar2は同じ varchar2を使うこと
- charに全角文字を入れたら3byteになるケースがある。charには全角文字を入れないこと。

- サロゲートペア
  - 16 ビット符号単位の組による単一の抽象文字の表現である。

- indexとユニーク制約の関係
  - 暗黙にユニークインデックスが作成される。Oracleは一意性の確保にIndexを使っている

- Oracle Text
  - Oracle Textは、非定形文書を検索対象とするためにOracleが提供している全文検索機能<br>
    テキスト索引とは、どの単語(語句)がどの文書に出現するかをまとめたもの。
  - データの格納方法には以下のように、3通りある
    - 直接テキストデータをデータベースに格納する方法
    - データベースには、テキストまでのフルパスを格納しておき、実際のテキストはOS上に置く方法
    - データベースに URL を格納しておき、WEB リソースはそのまま WEB 上に置く方法

- Oracle Sequence<br>
  オラクルのシーケンスオブジェクト<br>
  **テーブルのカラムに設定するものではない**

- Oracleトリガー<br>
  テーブル操作をした場合等、イベント発生時にSQL、PL/SQLを実行できるイベント処理のこと。

- Oracle EDM（Entity Data Mapping）

- 楽観ロック<br>
  競合確認用のカラム（UpdateCountなど）を用意してアプリケーションで確認する。<br>
  ```text
  以下のテーブルがあった場合

    USER_CODE | USER_NAME | PHONE | UPDATE_COUNT
    0001      | aaaa      | 12345 | 12
    
    update set phone=67890, UPDATE_COUNT=13 where USER_CODE = 0001 AND UPDATE_COUNT = 12
                            ~~~~~~~~~~~~~~~インクリメント              ~~~~~~~~~~~~~~~~~条件式に入れる

    更新件数が0件の場合＝他の誰かが更新した
    更新件数が0件以上の場合＝楽観ロック成功
  ```
