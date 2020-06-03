### デバイスを確認
nmcli d

### インターフェイスを有効化
nmcli c m ens160 connection.autoconnect yes

### IPアドレス、サブネットマスクを変更
nmcli c modify ens160 ipv4.addresses 192.168.1.10/16

### デフォルトゲートウェイを設定
nmcli c modify ens160 ipv4.gateway 192.168.1.1

### DNS設定

- 設定
nmcli c modify ens160 ipv4.dns 64.123.123.123
nmcli c modify ens160 ipv4.method manual
- 削除
nmcli conn mod ens160 -ipv4.dns 64.123.123.123


### インターフェースを再起動して設定を反映
nmcli c down ens160; nmcli c up ens160

### 設定確認
nmcli d show ens160

### 接続確認
ip addr

### ネットワーク再起動
systemctl restart network

### ファイル確認
less /etc/sysconfig/network-scripts/ifcfg-ens160

