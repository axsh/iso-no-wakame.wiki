# 前提条件

* メモリは最低でも 4GB 必要です
* 起動に使用する DVD ドライブや USB メモリは USB 2.0 のポートに挿してください。USB 3.0 に挿した場合は kernel panic が発生して起動に失敗する場合があります

# 準備

## 起動メディアの作成

[[Wakame-vdc LiveDVD 15.07 の ISO ファイル|https://s3-ap-northeast-1.amazonaws.com/iso-no-wakwame/Wakame-vdc.LiveDVD.15.07.iso]] をダウンロードし、物理マシンで動かす場合は DVD に焼くか、もしくは以下のコマンドを実行して USB メモリに書き込みます。(/dev/sdX は USB メモリのデバイスパスに読み替えてください)

```
dd if=Wakame-vdc.LiveDVD.15.07.iso of=/dev/sdX
```

仮想マシンで動かす場合は iso ファイルを仮想マシンの起動メディアとして設定してください。

## 起動モード

LiveDVD を起動した際には下記のような自動起動(10秒)画面になります。

![起動画面](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.01.png)

この画面のまま10秒待つとデフォルトの起動モード(Boot)で起動します。一方、この画面のときに何かキーを押すと下記のような起動モードを選択する画面になります。

![起動モード](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.02.png)

以下にこの起動モードを説明します。

* Boot
  * 1台構成のときに選択
* Boot (Basic Video)
  * 上記の「Boot」で上手く起動できない場合はこちらを選択してみてください
* Auto_boxes
  * 複数台構成のときに選択 (1台構成のときも選択できますが、1台構成のときは Boot を選択したほうが手間が楽です)


## ネットワーク構成例

### 1台構成時

15.07 では1台構成で利用する場合は、NIC1枚構成を想定しています。NICの枚数が2枚以上でも動作しますが、もしかするとネットワーク構成によっては問題が発生する場合があります。

* 既存の DHCP サーバがある場合

```
  +------+     +----+
  | DHCP |-----| SW |
  +------+     +----+
                 |
           +------------+
           | Wakame-vdc |
           +------------+
```

* 既存の DHCP サーバがない場合

```
    +----+
    | SW |
    +----+
      |
+------------+
| Wakame-vdc |
+------------+
```


### 複数台構成時

15.07 では複数台構成で利用する場合は、基本構成として dcmgr 用ホスト1台と hva 用ホストn台という構成を想定しています。NIC の枚数については dcmgr 用ホストが2枚、hva 用ホストが1枚を想定しており、それ以外の構成の場合はテストが十分でないため、場合によっては問題が発生する場合があります。

下記に参考例を示します。

* 既存の DHCP サーバがある場合

```
  +------+     +----+
  | DHCP |-----| SW |
  +------+     +----+
                 |
           +------------+  +------------+  +------------+ 
           | Wakame-vdc |  | Wakame-vdc |  | Wakame-vdc |
           |  (dcmgr)   |  |   (hva)    |  |   (hva)    |
           +------------+  +------------+  +------------+
    +----+       |               |               |
    | SW |-------+---------------+---------------+
    +----+

```

* 既存の DHCP サーバがない場合

```
    +----+
    | SW |-------+
    +----+       |
           +------------+  +------------+  +------------+ 
           | Wakame-vdc |  | Wakame-vdc |  | Wakame-vdc |
           |  (dcmgr)   |  |   (hva)    |  |   (hva)    |
           +------------+  +------------+  +------------+
    +----+       |               |               |
    | SW |-------+---------------+---------------+
    +----+

```

# 利用手順

## LiveDVD の起動から Wakame-vdc の設定および起動までの流れ

前述の起動モードのいずれかを選択すると下記の起動画面が表示されます。(たぶん)ビデオカードのスペックによってどちらかの画面が表示されます。

![グラフィカルなboot splash](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.03.png)

![テキストベースなboot splash](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.04.png)

OS の起動処理が完了すると X Window System に自動ログインする画面で10秒待ちます。

![GUI の自動ログイン](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.05.png)

### 起動モード「Boot」の場合

起動モードで「Boot」を選んだ場合や選ばずに10秒のタイムアウトを待った場合は以下の操作になります。

#### 既存の DHCP サーバがある場合

接続しているネットワーク環境に DHCP サーバがある場合は、X Windows System に自動ログインするとデスクトップに [Wakame-vdc WebUI] というショートカットを確認することができます。

![WebUIへのショートカット](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.06.png)

このショートカットがある場合は既に Wakame-vdc の設定および起動が完了しています。次節の「Wakame-vdc を使ってみる」に進んでください。

#### DHCP サーバがない場合

DHCP サーバから IP が取得できない場合や DHCP サーバがない環境で起動した場合は、デスクトップに [WakeWakamevdc] というショートカットを確認することができます。

![WakeWakamevdcのショートカット](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.07.png)

WakeWakamevdc のショートカットをクリックすると、以下のように IP アドレスを入力するダイアログが表示されます。

![WakeWakamevdc1](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.08.png)

IP アドレスを入力し [OK] をクリックすると次はサブネットマスクを入力するダイアログが表示されます。

![WakeWakamevdc2](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.09.png)

サブネットマスクを入力し [OK] をクリックすると次はゲートウェイを入力するダイアログが表示されます。

![WakeWakamevdc3](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.10.png)

ゲートウェイを入力し [OK] をクリックすると以下のように確認するダイアログが表示されます。

![WakeWakamevdc3](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.11.png)

[OK] をクリックすると(...クリックするしかないですが)、以下のように進捗が表示されます。

![WakeWakamevdc4](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.12.png)
![WakeWakamevdc5](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.13.png)

Wakame-vdc の設定と起動が完了すると進捗ダイアログが消え、デスクトップの [WakeWakamevdc] ショートカットが [Wakame-vdc WebUI] ショートカットに変化します。

![WakeWakamevdc5](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.14.png)

これで Wakame-vdc の準備が完了したので、次節の「Wakame-vdc を使ってみる」に進んでください。

### 起動モード「Auto_boxes」の場合

起動モードで「Auto_boxes」を選んだ場合は以下の操作になります。

#### 既存の DHCP サーバがある場合

デスクトップに [WakeWakamevdc] というショートカットを確認することができます。

![WakeWakamevdcのショートカット](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.07.png)

WakeWakamevdc のショートカットをクリックすると、ネットワーク設定の進捗ダイアログが(ちょっとだけ)出ます。

![WakeWakamevdc1](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.15.png)

そのあと以下の「構成タイプを選択するダイアログ」が表示されます。「Type 1」は1台構成の場合に選択します。「Type 2」は dcmgr 1台と hva 複数台の場合に選択します。ただし、1台構成の場合はここで選択するよりも前述の起動モード「Boot」のほうが簡単です。(よって、この先は Type2 を選択したものとして説明を進めます)

![WakeWakamevdc2](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.16.png)

上記のダイアログで [Type 2] を選択し [OK] をクリックするとまた進捗ダイアログが表示されます。

![WakeWakamevdc3](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.17.png)

hva を起動するための PXE ブートなどの設定が完了すると以下のダイアログが表示されます。

![WakeWakamevdc3](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.18.png)

次に hva 用のマシンの電源を入れます (hva 用マシンの BIOS で PXE ブートするように事前に設定しておいてください)。すると以下のように PXE ブートの画面でしばらく止まります。

![PXE Boot](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.19.png)

しばらくすると以下のように Wakame-vdc LiveDVD の起動画面が表示されます。

![hva boot](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.20.png)

OS の起動が完了すると以下のように CLI の画面が表示されます。(LiveDVD での hva 用ホストは GUI 不要なため CLI オンリーにしてます)

![hva1](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.21.png)

前述の dcmgr 側のダイアログで [OK] をクリックすると以下のように「現在 dcmgr が認識している hva のノード」が一覧で表示されますので、これで問題なければ [OK] をクリックします。

![WakeWakamevdc4](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.22.png)

変な英語で最後の確認が表示されるので [OK] をクリックします。

![WakeWakamevdc4](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.23.png)

進捗ダイアログが表示されます。

![WakeWakamevdc4](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.24.png)

Wakame-vdc の設定と起動が完了すると進捗ダイアログが消え、デスクトップの [WakeWakamevdc] ショートカットが [Wakame-vdc WebUI] ショートカットに変化します。

![WakeWakamevdc5](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.14.png)

これで Wakame-vdc の準備が完了したので、次節の「Wakame-vdc を使ってみる」に進んでください。

#### DHCP サーバがない場合

この環境下で起動モード「Auto_boxes」を選択した場合、ターミナルアプリで以下のコマンドを実行してください。

```
sudo sed -i -e '755s/dhcp_//' /usr/local/bin/wake-wakame-vdc
```

次に、デスクトップに [WakeWakamevdc] というショートカットを確認することができます。

![WakeWakamevdcのショートカット](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.07.png)

あとは前述の「既存の DHCP サーバがある場合」と同じ流れになりますので、WakeWakamevdc ショートカットを実行して適宜設定してください。


## Wakame-vdc を使ってみる

デスクトップにあるショートカット [Wakame-vdc WebUI] をクリックすると以下のようにブラウザが起動し WebUI が表示されます。

![Wakame-vdc WebUI](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.25.png)

User に「demo」、Password に「demo」を入力しログインすると以下のように表示されます。

![Wakame-vdc WebUI](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.26.png)

左のペインで [Machine Images] を選択すると右のペインに登録されているマシンイメージが表示されます。

![Wakame-vdc WebUI](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.27.png)

イメージを選択し、[Launch Instance] をクリックすると以下のようなダイアログが表示されます。

![Wakame-vdc WebUI](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.28.png)

各項目を適宜設定します。例えば、ここでは以下のように設定しています。

* Instance Name: vm1
* Host Name: vm1
* Instance Spec: kvm.large
* SSH Key Pair: 'demo' (ssh-demo)
* Security Groups: Available Groups にある demo (sg-demofgr) を Launch in に移動
* Vif eth0: [nw-demo1] demo network

設定したらダイアログの下部にある [Launch] をクリックします。クリックするとイメージの一覧に表示が戻るので、左のペインで [Instances] を選択すると以下のようにインスタンス一覧が表示されます。

![Wakame-vdc WebUI](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.29.png)

しばらく待ち(マシンスペックによって異なりますが、数十秒ほどでインスタンスが起動します)、右ペインにある [Refresh] をクリックするとインスタンスが running になるので、ターミナルアプリで以下のようにコマンドを実行し、インスタンスに接続します。(IP アドレスはインスタンスの IP に適宜読み替えてください)

```
sudo ssh -i /opt/axsh/wakame-vdc/demo.data/pri.pem ubuntu@192.0.2.20
```

接続できると以下のようにインスタンスのコマンドプロンプトが確認できるでしょう。

![Wakame-vdc WebUI](images/HowtoUseLiveDVD/Wakame-vdc.LiveDVD.15.07.30.png)


