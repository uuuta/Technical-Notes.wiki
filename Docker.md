# Dockerの覚書き

## ■アーキテクチャ
### 概要
**用途**  
「永続的に利用する仮想マシン」という使い方よりも「使い捨てにする仮想マシンを動かす」や「大量に同一の構成を作るサービスの基盤構築」といった用途に強みがある。
また、Docker はその思想として「一度作ったコンテナに変更は加えない」という特徴があるので、「作った時と同じように動き続けることが求めれられる仮想マシン」に向いている。

**基盤技術**  
Linuxにもともとある仮想化関連の技術を組み合わせるとともに、それらを管理する機能を提供している。  
以下は利用されている機能の代表的なものと仮想環境のイメージ図。
- LXC (Linux Container)
- namespaces(プロセスの分離)
- cgroups(コンテナのリソース制御)
- AUFS(コンテナイメージの差分管理)

<img src="https://github.com/uuuta/technical-notes/wiki/images/docker/docker_wiki_01.png" alt="コンテナと仮想マシンの違い" width="480px" height="240">

**Dockerの構成**  
Docker は以下の様なコンポーネントから構成されてる。
- Docker Client
- Docker Server
- イメージ
- コンテナ
- レジストリ
<img src="https://github.com/uuuta/technical-notes/wiki/images/docker/docker_wiki_02.png" alt="Dockerの構成" width="480px" height="240">

#### [補足: Client/Serverについて]
DockerはClient/Server アーキテクチャーで動いている。  
Dockerの機能自体はサーバー側で実現されていて、ユーザーはそのサーバーに対して  Clientで指示を出して利用するという仕組み。
Clientは、CLI、REST-APIなどがある。ローカル（サーバーと同居）でもリモートからでも使用可能。


### Dockerイメージ
- コンテナを作成する際に必要なファイルシステム
- イメージ・レイヤ（rootファイルシステム）とメタデータ（何のコマンドを実行するのか、どのポートを開くかなどの管理情報）の集合体
- プログラムでいうと、Dockerイメージ＝クラス、コンテナ＝インスタンス
- 雛形というよりは、「設計図(Blue Print)」としての意味合いを持つ
- Read Onlyで書き込みできない
- ベースとなるイメージに対してAをしてBをしてCをした」というような、状態の遷移履歴をもつデータ  
  `docker history <image id/name>`コマンドでコンテナ作成の履歴を辿れる
- 差分情報のみを記録（コミット）できる
- 差分（変更）はCopy on Write（変更する際に必ずベースをコピーする）
- イメージ・レイヤには親子関係がある  
  ⇒共通するレイヤはイメージ間で共有できる
- ディスク容量の削除や高いポータビリティを実現する
- 作成（変更）したイメージはDockerHubのレジストリにアップロードできる  
  ⇒Dockerアカウント（登録無料）が必要
- 公開されているイメージはDockerHubからダウンロードできる
- それぞれのレイヤはIDを持つ

#### [補足: イメージ・レイヤについて]
**イメージ（コンテナ起動前）**  
```
＜    イメージ層(MySQL等)     ＞ ※Read Only  ベースからの差分  
＜    イメージ層(apache等)    ＞ ※Read Only  ベースからの差分
＜ベースイメージ（公式イメージ等＞ ※Read Only  
```
**イメージ（コンテナ起動後）**  
```
＜  コンテナ層(docker diff)   ＞ ※書き込み可能
＜    イメージ層(MySQL等)     ＞ ※Read Only  ベースからの差分  
＜    イメージ層(apache等)    ＞ ※Read Only  ベースからの差分
＜ベースイメージ（公式イメージ等＞ ※Read Only  
```
docker diffはコンテナ毎に隔離されて起動される。  
コミットはdocker diffをRead Onlyの領域にして新しいイメージを作成する。

#### [補足: イメージ作成方法]
以下の三つの方法がある。
1. Cocker Hubから取得する
1. コンテナの内容を変更・手動でコミットし、新しいイメージを作成する
1. Dockerfileを使ってイメージを自動構築する（中身は自動コミットの繰り返し）
```
□レジストリ□ --(pull)--> イメージ --(run)--> コンテナ --(commit)--> 新イメージ
                                              |
                        Dockerfile --(build)--|
```

### Dockerfile
- DockerfileファイルはDockerコンテナーの構成内容をまとめて記述するシンプルなテキスト形式のファイル  
  ※makeツールのMakefileやVagrant（VirtualBoxと連携する自動化スクリプト）ファイルのようなもの
- 1行につき1つの操作を｛命令｝と｛引数｝でスペース区切りで記述する
- 「#」から始まる行はコメントとして処理されます。
- 「docker build」コマンドでは、「Dockerfile」ファイルの上から順番に処理が実行

