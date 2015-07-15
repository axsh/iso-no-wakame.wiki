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
* Auto_boxes
  * 複数台構成のときに選択


## ネットワーク構成例

### 1台構成時

1台構成で利用する場合は、

### 複数台構成時



