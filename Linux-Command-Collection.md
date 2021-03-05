## one-liner
- JSON文字列整形
  ```shell
  $ echo '{"key1": "value1", "key2": {"key3": "value3"}}' | python -m json.tool
  ```
- JSON文字列コンパクト化
  ```shell
  $ python -c 'import json; f = open("long_strings.json");j = json.load(f); print(json.dumps(j));'
  ```
- コマンド一覧表示（Bashで使える）  
  ```shell
  $ for x in ${PATH//:/ }; do ls -1 $x; done | sort | uniq
  ```
- SSHでパイプしつつデータ転送する
  ```shell
  # file.txtを転送
  $ cat file.txt | ssh@host " cat > /tmp/file.txt"

  # 「DBデータをダンプしつつ転送」みたいな
  $ dump hogedb | ssh@host " cat > /tmp/dumpfile.txt"
  ```
- 特定のファイルを除いてgrepする
  ```
  grep -r 'hoge' ./ --exclude-dir=.git
  ```
- findでファイル検索してヒットしたファイルからgrepする（Permission Denyを非表示）
  ```shell
  $ find . -type f -name "*.xml" 2>/dev/null | xargs grep "port"
  ```
- findでファイル検索してヒットしたファイルを削除する
  ```shell
  # ファイル名が数値且つ偶数ファイル名をfindして削除する（findはパス表記の為、正規表現の先頭に.*を付与）
  $ find . -type f -regextype posix-basic -regex ".*[0-9]*[02468].txt" | xargs rm -rf
  # ファイル名が数値且つ奇数ファイル名をfindして削除する（findはパス表記の為、正規表現の先頭に.*を付与）
  $ find . -type f -regextype posix-basic -regex ".*[0-9]*[13579].txt" | xargs rm -rf
  # mdファイルを削除
  $ find . -type f -name "*.md" | xargs rm -rf
  ```
- ログアウトした後もコマンドを実行し続ける
  ```shell
  # commandを引数argsでバックグラウンド実行し、標準出力をnohup_out.logに、標準エラーをnohup_error.logに出力する
  $ nohup {command} {args} > nohup_out.log 2> nohup_error.log &
  ```
- ディレクトリ内のファイル数をカウント
  ```shell
  $ ls | wc -w
  ```
- Base64でコード
  ```
  $ echo 'bnNvOnBhc3N3b3Jk' | base64 --decode; echo
  ```
- pythonでHTTP(s) Get（REQUESTS_CA_BUNDLEは証明書を指定する環境変数）  
  ```
  $ REQUESTS_CA_BUNDLE=server.crt python -c 'import requests; headers = {"Content-Type": "application/json"}; requests.get("https://xx.xx.xx.xx:xxxx/",headers=headers)'
  $ python -c 'import requests; headers = {"Content-Type": "application/json"}; requests.get("http://xx.xx.xx.xx:xxxx/",headers=headers)'
  ```
- パーミッションを一括変更
  ```
  $ find dirpath -type d -exec chmod 775 {} +
  $ find dirpath -type f -exec chmod 664 {} +
  ```
- バックグラウンド起動
  ```
  $ nohup yourcommand  >> output.log 2>&1 &
  ```

## コマンド備忘録
### パッケージ管理
- インストール一覧
  - バージョンまで含めたインストール済みパッケージを確認<br>
    qオプションを付けるとRPMデータベースに対して検索する。
    ```shell
    $ rpm -qa | grep xxx
    ```
  - パッケージの単純名とバージョンとインストールの状態を確認
    ```shell
    $ yum list [all/available/installed/updates] | grep xxx
    ```
- パッケージ情報
  - パッケージ内のファイル一覧を確認<br>
    qオプションを付けるとRPMデータベースに対して検索する。
    ```shell
    $ rpm -ql [パッケージ名]
    ```
  - パッケージの詳細表示<br>
    ```shell
    $ yum info [パッケージ名※正式名称]
    ```
  - パッケージ検索
    ```shell
    $ yum search [パッケージ名※キーワードでOK]
    ```

### プロセス操作
- バックグラウンド含め、実行中のすべてのプロセスを表示
  ```shell
  $ ps aux
  $ ps aux | grep プロセス名 # おすすめ
  ```
- プロセスツリー表示
  ```shell
  $ pstree -ap
  ```
- すべてのサービスの状態を表示
  ```shell
  $ service --status-all # CentOS7以降はsysctlを使うと思う
  ```
- 指定サービスの状態を表示
  ```shell
  $ serice [サービス名] status # CentOS7以降はsysctlを使うと思う
  ```
