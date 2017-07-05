# 関数の解説

このページでは，BB2Driverで利用できる全ての関数について，

* 関数の処理内容
* 関数の引数
* 関数の戻り値

をそれぞれ説明していく．

## Init関数

```c
int BB2D_Init();
```

libusbの初期化や，コンテキストの作成，
BB2Driverの内部で使用する変数の初期化を行う．

戻り値は，
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：既にInit関数を呼び出した後なのにこの関数を呼び出した．
* その他：`libusb_init`の実行に失敗した．

## Connect関数

```c
int BB2D_Connect();
```

ビュートバランサー2との接続を試みる．

戻り値は，
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - Init関数がまだ実行されていない．
  - USB接続が既に確立されている．
  - USB接続が確立できなかった．
* その他：libusb関連でのエラーコード．
  - PCに接続されているUSBデバイスの一覧の取得に失敗した．
  - USBデバイスのインターフェースのclaimに失敗した．

## Disconnect関数

```c
int BB2D_Disconnect();
```

ビュートバランサー2との切断を試みる．

戻り値は，
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - Init関数がまだ実行されていない．
  - USB接続が確立されていない．
* その他：libusb関連でのエラーコード．
  - USBデバイスのインターフェースのreleaseに失敗した．

## Exit関数

```c
int BB2D_Exit();
```

コンテキストの破棄や，libusbの終了処理を行う．

戻り値は，
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`： Init関数がまだ実行されていない．
* その他：USB接続が確立されていた場合，その切断を試みるが，失敗した場合のエラーコードを示す．

## Read関数群

ビュートバランサー2が提供しているメモリマップから，データを読む為の関数群．
種類が多いので
[Read関数](https://github.com/Rafka86/BB2Driver/wiki/readfunc)
にページを分割した．

## Write 関数群

ビュートバランサー2が提供しているメモリマップへ，データを書く為の関数群．
種類が多いので
[Write関数](https://github.com/Rafka86/BB2Driver/wiki/writefunc)
にページを分割した．
