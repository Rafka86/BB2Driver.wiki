# 必要なライブラリ

BB2Driverを利用するためには，以下のライブラリをインストールしておく必要がある．

* libusb-1.0

各ライブラリのインストール方法を記していく．

## libusb-1.0

libusb-1.0はUSBデバイスを簡単に利用するために作成されたライブラリである．
BB2Driverはこのライブラリを利用してUSB通信を実現しているので，このライブラリが無ければBB2Driverを利用することはできない．

私が動作を確認したOSでのlibusb-1.0の導入方法を以下に記していく．

### macOS 10.12 Sierra

Homebrewを利用してインストールできた．

`$ brew install libusb`

### Linux Mint 18.1 Serena MATE 64-bit

`apt-get`を利用してインストールできた．

`$ sudo apt-get install libusb-1.0-0 libusb-1.0-0-dev`

# BB2Driverのインストール

まず始めに，このリポジトリをクローンする．

`$ git clone https://github.com/Rafka86/BB2Driver.git`

次にBB2Driverの共有ライブラリ`libbb2d.so`を作成する．

`$ make`

最後に以下のコマンドで，`bb2d.h`を`/usr/local/include`へ，`libbb2d.so`を`/usr/local/lib`へそれぞれ移動する．

`$ make install`

以上でBB2Driverを利用するための準備は完了である．
