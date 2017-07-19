# 関数の解説

このページでは，BB2Driverで利用できる関数の内、読み出しの関数を対象として，

* 関数の処理内容
* 関数の引数
* 関数の戻り値

をそれぞれ説明していく．

## Read関数

```c
int BB2D_Read(const unsigned short addr, const unsigned short size);
```

ビュートバランサーのメモリマップの指定したアドレスから、
指定したサイズ分読み出してローカルのメモリマップに保存する。
サイズが60Byteより大きい場合は、複数の通信パケットを発行して指定したサイズの分の読み出しを行う。

引数は、
* `const unsigned short addr`：メモリマップの読み出し開始アドレス。
* `const unsigned short size`：`addr`で指定した位置から読み出すデータの大きさ。単位はバイト。

戻り値は，
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので、エラーログに注意する。
  - Init関数がまだ実行されていない。
  - 指定したアドレスやサイズでは領域外参照を起こす。
* その他：USB通信に失敗した．詳細はエラーログ参照せよ．

## GetChar関数

```c
char BB2D_GetChar(const unsigned short addr);
```

ローカルのメモリマップの指定したアドレスから値をchar型として読み出す．
ローカルからの読み出しなので通信は行われない。

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。

戻り値は，読み出した値と失敗した場合はエラーコード。
ただしこの仕様は良くないので近日変更予定。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型がchar型ではない．

## GetUChar関数

```c
unsigned char BB2D_GetUChar(const unsigned short addr);
```

ローカルのメモリマップの指定したアドレスから値をunsigned char型として読み出す．
ローカルからの読み出しなので通信は行われない。

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。

戻り値は，読み出した値と失敗した場合はエラーコード。
ただしこの仕様は良くないので近日変更予定。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型がunsigned char型ではない．

## GetShort関数

```c
short BB2D_GetShort(const unsigned short addr);
```

ローカルのメモリマップの指定したアドレスから値をshort型として読み出す．
ローカルからの読み出しなので通信は行われない。

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。

戻り値は，読み出した値と失敗した場合はエラーコード。
ただしこの仕様は良くないので近日変更予定。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型がshort型ではない．

## GetUShort関数

```c
unsigned short BB2D_GetUShort(const unsigned short addr);
```

ローカルのメモリマップの指定したアドレスから値をunsigned short型として読み出す．
ローカルからの読み出しなので通信は行われない。

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。

戻り値は，読み出した値と失敗した場合はエラーコード。
ただしこの仕様は良くないので近日変更予定。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型がunsgined short型ではない．

## GetLong関数

```c
long BB2D_GetLong(const unsigned short addr);
```

ローカルのメモリマップの指定したアドレスから値をlong型として読み出す．
ローカルからの読み出しなので通信は行われない。

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。

戻り値は，読み出した値と失敗した場合はエラーコード。
ただしこの仕様は良くないので近日変更予定。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型がlong型ではない．

## GetULong関数

```c
unsigned long BB2D_GetULong(const unsigned short addr);
```

ローカルのメモリマップの指定したアドレスから値をunsigned long型として読み出す．
ローカルからの読み出しなので通信は行われない。

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。

戻り値は，読み出した値と失敗した場合はエラーコード。
ただしこの仕様は良くないので近日変更予定。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型がunsigned long型ではない．

## GetDouble関数

```c
double BB2D_GetDouble(const unsigned short addr);
```

ローカルのメモリマップの指定したアドレスから値をdouble型として読み出す．
ローカルからの読み出しなので通信は行われない。

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。

戻り値は，読み出した値と失敗した場合はエラーコード。
ただしこの仕様は良くないので近日変更予定。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型がdouble型ではない．

## ReadChar関数

```c
int BB2D_ReadChar(const unsigned short addr, char* out);
```

ビュートバランサーのメモリマップの指定したアドレスから値をchar型として読み出す．
通信を行う。

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。
* `char* out`：読み出した値を格納する変数のポインタ。

戻り値は，関数の実行の成否。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - Init関数が実行されていない。
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型がchar型ではない．
* その他：USB通信に失敗した。詳細はエラーログを参照せよ。

## GetUChar関数

```c
unsigned char BB2D_GetUChar(const unsigned short addr);
```

ローカルのメモリマップの指定したアドレスから値をunsigned char型として読み出す．

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。

戻り値は，読み出した値と失敗した場合はエラーコード。
ただしこの仕様は良くないので近日変更予定。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型がunsigned char型ではない．

## GetShort関数

```c
short BB2D_GetShort(const unsigned short addr);
```

ローカルのメモリマップの指定したアドレスから値をshort型として読み出す．

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。

戻り値は，読み出した値と失敗した場合はエラーコード。
ただしこの仕様は良くないので近日変更予定。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型がshort型ではない．

## GetUShort関数

```c
unsigned short BB2D_GetUShort(const unsigned short addr);
```

ローカルのメモリマップの指定したアドレスから値をunsigned short型として読み出す．

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。

戻り値は，読み出した値と失敗した場合はエラーコード。
ただしこの仕様は良くないので近日変更予定。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型がunsgined short型ではない．

## GetLong関数

```c
long BB2D_GetLong(const unsigned short addr);
```

ローカルのメモリマップの指定したアドレスから値をlong型として読み出す．

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。

戻り値は，読み出した値と失敗した場合はエラーコード。
ただしこの仕様は良くないので近日変更予定。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型がlong型ではない．

## GetULong関数

```c
unsigned long BB2D_GetULong(const unsigned short addr);
```

ローカルのメモリマップの指定したアドレスから値をunsigned long型として読み出す．

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。

戻り値は，読み出した値と失敗した場合はエラーコード。
ただしこの仕様は良くないので近日変更予定。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型がunsigned long型ではない．

## GetDouble関数

```c
double BB2D_GetDouble(const unsigned short addr);
```

ローカルのメモリマップの指定したアドレスから値をdouble型として読み出す．

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。

戻り値は，読み出した値と失敗した場合はエラーコード。
ただしこの仕様は良くないので近日変更予定。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型がdouble型ではない．
