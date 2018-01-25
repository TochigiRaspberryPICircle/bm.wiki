# akimachのメモ

## 遊んでみたいこと

+ [x] ラズパイというよりはARM系のCPU、コンピュータの勉強のきっかけにしたい
+ [ ] 割り込み
+ [ ] メモリマップドI/O
+ [ ] ブートローダ
+ [ ] ELF
+ [ ] リンカスクリプト
+ [ ] libcの再実装
+ [ ] 組込みOS
+ [ ] マルチコア
+ [ ] アセンブリ言語
+ [ ] QEMU/エミュレータ
+ [ ] gcc/binutil
+ [ ] make/cmake

## 環境構築

Virtual Box / Vagrant / Dockerを使ってローカル環境を汚さずに開発環境を作りたい。

クロスコンパイラのツール

* gcc
	* お馴染みのコンパイラ
	* ARM向けにツールをビルドする必要あり
* binutil
	* ldやobjcopyのツールはこれについてくる
* qemu
	* オプション
	* エミュレータ

## 必要になりそうな機材

* USBシリアル変換ケーブル
	* [adafruit](https://www.adafruit.com/product/954), [switch-science](https://www.switch-science.com/catalog/1196/)
	* ラズパイにはシリアルポートがないので、デバッグ用に必要になるかも

## リンク集

* [BareMetalで遊ぶ　Raspberry Pi](https://tatsu-zine.com/books/raspi-bm)
	* ベアメタルの本
	* [jitomesky/RPi_Micon_C85book](https://github.com/jitomesky/RPi_Micon_C85book)
	* 対象ハードがRaspberry Pi Type Bなのがつらい
* RASPBERRY PI BARE METAL TUTORIALS
	* [BrianSidebotham/arm-tutorial-rpi](https://github.com/BrianSidebotham/arm-tutorial-rpi)
	* しばらく更新されてない
* [Bare metal Raspberry Pi 3 tutorials](https://github.com/bztsrc/raspi3-tutorial)
	* ラズパイ3が対象
	* ラズパイ3持ちなのでありがたい
	* クロスコンパイル環境の説明もある
	* ラズパイ3だと、64bit・マルチコア・GPUということを考えないといけない
* Interfaceの2017年2月号目次
	* [ラズパイからはじめるARMベアメタル・プログラム](http://www.kumikomi.net/interface/sample/201702/if02_076.pdf)という特集があるみたい
* [Raspberry Pi 3で64bitベアメタル(bare metal)プログラミング](http://d.hatena.ne.jp/cupnes/20160529/1464513206)
	* 未読
* [Raspberry Pi Zero WでベアメタルUART](http://blog.boochow.com/article/455145751.html)