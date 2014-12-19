### 前提条件

* この LiveDVD はメモリが最低でも 6GB 必要です。(GUI なしの Light 版は近日中に作ります)

### 使い方

* [Wakame-VDC LiveDVD](https://s3-ap-northeast-1.amazonaws.com/iso-no-wakwame/1boxwakame.iso)でマシンを起動します。
    * md5: c628fd6dcab9f485bb465c68db7638f1
    * sha1: f5ffdeecf5d1930274b028600f5e6622230bfd18
    * sha256: 7a526379073cedcb3729ff0512c2af5549160c38951803c193088d91410ea334
* 一般ユーザ wakame でデスクトップ環境に自動ログインします。
* LiveDVD はネットワークの設定がされていないので、最初に Terminal ソフトウェアを起動し、以下のように net-setup を実行し eth0 および br0 の設定を行ないます。
    * 引数は IP_ADDRESS NETMASK GATEWAY です。

```
sudo /usr/local/bin/net-setup 192.168.122.20 255.255.255.0 192.168.122.1
```

* ネットワークが有効になったら以下のように実行して wakame-vdc の初期設定を行ないます。

```
NETWORK='192.168.122.0' PREFIX='24' DHCP_RANGE_START='192.168.122.100' DHCP_RANGE_END='192.168.122.150' /usr/local/bin/install_guide_demo_data_for_kvm.sh
```

* rabbitmq を起動させます。

```
sudo /etc/init.d/rabbitmq-server start
```

* wakame-vdc を起動させます。

```
sudo start vdc-dcmgr
sudo start vdc-collector
sudo start vdc-hva
sudo start vdc-webui
```
