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

ビュートバランサーのメモリマップの指定したアドレスから、`char`型の値を通信で読み出す．

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。
* `char* out`：読み出した値を格納する変数のポインタ。

戻り値は，関数の実行の成否。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - Init関数が実行されていない。
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型が`char`型ではない．
* その他：USB通信に失敗した。詳細はエラーログを参照せよ。

## ReadUChar関数

```c
int BB2D_ReadUChar(const unsigned short addr, unsigned char* out);
```

ビュートバランサーのメモリマップの指定したアドレスから、`unsigned char`型の値を通信で読み出す．

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。
* `unsigned char* out`：読み出した値を格納する変数のポインタ。

戻り値は，関数の実行の成否。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - Init関数が実行されていない。
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型が`unsigned char`型ではない．
* その他：USB通信に失敗した。詳細はエラーログを参照せよ。

## ReadShort関数

```c
int BB2D_ReadShort(const unsigned short addr, short* out);
```

ビュートバランサーのメモリマップの指定したアドレスから、`short`型の値を通信で読み出す．

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。
* `short* out`：読み出した値を格納する変数のポインタ。

戻り値は，関数の実行の成否。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - Init関数が実行されていない。
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型が`short`型ではない．
* その他：USB通信に失敗した。詳細はエラーログを参照せよ。

## ReadUShort関数

```c
int BB2D_ReadUShort(const unsigned short addr, unsigned short* out);
```

ビュートバランサーのメモリマップの指定したアドレスから、`unsigned short`型の値を通信で読み出す．

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。
* `unsigned short* out`：読み出した値を格納する変数のポインタ。

戻り値は，関数の実行の成否。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - Init関数が実行されていない。
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型が`unsigned short`型ではない．
* その他：USB通信に失敗した。詳細はエラーログを参照せよ。

## ReadLong関数

```c
int BB2D_ReadLong(const unsigned short addr, long* out);
```

ビュートバランサーのメモリマップの指定したアドレスから、`long`型の値を通信で読み出す．

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。
* `long* out`：読み出した値を格納する変数のポインタ。

戻り値は，関数の実行の成否。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - Init関数が実行されていない。
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型が`long`型ではない．
* その他：USB通信に失敗した。詳細はエラーログを参照せよ。

## ReadULong関数

```c
int BB2D_ReadULong(const unsigned short addr, unsigned long* out);
```

ビュートバランサーのメモリマップの指定したアドレスから、`unsigned long`型の値を通信で読み出す．

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。
* `unsgined long* out`：読み出した値を格納する変数のポインタ。

戻り値は，関数の実行の成否。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - Init関数が実行されていない。
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型が`unsigned long`型ではない．
* その他：USB通信に失敗した。詳細はエラーログを参照せよ。

## ReadDouble関数

```c
int BB2D_ReadDouble(const unsigned short addr, double* out);
```

ビュートバランサーのメモリマップの指定したアドレスから、`double`型の値を通信で読み出す．

引数は、
* `const unsigned short addr`：メモリマップの読み出しアドレス。
* `double* out`：読み出した値を格納する変数のポインタ。

戻り値は，関数の実行の成否。
* `EXIT_SUCCESS`：処理が問題なく終了した．
* `EXIT_FAILURE`：いくつかの原因が考えられるので，同時に出力されるログに注意する．
  - Init関数が実行されていない。
  - 指定したアドレスが領域外参照になっている．
  - 指定したアドレスのデータ型が`double`型ではない．
* その他：USB通信に失敗した。詳細はエラーログを参照せよ。
