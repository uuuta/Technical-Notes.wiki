# Java開発の技術メモ

- OJDBCの乱数について<br>
  /dev/randomを/dev/urandomに変えるとLinux環境下でOJDBC接続遅延を回避できるという話。<br>
  エントロピー（乱数生成材料）が溜まるまでブロックされることを防ぐ

- GCログ監視（運用）<br>
  デフォルト無効、JAVAOPTで設定する。Java8とから出力形式など便利になった。運用時も有効にしておいた方が良い。

- リモートデバッグのVMオプション<br>
  ```text
  JAVA_OPTS="-agentlib:jdwp=transport=dt_socket,address=8000,server=y,suspend=n"
                                                ~~~~~~~~~~~1 ~~~~~~~2 ~~~~~~~~3
  1:デバッグされる側のJavaVMが接続待ち（リッスン）するポート
  2:yでserverモードで起動する。y以外の場合は、addressで指定したポートに接続しに行く。
  3:デバッグ用のTCP接続が行われるまで、VM起動を中断（とめておく）
  ```

