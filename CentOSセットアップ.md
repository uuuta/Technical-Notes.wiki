## ネットワーク設定

### 固定IP設定
```
nmcli connection modify enp0s3 ipv4.method manual ipv4.addresses 192.168.1.2/24 ipv4.gateway 192.168.1.1 ipv4.dns 8.8.8.8 connection.autoconnect yes
systemctl restart network
```

### Firewalld無効
```
$ firewall-cmd --state
running
$ systemctl stop firewalld
$ systemctl disable firewalld
Removed symlink /etc/systemd/system/multi-user.target.wants/firewalld.service.
Removed symlink /etc/systemd/system/dbus-org.fedoraproject.FirewallD1.service.
$ systemctl is-enabled firewalld
disabled
$ firewall-cmd --state
not running
```

### yum update
```
yum -y update
```

### よく使うコマンド
- lsof
```
yum -y install lsof
```
- netcat
```
yum -y install nmap-ncat
```
- vim
```
yum -y install vim
```