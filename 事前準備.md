# 必要なライブラリ

BB2Driverを利用するためには、以下のライブラリをインストールしておく必要がある。

* libusb-1.0

各ライブラリのインストール方法を記していく。

## libusb-1.0

libusb-1.0はUSBデバイスを簡単に利用するために作成されたライブラリである。
BB2Driverはこのライブラリを利用してUSB通信を実現しているので、このライブラリが無ければBB2Driverを利用することはできない。

### Macでの導入方法

Homebrewを利用して簡単にインストールできる。

`$ brew install libusb`

### Dabian系Linuxディストリビューションでの導入方法

`apt-get`で簡単にインストールできる。

`$ sudo apt-get install libusb-1.0-0 libusb-1.0-0-dev`