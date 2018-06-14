
## プロセス関連
### ポートとプロセス番号の表示
  ```bat
  C:\Users\uuuta>netstat -ano
  ```

## 検索系
### Grepっぽい使い方
#### パイプでつないでfindで文字列検索
  ```bat
  C:\Users\uuuta>netstat -ano | find ":81"
  TCP    0.0.0.0:8109           0.0.0.0:0              LISTENING       3084
  TCP    0.0.0.0:8180           0.0.0.0:0              LISTENING       3084
  TCP    127.0.0.1:8105         0.0.0.0:0              LISTENING       3084
  TCP    [::]:8109              [::]:0                 LISTENING       3084
  TCP    [::]:8180              [::]:0                 LISTENING       3084

  C:\Users\uuuta>
  ```
#### findstrで文字列検索
  ```bat
  findstr /s /n /c:"\a\b\c.log" ./.
  findstr /n /s "ABC*" *.text
   /s:再帰
   /n:行番号表示
   /c: :以降をリテラル文字列として検索
  ```
#### ファイルの再帰検索 dir /s /b [ファイル名 | *.java]
  ```bat
  C:\Users\uuuta>dir /a-d /s /b *.java
  ```


## その他
### エクスプローラ起動
  startは関連付けされたプログラムを実行する。
  ```bat
  C:\Users\uuuta>start .
  ```
#### URLからIPを検索
  `ping URLのドメイン`で名前解決して表示してくれる。
#### ディレクトリ位置を退避して戻る（pushd popd）
  `pushd .` ⇒カレントディレクトリの退避<br>
  `popd`⇒カレントディレクトリに復帰
  
#### プロンプトを変更する
  ```bat
  prompt pmt$g
  $gで">"
  pmt>になる
  
  promptでディフォルトに復帰
  ```

