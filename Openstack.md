# Openstackメモ
## 概念などのメモ
### CLIについて
"openstack"シンタックスで始まる統一された新コマンドと、各コンポーネント名で始まるの旧コマンドが存在する。  
統一コマンドの利用が推奨されている。

### Neutron
#### ネットワークに複数サブネット
ネットワークに複数のサブネットを作成することができる。
用途の一つとてい、サブネットを作成する時にサービスタイプを指定することができる。
そのサービスタイプはFlavorで指定することができるので、サービスタイプに応じて所属するサブネットを制御できる。
なお、事前にポートを作成することで、手動でインスタンスが所属するサブネットを指定することもできる。

## コマンドシナリオ
## コマンドチートシート
## Glance
- イメージの作成
```
$ openstack image create --disk-format DISK_FORMAT --container-format bare --public --file FILEPATH IMAGE_NAME
$ openstack image create --disk-format qcow2 --container-format bare --public --file ./centos63.qcow2 centos63-image
```
- イメージの一覧
```
$ openstack image list
```
- イメージの詳細
```
$ openstack image show IMAGE_NAME
```

## Nova
## Neutron

- ネットワーク内のIP割り当てを確認する（固定＆DHCP割り当ての両方）
```
$ neutron port-list --network_id NETWORK_ID
$ neutron port-list -f json --network_id NETWORK_ID
$ neutron port-list -f csv --network_id NETWORK_ID
```