- サービスのランレベルを一覧表示
  ```shell
  $ chkconfig --list
  ```
- ファイルを使っているプロセスを調べる
  ```shell
  $ lsof /var/log/system.log # /var/log/system.logを開いているプロセスを調べる
  ```
- ポートを使っているプロセスを調べる
  ```shell
  $ lsof -i:80,443 -P # 80,443を開いているプロセスを調べる -Pでポート番号で表示
  ```
- プロセスを指定して調べる
  ```shell
  # プロセス名指定
  $ lsof -c java # javaプロセスが開いているポート番号を表示
  # PID指定
  $ lsof -p 1234 # PID:1234が開いているポート番号を表示
  ```

### ネットワーク
#### ポートの状態表示
- 接続待ち状態のポートを表示
  ```shell
  $ netstat -antu
  $ netstat -ltup
  ```
- 通信が確立しているTCPポートの状態を表示
  ```shell
  $ netstat -t
  ```
- ポートの状態表示
  ```shell
  $ iptables -L -n --line-number
  ```
#### ポートの解放
- 80ポート解放
  ```shell
  $ iptables -I INPUT -p tcp -m tcp --dport 80 --syn -j ACCEPT
  $ service iptables save # 設定保存後、
  $ service iptables restart # リスタート
  ```

#### FireWall設定
- 9000ポート/tcpを解放
  ```shell
  # 恒久設定する場合は「--permanent」オプションを付ける
  $ firewall-cmd --zone=public --add-port=9000/tcp
  ```
- ステータス確認
  ```
  $ firewall-cmd --list-all
  ```

### パーティション
- パーティションの確認
  ```shell
  $ lsblk
  ```

- パーティション操作（作成、削除、変更）
  インタラクティブに操作していく。
  ```
  $ fdisk
  ```

### ディスク使用量の確認
- ディスク全体の使用状況
  ```shell
  $ df -h -H
  ```
- ルートディレクトリの各ディレクトリのディスクの利用状況
  ```shell
  $ du -sh /* | sort -n # 昇順
  ```
- /var以下の100M以上のファイルを表示
  ```shell
  $ find /var -size +100M -exec ls -lh {} \;
  ```

### ファイル表示・検索・操作
- find（標準エラー捨てる）
  ```
  $ find / -name {filename} 2>/dev/null
  ```
- ls（再帰とサイズ表示）
  ```
  $ ls -ltr{R}{h} ⇒R:再帰的、h:サイズ単位表示
  ```

### ファイル・ディレクトリ操作
- ディレクトリコピー１（コピー元属性維持）※-dpRで同じ効果
  ```shell
  # コピー元の所有者等の属性、パーミッション、ディレクトリ構造、シンボリックリンクなど、可能な限りコピー元の情報をそのままるコピーする
  $ cp -a [コピー元ディレクトリ] [コピー先ディレクトリ]
  ```

- ディレクトリコピー２（操作ユーザーの属性で新規作成）
  ```shell
  # コピー元の所有者等の属性、パーミッション、ディレクトリ構造、シンボリックリンクなど、可能な限りコピー元の情報をそのままるコピーする
  $ cp -r [コピー元ディレクトリ] [コピー先ディレクトリ]
  ```

### 圧縮・解凍
- tar.gz
  - 圧縮<br>
    `tar -zcvf xxxx.tar.gz directory`
  - 解凍<br>
    `tar -zxvf xxxx.tar.gz`
  - 中身リスト表示<br>
    `tar -tvzf xxxx.tar.gz`

- tar
  - 圧縮<br>
    `tar -cvf xxxx.tar directory`
  - 解凍<br>
    `tar -xvf xxxx.tar`

- zip
  - 圧縮<br>
    `zip -r xxxx.zip directory`
  - 解凍<br>
    `unzip xxxx.zip`

### シンボリックリンク
- ln<br>
  `ln -nfs [リンク元パス] [リンクの名前]`

### cURL
- 簡単に使うなら（-sは進捗を表示しない）  
  `curl -s http://xxx.xxx.xxx/abc`
- 詳細を表示  
  `curl -v http://xxx.xxx.xxx/abc`
- httpsでアクセス先サーバ証明書の検証を行わない※(60)エラーを回避  
  `curl -k https://xxx.xxx.xxx/abc`
- httpsで証明書（一つのファイルに複数の証明書がバンドルすることもできる）を指定する  
  `curl --cacert server.crt https://xxx.xxx.xxx/abc`
