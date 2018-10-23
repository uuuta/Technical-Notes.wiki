# Openstackメモ
## 概念などのメモ
### CLIについて
"openstack"シンタックスで始まる統一された新コマンドと、各コンポーネント名で始まるの旧コマンドが存在する。  
統一コマンドの利用が推奨されている。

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
