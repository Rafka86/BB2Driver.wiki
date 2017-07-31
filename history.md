# 更新履歴

## Ver.1.1.1 (July 5, 2017)

* Makefileにインストールターゲットを記述した．

## Ver.1.1 (July 5, 2017)

* 使用していない関数を削除した．
  - GetInt関数
  - GetUInt関数
  - GetFloat関数
  - WriteInt関数
  - WriteUInt関数
  - WriteFloat関数
* 読み書きしようとしているメモリマップの型と扱う型が一致しているか確認するようにした．
* 通信によって直接メモリの内容を読む関数を作成した．
  - ReadChar関数
  - ReadUChar関数
  - ReadShort関数
  - ReadUShort関数
  - ReadLong関数
  - ReadULong関数
  - ReadDouble関数
* Init関数を追加し，初期化と接続の処理を分離した．
* Exit関数を追加し，開放と切断の処理を分離した．
* マジックナンバーをある程度削除した．

## Ver.1.0 (June 20, 2017)

* Connect関数を作成した．
* Disconnect関数を作成した．
* 読み込み関数群を作成した．
  - Read関数
  - GetChar関数
  - GetUChar関数
  - GetShort関数
  - GetUShort関数
  - GetInt関数
  - GetUInt関数
  - GetLong関数
  - GetULong関数
  - GetFloat関数
  - GetDouble関数
* 書き込み関数群を作成した．
  - WriteChar関数
  - WriteUChar関数
  - WriteShort関数
  - WriteUShort関数
  - WriteInt関数
  - WriteUInt関数
  - WriteLong関数
  - WriteULong関数
  - WriteFloat関数
  - WriteDouble関数
