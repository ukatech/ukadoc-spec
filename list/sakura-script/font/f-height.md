# `\f[height,数値]`

**カテゴリ:** 文字変更コマンド

テキストを指定した文字サイズに変更する。

- **数値**: ピクセル数。
- **+数値 / -数値**: 現在のサイズからの増減（ピクセル）。
- **数値%**: バルーン設定の標準サイズに対する割合。
- **xx-small / x-small / small / medium / large / x-large / xx-large**: スタイルシートと同じ書き方。mediumが標準サイズで、1段階ごとに約1.2倍になる。
- **smaller / larger**: 現在のサイズの約1/1.2倍、1.2倍。
- **default**: バルーン設定の標準に戻る。
- **disable**: 無効表示と同じサイズになる。

**対応:** SSP / Ninix

## 記述例

```sakurascript
\f[height,15]15pixelで表示。\f[height,+3]3pixel大きくする。\f[height,200%]デフォルトサイズの200%で表示。\f[height,default]元のサイズに戻す。
```