- データを付与する
  ```shell
  # GET
  $ curl -H 'Content-Type:application/x-www-form-urlencoded' -d "key1=value1" -d "key2=value2" -k --globoff 
  "https://hostname_or_ip:port/path"
  
  # POST
  $ curl -v -k --globoff "https://hostname_or_ip:port/path" -X POST -d @payload/data.json -H 'Content- 
  Type:application/json' -H 'header1: hvalue1' -H 'header2: hvalue2'
  ```
  ```shell
  # 引数で指定
  $ curl -d "{ \"key\": \"value\"}" -H "Content-Type: application/json" http://example.com
  #ファイルから読み込む。
  $ curl -d @your_file.json -H "Content-Type: application/json" http://example.com
  # 標準入力から読み込むこともできる。
  $ curl -d @- -H "Content-Type: application/json" http://example.com
  ```
  ```shell
  # 標準入力から読み込む例
  curl -v 'http://xx.xx.xx.xx/api/yyy' -X POST -H 'Content-Type: application/json' -d @- <<EOF
  {
      "id": 1,
      "name": "name",
      "additional_info": {
          "tag": "abc"
      }
  }
  EOF
  ```
### wget（http経由でファイルをダウンロードする）
  TODO

### netcat（netコマンド、ネットワーク診断に使える）
netcatとは、TCPもしくはUDP接続などを利用して、コマンドラインからデータを送受信するためのツール  
https://qiita.com/yasuhiroki/items/d470829ab2e30ee6203f

- netcat(ncコマンド) 簡易webserver
  ```shell
  # 80をLitenして"Hello World"を返す
  $ while true; do ( echo "HTTP/1.0 200 Ok"; echo; echo "Hello World" ) | nc -l 80; [ $? != 0 ] && break; done
  
  # 証明書(server.crt)と秘密鍵(server.key)は別途して引数にパスを指定する
  $ nc --ssl-cert server.crt --ssl-key server.key -l 443 -vv
  $ while true; do ( echo "HTTP/1.1 200 OK"; echo;) | nc --ssl-cert server.crt --ssl-key server.key -l 443 -vv; [ $? != 0 ] && break; done
  ```
- netcat(ncコマンド) 簡易webクライアント
  ```shell
  # 80へHTTP GET
  $ echo -en "GET / HTTP/1.1\n\n" | nc localhost 80
  ```

### ファイル転送
- scp<br>
  - リモートからローカルにコピー  
    `scp remote-user@remote-host:/home/user/remote-copy-src.txt /local-path/copy-dest`
  - ローカルからリモートにコピー  
    `scp /local-path/copy-src.txt remote-user@remote-host:/home/user/remote-copy-dest/`

### 環境変数
#### 一覧表示
  - printenv<br>
    現在有効な環境変数の一覧を表示
  - env<br>
    現在有効な環境変数の一覧が表示
  - export -p<br>
    exportされている環境変数の一覧が表示
#### 個別表示
  - echo $環境変数名
#### 環境変数の追加
  - export 変数名="値"
#### 環境変数の削除
  - env -u 変数名
  - export -n 変数名<br>
    exportされている環境変数を削除

## ユーザー管理
### ユーザー作成
#### CentOS（Redhat系）
```shell
# user name=hoge group=ippan
# -d [dir] ログインディレクトリを設定
# -g [gid] グループIDを設定
# -m ホームディレクトリを作成
# -u [uid] ユーザーIDを設定
useradd -d /home/hoge/login -g 123 -m -u 4567
passwd hoge
```

#### Ubuntu
```shell
# useraddだとホームディレクトリが作成されないので、adduserを使う
adduser hoge
Adding user `hoge' ...
Adding new group `hoge' (1002) ...
Adding new user `hoge' (1002) with group `hoge' ...
Creating home directory `/home/hoge' ...
Copying files from `/etc/skel' ...
Enter new UNIX password:  # パスワード入力
Retype new UNIX password: # パスワード入力（確認）
passwd: password updated successfully
Changing the user information for user_name
Enter the new value, or press ENTER for the default
        Full Name []:    # Enter
        Room Number []:  # Enter
        Work Phone []:   # Enter
        Home Phone []:   # Enter
        Other []:        # Enter
Is the information correct? [Y/n] Y  # Yes

