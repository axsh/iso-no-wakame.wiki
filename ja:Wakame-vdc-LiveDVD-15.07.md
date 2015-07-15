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

## ネットワーク構成

### 1台構成時

### 複数台構成時


# 起動モード

* Boot
* Boot (Basic Video)
* Verify and Boot
* Boot from local drive
* Auto_boxes
* Manual_1box
* Manual_boxes
