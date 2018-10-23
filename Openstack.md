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
## Nova
## Neutron

- ネットワーク内のIP割り当てを確認する（固定＆DHCP割り当ての両方）
```
$ neutron port-list --network_id NETWORK-ID
$ neutron port-list -f json --network_id NETWORK-ID
$ neutron port-list -f csv --network_id NETWORK-ID
```
