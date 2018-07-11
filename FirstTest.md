# はじめのテスト
* Ubunts にログインしてチェックアウト

```
> git clone https://github.com/vestige/raspi3-tutorial.git
> cd /raspi3-tutorial/03_uart1
> make
> cp kernel8.img kernel8.elf /home/vagrant/shared/
```

------
- boot
- sdカードにやく
   - https://qiita.com/toshinaga/items/8999d3fcda8e2c3e2667#configtxtの記述
- main.cを書き換え　while (1)

- 確認の仕方
https://github.com/TochigiRaspberryPICircle/bm/wiki/MEMO_akimach#2018-06-11