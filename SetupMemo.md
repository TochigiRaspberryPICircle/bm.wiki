# 参考資料
* https://gist.github.com/akimach/5653db3b75084be4549a6d5b5de9d7c3
* https://drive.google.com/drive/folders/1W6jivHDV6UAUQRnJqBxAGqLOabhGeVNV

# Install
## Virtual Box
* http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html?ssSourceSiteId=otnjp

## Vagrant
* https://www.vagrantup.com/downloads.html

## Ubuntuのインストール[自分でつくるパターン]
* フォルダを作成

```
> mkdir ~/vagrant_box/vos
```

* データを共有するためのフォルダを作成

```
> cd vos
> mkdir share_data
```

* terminal 起動

```
> cd ~/vagrant_box/vos
> vagrant init ubuntu/xenial64
> vagrant up
```

### Vagrantファイルの編集
* vagrant up をしたフォルダの直下にできた"Vagrantfile"を編集して以下の二つの内容を設定する
   * 共有フォルダの設定
   * メモリ設定

```
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/xenial64"
  config.vm.synced_folder "./share_data", "/home/vagrant/shared"
  config.vm.provider "virtualbox" do |vb|
      vb.gui = true
      vb.memory = "4096"
  end
end
```

###  terminal 起動
```
> vagrant reload
> vagrant ssh
```

# クロスコンパイラ用の環境作成
* Ubuntuにログインしている状態で（vagrant ssh）
* 必要なファイルのダウンロードとビルド

## Ubunts にログインしてチェックアウト

```
> git clone https://github.com/vestige/raspi3-tutorial.git
> cd /raspi3-tutorial/03_uart1
> make
> cp kernel8.img kernel8.elf /home/vagrant/shared/
```

------
- boot
- sdカードにやく
https://qiita.com/toshinaga/items/8999d3fcda8e2c3e2667#configtxtの記述
- main.cを書き換え　while (1)

確認の仕方
https://github.com/TochigiRaspberryPICircle/bm/wiki/MEMO_akimach#2018-06-11