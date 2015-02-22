# 前提条件

* OS は CentOS 6.5 x86_64 を想定しています。
* epel のリポジトリも設定されていることを想定しています。
* SELinux の設定は SELINUX=permissive でなく SELINUX=disabled に設定していること。(permissive だとエラーになるため)


# リポジトリ情報の追加とツールのインストール

以下の内容を /etc/yum.repos.d/centos-livecd.repo に保存する

    # Name: CentOS LiveCD repository
    [livecd]
    name = CentOS $releasever - LiveCD
    baseurl = http://www.nanotechnologies.qc.ca/propos/linux/centos-live/$basearch/live
    enabled=1
    protect=0
    gpgkey = http://www.nanotechnologies.qc.ca/propos/linux/RPM-GPG-KEY-PGuay2010

以下を実行して LiveDVD 作成に必要なツール類をインストールする

    yum install livecd-tools syslinux


# 作成できるかを確認

以下の内容を livedvd.ks とか適当な名前で保存。(記述内容にあまり深い意味はないです、手元にあったのをサンプルとして使っただけ)

    lang en_US.UTF-8
    keyboard us
    network --device eth0 --bootproto dhcp
    timezone Asia/Tokyo
    auth --useshadow --enablemd5
    selinux --disabled
    firewall --disabled
    
    repo --name=a-base    --baseurl=http://ftp.iij.ad.jp/pub/linux/centos/6/os/$basearch
    repo --name=a-updates --baseurl=http://ftp.iij.ad.jp/pub/linux/centos/6/updates/$basearch
    repo --name=a-extras  --baseurl=http://ftp.iij.ad.jp/pub/linux/centos/6/extras/$basearch
    repo --name=a-epel    --baseurl=http://download.fedoraproject.org/pub/epel/6/$basearch
    repo --name=a-live    --baseurl=http://www.nanotechnologies.qc.ca/propos/linux/centos-live/$basearch/live
    
    %packages
    bash
    kernel
    syslinux
    passwd
    policycoreutils
    chkconfig
    authconfig
    rootfiles
    comps-extras
    xkeyboard-config
    dhclient
    livecd-tools
    
    %post
    
    echo "timeout 40;" > /etc/dhclient.conf
    cp /usr/share/zoneinfo/Asia/Tokyo /etc/localtime

以下を実行して iso ファイルが生成されれば完成

    LANG=C livecd-creator --config=wakame-livedvd.ks --fslabel=1boxwakame