# sudo付与
gpasswd -a hoge sudo
```

## ディストリビューションのバージョン確認
- CentOS / RedHat Enterprise  
  ```shell
  $ cat /etc/redhat-release 
  CentOS release 6.7 (Final)
  ```
- Ubuntu  
  ```shell
  $ cat /etc/lsb-release 
  DISTRIB_ID=Ubuntu
  DISTRIB_RELEASE=12.04
  DISTRIB_CODENAME=precise
  DISTRIB_DESCRIPTION="Ubuntu 12.04 LTS"
  ```
- Debian  
  ```shell
  $ cat /etc/debian_version
  4.0
  ```
- Fedore  
  ```shell
  $ cat /etc/fedora-release
  ```
- Linux Kernel
  ```shell
  $ uname -a
  ```


## クーロン
### 設定方法
  以下の三つがある。
  1. 「crontab -e」で設定する。<br>
    /var/spool/cron/配下にユーザー毎にファイルができる。
  2. 「/etc/crontab」を編集する。<br>
    ルート権限が必要
  3. 「/etc/cron.d/配下」にファイルを作成する。<br>
    2と同じフォーマット。<br>
    ルート権限が必要だが、アプリケーション毎にファイルを分割できるため、整理がし易い。

### 設定の確認
  - crontab -l<br>
    自分が登録したものだけ一覧表示
  - cat /var/spool/cron/*<br>
    直接設定を参照してシステム内の一覧を参照<br>
    /var/spool/cron/配下にはユーザー毎にcrontabコマンドで設定したファイルが有る


## vi チートシート
```text
■行数表示
・コマンドモードでset number(nu)⇔set nonumber(nonu)

■移動
・gg 先頭行
・G  最終行
・$  行末
・0  行頭
・w  1語進める[n有効]
・b  1語戻す[n有効]
・Ctr-d 1/2画面下へ
・Ctr-u 1/2画面上へ

■検索
・/文字列(Enter要) 文字列検索
・n 次の検索文字列へ
・N 前の検索文字列へ

■C&P
・yy 行コピー
・[n]y n行コピー
・p 上に貼り付け
・P 下に貼り付け

■削除
・dd 行削除
・Shift d 行末まで削除

■元に戻す
・u

■改行表示
・コマンドモードで、set list
  タブ文字は ^I、UNIX 系の改行は $ で表示される。

```

## コマンドライン操作（使いそうなもの）

| キー  | 操作  |
| :---: | :--- |
| Ctrl + a | 行の先頭へ移動 |
| Ctrl + b | 左に1文字移動 |
| Ctrl + e | 行の最後へ移動 |
| Ctrl + f | 右に1文字移動 |
| Ctrl + d | カーソル上の文字を1文字削除 |
| Ctrl + k | カーソルより右側の文字列を削除 |
| Ctrl + u | カーソルより左側の文字列を削除 |
| Ctrl + l | 画面をクリア |
| Ctrl + c | コマンドなどの処理を中断 |
| Ctrl + r | コマンド履歴を検索 再Ctrl+rでnext |
| Ctrl + z | 処理を一時停止 fg(foreground)で再開 |


## User and Group
忘れるけど、よく使うものまとめ

### 確認系
```
cat /etc/passwd
cat /etc/group
groups <username 省略はログインユーザー>
```

### 設定系
```
useradd <user>
groupadd <group>
gpasswd -a <user> <group>
usermod -aG <group> <user> # gpasswdと同じ
```

### sudo
```
usermod -aG wheel sampleuser
```


## .bash_profileと.bashrc
### 概要
ユーザがLinuxにログインすると、ホームディレクトリにある.bash_profileと.bashrcが実行されるようになっている。<br>
ユーザは、これらの中に環境変数やコマンドのエイリアスの設定を自由に追加でる。

### 違い
- .bash_profile：ログイン時に一回だけ実行される
- .bashrc      ：シェルを実行する度に実行される
<br>
※Linuxデスクトップ環境では、テスクトップ上で新しいコマンド端末を開いた際は.bashrcのみが実行される。

### .bash_profileや.bashrcの大元
.bash_profileや.bashrcの大元は/etc/skelにある。<br>
つまり、useraddコマンドでユーザを作成すると、このディレクトリ内のファイルがサブディレクトリを含めて、作成したユーザのホームディレクトリにコピーされる。

```shell
$ ls -la /etc/skel/
合計 36
drwxr-xr-x.   4 root root  4096  5月  9 20:21 2014 .
drwxr-xr-x. 114 root root 12288  6月 12 13:50 2014 ..
-rw-r--r--    1 root root    18  7月 18 22:19 2013 .bash_logout
-rw-r--r--    1 root root   176  7月 18 22:19 2013 .bash_profile
-rw-r--r--    1 root root   124  7月 18 22:19 2013 .bashrc
```

すべてのユーザのホームディレクトリに共通に配布したいファイルがある場合は、事前に/etc/skel内においておくと良い。
