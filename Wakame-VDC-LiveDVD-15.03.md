### 前提条件

* 1台構成の場合は最低でも 4GB 必要です。
* 複数台構成の場合は、コントローラマシン(最初の1台)には最低でも 6GB 必要です。

### Wakame-VDC LiveDVD with X 版の使い方

* [Wakame-VDC LiveDVD with X 版](https://s3-ap-northeast-1.amazonaws.com/iso-no-wakwame/Wakame-VDC.LiveDVD.15.03.iso)でマシンを起動します。
    * md5: 82b084dbed1f619fb8d82258ad30dab3
    * sha1: ebadfd34472356f355f1df9ff895d85bd11789ab
    * sha256: aee54a1ec1d96ce838b05d01befd15f807ee4d0f25b9f03253dd1152b8a612f9

#### 自動1台構成
ブートメニューでそのまま10秒待っていると「自動1台構成」で起動します。

* 一般ユーザ wakame でデスクトップ環境に自動ログインします。
* DHCP サーバから IP アドレスが取得できる環境であれば、デスクトップに「Wakame-VDC WebUI」というショートカットが作成されているので、それをクリックすると WebUI が表示されます。![WakeWakameVDC_shortcut](https://raw.githubusercontent.com/axsh/iso-no-wakame/master/README/iso-no-wakame-15.03.RC2.07.png)
* DHCP サーバが存在しないもしくは IP アドレスが取得できない環境であれば、デスクトップに「WakeWakameVDC」というショートカットが作成されているので、それをクリックすると簡素なセットアップダイアログが表示されます。![WakeWakameVDC_shortcut](https://raw.githubusercontent.com/axsh/iso-no-wakame/master/README/iso-no-wakame-15.03.RC2.01.png)
* ダイアログは「IPアドレスの入力」「サブネットマスクの入力」「GWの入力」を入力するだけです。無事ネットワークが設定されたら、デスクトップに「Wakame-VDC WebUI」というショートカットが作成されるので、それをクリックすると WebUI が表示されます。![WakeWakameVDC_shortcut](https://raw.githubusercontent.com/axsh/iso-no-wakame/master/README/iso-no-wakame-15.03.RC2.07.png)
* LiveDVD ではデモ用に既にセキュリティグループとキーペアが設定してありますが、自分で登録および設定することも可能です。なお、既に設定してあるキーペアを利用してインスタンスを起動した場合は、インスタンスに ssh でログインするときに以下のように ssh コマンドを LiveDVD 上で実行してください。

```
sudo ssh -i /opt/axsh/wakame-vdc/demo.data/pri.pem ubuntu@インスタンスのIPアドレス
```

![WakeWakameVDC_shortcut](https://raw.githubusercontent.com/axsh/iso-no-wakame/master/README/iso-no-wakame-15.03.RC2.09.png)

### Wakame-VDC LiveDVD without X 版の使い方

Wakame-VDC LiveDVD without X 版は現在 LiveDVD 14.12 となってます。最新版を使いたい場合は Wakame-VDC LiveDVD with X 版を利用してください。

* [Wakame-VDC LiveDVD without X 版](https://s3-ap-northeast-1.amazonaws.com/iso-no-wakwame/Wakame-VDC.LiveDVD.iso)でマシンを起動します。
    * md5:  bf6c25cf384410de9b12ed2840ea6eb6
    * sha1: c2e319d58c0aa8beb200c75ab824cfc7ac2096eb
    * sha256: e242c4b08ccf6c27162f62df28ebf6a1096e5aa6bbe93448eb502bbaea2c38d7
* 起動すると一般ユーザ wakame でコンソールに自動ログインします。
* LiveDVD はネットワークの設定がされていないので、最初に以下のように net-setup を実行し eth0 および br0 の設定を行ないます。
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
