# チュートリアル

このページではBB2Driverを用いたプログラミング方法について記していく。
使用する関数の細かい仕様については
[関数の解説](https://github.com/Rafka86/BB2Driver/wiki/explanation)や
[Read関数](https://github.com/Rafka86/BB2Driver/wiki/readfunc)、
[Write関数](https://github.com/Rafka86/BB2Driver/wiki/writefunc)を参照せよ。

さて、このページでは特にBB2Driverを利用する上で必ず書く必要のある部分、
別の言い方をすると、全てのプログラムの雛形となるプログラムを示して解説していく。
また、BB2Driverを利用したプログラムのコンパイルコマンドについても最後に記す。

## 基礎プログラム

利用する上で必要となる関数を呼び出すソースコードを以下に示す。

<pre class="prettyprint linenums:">
  #include <bb2d.h>

  int main() {
    if (BB2D_Init()) return 1;
    if (BB2D_Connect()) return 1;

    if (BB2D_Disconnect()) return 1;
    if (BB2D_Exit()) return 1;

    return 0;
  }
</pre>
