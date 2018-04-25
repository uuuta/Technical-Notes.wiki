# Robot Framework

## 概要
Robot Framework は、Python ベースの拡張可能なキーワード駆動型 (keyword-driven) テスト自動化フレームワーク。  
エンドツーエンドの受け入れテストや受け入れテスト駆動開発 (ATDD) に使えるらしい。  
オープンソースで開発されています。ソースコードはGitHubで公開されている。  
[robotframework](https://github.com/robotframework/robotframework)

## ファイルとディレクトリ

- テストケースはテストケースファイル（.robot）に記述する（～10ケースぐらいが推奨）
- テストケースファイル内の全てのテストケースが一つのテストスイートになる（テストスイートファイル）
- テストケースファイルはディレクトリに格納して纏めることができる（テストスイートディレクトリ）
- ディレクトリは階層化（ネスト）できる
- テストスイートディレクトリに、そのディレクトリ単位の初期化ファイル（__init__.robot）を格納できる

## ディレクトリ構成案
```
PRJ_NAME_ROBOT
  +-- integration                           # テストスイート
  |  +-- Function_A                         # サブテストスイート
  |  |   +-- Function_A-1_normal            # 正常系／準正常系
  |  |   |   +-- __init__.robot             # 初期化ファイル
  |  |   |   +-- function_A-1_normal.robot  # テストケースファイル（サブテストスイート）
  |  |   |   +-- env.yaml                   # 環境設定ファイル
  |  |   |   +-- test_data
  |  |   |   |   +-- TEST_NO[e.g. A-1-1]
  |  |   |   |       +-- input              # テストパラメータ配置ディレクトリ
  |  |   |   |           \-- parameters.csv
  |  |   |   |       \-- expected           # テストケース実行結果（期待値）配置ディレクトリ
  |  |   |   |           \-- response.json
  |  |   |   +-- test_results             
  |  |   |       +-- TEST_NO[e.g. A-1-1]
  |  |   |           +-- actual
  |  |   |           +-- before
  |  |   |           \-- after
  |  |   |
  |  |   |-- Function_A-1_abnormal          # 異常系
  |  |   |  ～（省略）～
  |  |   |
  |  |   |-- Function_A-1_load              # 負荷試験
  |  |   \  ～（省略）～
  |  |   
  |  +-- Function_B
  |  \   ～（省略）～
  |
  +-- tools                                 # ツール類

```

## テストケースファイル
### サポートするファイル形式
以下のファイル形式をサポートしており、拡張子に応じてパーサーを切り替える

- .html/.htm/.xhtml : HTML
- .txt/.robot : プレーンテキスト（特に事情が無いなら推奨）
- .rst/.rest : reStructuredText

### テストケースの書き方
どのファイル形式でもテストデータテーブルを記載して、テストケースを作る。

#### テストデータテーブル
| テーブル    | 用途                                                                      |
| :--------: | :------------------------------------------------------------------------ |
| Settings   | 1. テストライブラリ、リソースファイル、変数ファイルの取り込み<br>2. テストスイート や テストケース のメタデータの定義 |
| Variables  | テストデータ中で使う変数の定義                                               |
| Test Cases | 定義済みのキーワードを使ったテストケース定義                                  |
| Keywords   | 既存の低水準キーワードを使ったキーワード定義                                  |


#### ブレーンテキストの例
- 基本ルール
  - 「一つ以上のアスタリスク (*)、テーブル名、アスタリスク」が書かれている場所から始まる
  - 余分なアスタリスクとスペースがヘッダにあっても無視される
  - スペース区切り方式とスペース・パイプ区切り方式がある  
    ⇒基本的には、スペース区切り方式で良いと思う
  - [スペース区切り方式]データの区切り（カラムの区切りと同義）を２個以上のスペースで行う
  - [スペース区切り方式]タブは2スペースに変換される  
    ⇒キーワードとパラメータは4スペース以上が見やすい
  - 文字コードはUTF-8

- Robot Frameworkが無視するもの（無視された情報はレポートされない）
  - 最初のセルにテストデータテーブルの名前が入っていないテーブル
  - テストデータのテーブルで、最初の行の最初のセル以外の内容
  - 最初に見つかったテストデータテーブルより前に書かれている情報全て
  - 空行
  - 行末側の空のセルで、 エスケープ していないもの全て
  - エスケープに使っていないバックスラッシュ (\) 全て  
  - セル中の値がハッシュ文字 (#) で始まる場合、ハッシュ文字より後ろの内容
  - HTML/reST 中の全マークアップ

- 具体例  
  *example.robot*
  ```
  will be ignored...
  filename : exmaple.robot
  author   : xxxx
  date     : yyyy/MM/dd
  project  : dummy
  will be ignored...

  *** Settings ***
  # This is comment
  Metadata    Version        2.0
  Metadata    More Info      For more information about *Robot Framework* see http://robotframework.org
  Metadata    Executed At    ${HOST}
  Library       OperatingSystem

  *** Variables ***
  ${MESSAGE}    Hello, world!  # This is comment

  *** Test Cases ***
  My Test
      [Documentation]    Example test
      Log    ${MESSAGE}
      My Keyword    /tmp

  Another Test
      Should Be Equal    ${MESSAGE}    Hello, world!

  *** Keywords ***
  My Keyword
      [Arguments]    ${path}
      Directory Should Exist    ${path}
  ```


## 変数
### 変数の種類
- スカラー型変数 : ${SCALAR}
- リスト型変数 : @{LIST}
- 辞書型変数 : &{DICT}
- 環境変数 : %{ENV_VAR}
- 組み込み変数 : Robot Frameworkで自動定義する変数
- 自動変数 ： Robot Frameworkで自動生成する変数

#### 変数定義
- スカラ変数  
  第一セルに${}付きで変数名、第二セルに値を書く
  ```
  *** Variables ***
  ${NAME}         Robot Framework
  ${VERSION}      2.0
  ${ROBOT}        ${NAME} ${VERSION}
  ```
- リスト変数  
  最初のカラムに@{}付きで変数名、以降に値を書く  
  @{list}[index※0起算]で個々の要素にアクセス
  ```
  *** Variables ***
  @{NAMES}        Matti       Teppo
  @{NAMES2}       @{NAMES}    Seppo
  @{NOTHING}
  @{MANY}         one         two      three      four
  ...             five        six      seven
  ```
- 辞書変数  
  値の各要素を、 name=value の記法で書く  
  &{dict}[keyname]または、${dict.keyname}※**\$**であることに注意 で個々の要素にアクセス
  ```
  *** Variables ***
  &{USER 1}       name=Matti    address=xxx         phone=123
  &{USER 2}       name=Teppo    address=yyy         phone=456
  &{MANY}         first=1       second=${2}         ${3}=third
  &{EVEN MORE}    &{MANY}       first=override      empty=
  ...             =empty        key\=here=value
  ```
- 組み込み変数
  - OS関連
    - ${CURDIR} : テストデータファイルの置かれている場所への絶対パス
    - ${TEMPDIR} : システム固有の一時ディレクトリへの絶対パス
    - ${EXECDIR} : テストの実行を開始したディレクトリへの絶対パス
    - ${/} : システム固有のディレクトリ区切り文字（unix=/ win=\）
    - ${:} : システム固有のパス要素区切り文字（unix=: win=;）
    - ${\n} : システム固有の改行文字（unix=\n win=\r\n）
  - 数値変数（数値リテラルで渡す必要がある場合に使う）
    ```
    *** Test Cases ***
    Example 1A
        Connect    example.com    80       # Connect の引数は二つの文字列になる
    
    Example 1B
        Connect    example.com    ${80}    # Connect の引数は文字列と整数になる
    
    Example 2
        Do X    ${3.14}    ${-1e-4}        # Do X の引数は数値 3.14 と数値 -0.0001 になる
    ```
  - ブーリアンとNone/null
    - ${true} / ${false}
    - ${None} / ${null}
  - スペースと空の値
    - ${SPACE} : スペース
    - ${EMPTY} : 空
- 自動変数
  - ${TEST NAME} : 現在実行中のテストケース名
  - @{TEST TAGS} : 現在実行中のテストケースのタグ、アルファベット順
  - ${LOG LEVEL} : 現在のログレベル
  - etc..

#### さらに詳しく
- キーワードの戻り値を代入できる
- 変数ファイルで変数を動的に作成できる
- コマンドラインから変数を設定することができる（テストファイルの変数を上書き）  
  ⇒--variable (-v) オプションで個別の変数を、 --variablefile (-V) オプションで変数ファイルを指定


## テストの種類
### keyword-driven
  キーワードと気ワードに渡す引数で実行するテストを定義する

### data-driven
テストテンプレートを使う。テンプレートを使った場合、失敗しても試験を継続する（デフォルト）。  
テンプレートの指定は、設定テーブルに Test Template を設定することでもできる。  
その場合は、テストケースファイル中の全てのテストケースに対してテンプレートが適用される

- 設定テーブルでテンプレートを指定

```robot
*** Settings ***
Test Template    Login with invalid credentials should fail

# ヘッダ行では最初のセル以外の内容は無視される為、
# 「USERNAME」、「PASSWORD」のようにパラメータ説明用のカラム名を記載できる

*** Test Cases ***                USERNAME         PASSWORD
Invalid User Name                 invalid          ${VALID PASSWORD}
Invalid Password                  ${VALID USER}    invalid
Invalid User Name and Password    invalid          invalid
Empty User Name                   ${EMPTY}         ${VALID PASSWORD}
Empty Password                    ${VALID USER}    ${EMPTY}
Empty User Name and Password      ${EMPTY}         ${EMPTY}
```

- 一つのテストケースにまとめた例（テストケースの機能は上の例と同等）
  テストレポートが個別になるか、まとまるかという違いはある

```robot
*** Test Cases ***
Invalid Password
    [Template]    Login with invalid credentials should fail
    invalid          ${VALID PASSWORD}
    ${VALID USER}    invalid
    invalid          whatever
    ${EMPTY}         ${VALID PASSWORD}
    ${VALID USER}    ${EMPTY}
    ${EMPTY}         ${EMPTY}
```

### behaver-driven
  Given-When-Thenスタイルで記述する。詳細は割愛。

## さらに詳しく（Robot Frameworkでできること）
- テストスイート単位にSetup、Teardownができる
- 全テストケースにSetup、Teardownを共通定義できる
- 個々のテストケースにもSetup、Teardownを共通定義できる
- 変数はコマンドラインで上書きできる
- [document]タグでレポートにも載せる説明を書ける
- [tag]タグでテストケースにタグ付けできる
- タグ毎にレポートがまとまる
- キーワードをユーザー定義できる
- 変数をファイルに定義できる
- 変数をpythonやjavaで動的生成できる
- テストケースにタイムアウトを指定できる
- 任意のpythonやshellを実行できる
- seleniumのライブラリが使える
- 共通的な定義（複数から参照されるSettings、Keywords）はひとつのファイルにまとめて、`Resource`で読み込める


## 参考
- [Robot Frameworkユーザーガイド ja]([http://robotframework-ja.readthedocs.io/ja/latest/userguide/RobotFrameworkUserGuide.html)
- [Dos and Don'ts](https://www.slideshare.net/pekkaklarck/robot-framework-dos-and-donts)
