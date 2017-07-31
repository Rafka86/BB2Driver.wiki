# チュートリアル

このページではBB2Driverを用いたプログラミング方法について記していく．
使用する関数の細かい仕様については
[関数の解説](https://github.com/Rafka86/BB2Driver/wiki/explanation)や
[Read関数](https://github.com/Rafka86/BB2Driver/wiki/readfunc)，
[Write関数](https://github.com/Rafka86/BB2Driver/wiki/writefunc)を参照せよ．

さて，このページでは特にBB2Driverを利用する上で必ず書く必要のある部分，
別の言い方をすると，全てのプログラムの雛形となるプログラムを示して解説していく．
また，BB2Driverを利用したプログラムのコンパイルコマンドについても最後に記す．

## 基礎プログラム

USB通信を利用するには以下のプロセスが必要である．

1. 通信を行う為に必要な環境を整える．
2. USB接続を試みる．
3. 通信による制御を行う．
4. USB接続を切断する．
5. 通信を行うために整えた環境を開放する．

以上の手順をソースコードで表すと，以下のようになる．

```c
#include <bb2d.h>                   //BB2Driverを利用するにはbb2d.hのインクルードが必要

int main() {
  if (BB2D_Init()) return 1;        //BB2Driverの内部で利用している変数の初期化等
  if (BB2D_Connect()) return 1;     //ビュートバランサー2との接続を試みる

  if (BB2D_Disconnect()) return 1;  //ビュートバランサー2との接続を切断する
  if (BB2D_Exit()) return 1;        //終了処理

  return 0;
}
```

手順3に該当する部分は接続を確立したあと，即ち`BB2D_Connect()`と`BB2D_Disconnect()`の間に記述する．
このプログラム単体でもビュートバランサー2との接続確認を行うことができる．

## コンパイル

BB2Driverを利用したプログラムは，以下のコマンドでコンパイルすることができる．

`$ gcc {ソースファイル名} -lbb2d -o {実行ファイル名}`

仮に上に示したソースコードをコンパイルして実行したなら，
正しく動作しているならば以下のような出力が得られる．

```
$ ./{実行ファイル名}
Connect.
Disconnect.
$
```