### コンテナ
- イメージ(雛形)から作られる実体
- 内部でワーカーとなるプロセスを走らせる
- コンテナの起動とは、Dockerイメージ上に読み書き可能なレイヤ(docker diff)を追加し、指定されたプロセスを隔離された状態やシステムリソース上で実行すること
- コンテナに直接作業をさせたり、コンテナ間で連携させることでサービスを作成する
- Hostとコンテナ間で共有できるvolumeを設定できる  
  ⇒MySQLのデータ部分はHost上に配置して、MySQLサーバー部分はコンテナで作る等
- Dockerはサーバーで動く各サービス間の依存関係を減らすために「一つのサービスは一つのコンテナが担当する」ということを推奨


### DockerHub
- Dockerのイメージを共有できるサービス（公式レジストリ）
- 公式のリポジトリもあるし、自分でリポジトリを持つこともできる
- リポジトリは公開/非公開が選択可能（非公開は無料だと１個まで。それ以上は有料）
- 「Docker Registry」というイメージがDocker公式で用意されているのでそれを使ってLAN内のサーバにDockerのリポジトリを立てられる


## ■インポート・エクスポート
- Dockerイメージを保存する(tarファイル)  
  `docker save sample-image > sample-image.tar`
- 保存したDockerイメージを読み込む
  `docker load < sample-image.tar`
- コンテナを保存する(tarファイル)  
  `docker export sample-container > sample-container.tar`
- 保存したコンテナを読み込む  
  `cat example-container.tar | docker import - new-image:latest`
- saveとexportどちらを使うべきか  
  saveはイメージを保存、exportはコンテナを保存という違いがある。  
  saveはメタ情報を保存する。exportはDockerとしての構造やメタ情報は保存されず、ファイルシステムだけが保存される。

## ■コマンド
- Dockerへログイン　　　　　 docker login  
  ⇒Docker Hub を利用するためにはログインをしておく必要がある
- バージョンの表示　　　　　　docker version
- イメージの検索　　　　　　　docker search
- イメージの取得　　　　　　　docker pull
- イメージの自動構築　　　　　docker build  
  ⇒自動コミット
- コンテナの実行　　　　　　　docker run -i -t -p 8443:8443 -p 8080:8080 {CONTAINER IMAGE} /bin/bash
- コンテナ／イメージの調査　　docker inspect
- イメージの一覧表示　　　　　docker images
- コンテナ一覧や状態の表示　　docker ps {-a}  
  ⇒-a指定で停止中も含めて表示する
- コンテナの停止　　　　　　　docker stop
- コンテナの削除　　　　　　　docker rm
- イメージの削除　　　　　　　docker rmi
- イメージのコミット　　　　　docker commit
- イメージのタグ付け　　　　　docker tag
- 元イメージとコンテナの差分　docker diff
- イメージの履歴　　　　　　　docker history
- イメージをレジストリに登録　docker push
- コンテナに接続             docker exec -it {CONTAINER ID} /bin/bash  
  ⇒exitで接続中のコンテナから抜ける
- コンテナを接続             docker attach {CONTAINER ID}  
  ⇒Ctrl ＋ P → Ctrl ＋ Qで接続中のコンテナから抜ける（※exitで抜けるとコンテナが停止する）


## ■参考サイト
- [DockerHub公式サイト](https://hub.docker.com/)
- [Dockerイメージの理解とコンテナのライフサイクル](https://www.google.co.jp/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwiC7__SreHWAhUIXbwKHRIzBjUQFggnMAA&url=https%3A%2F%2Fwww.slideshare.net%2Fzembutsu%2Fdocker-images-containers-and-lifecycle&usg=AOvVaw1VW537OOTycG9aIrkitaoa)  
- [DockerのVolume機能について実験してみたことをまとめます](https://qiita.com/namutaka/items/f6a574f75f0997a1bb1d)
- [dockerを本番環境に入れて浮彫になった問題点](http://bitwave.showcase-tv.com/docker%E3%82%92%E6%9C%AC%E7%95%AA%E7%92%B0%E5%A2%83%E3%81%AB%E5%85%A5%E3%82%8C%E3%81%A6%E6%B5%AE%E5%BD%AB%E3%81%AB%E3%81%AA%E3%81%A3%E3%81%9F%E5%95%8F%E9%A1%8C%E7%82%B9/)
- [効率的に安全な Dockerfile を作るには](https://qiita.com/pottava/items/452bf80e334bc1fee69a)
- [Dockerでイメージをインポート・エクスポートする](http://uxmilk.jp/55512)
