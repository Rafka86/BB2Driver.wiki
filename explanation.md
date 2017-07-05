# 関数の解説

このページでは、BB2Driverで利用できる全ての関数について、

* 関数の処理内容
* 関数の引数
* 関数の戻り値

をそれぞれ説明していく。

## Init関数

```c
int BB2D_Init();
```

libusbの初期化や、コンテキストの作成、
BB2Driverの内部で使用する変数の初期化を行う。


## Connect関数

```c
int BB2D_Connect();
```

ビュートバランサー2との接続を試みる。

## Disconnect関数

```c
int BB2D_Disconnect();
```

ビュートバランサー2との切断を試みる。

## Exit関数

```c
int BB2D_Exit();
```

コンテキストの破棄や、libusbの終了処理を行う。

## Read関数群

ビュートバランサー2が提供しているメモリマップから、データを読む為の関数群。
種類が多いので
[Read関数](https://github.com/Rafka86/BB2Driver/wiki/readfunc)
にページを分割した。

## Write 関数群

ビュートバランサー2が提供しているメモリマップへ、データを書く為の関数群。
種類が多いので
[Write関数](https://github.com/Rafka86/BB2Driver/wiki/writefunc)
にページを分割した。
