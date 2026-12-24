# `\f[underline,パラメータ]`

**カテゴリ:** 文字変更コマンド

パラメータにtrueまたは1を指定すると下線を引きます。<br />
パラメータにfalseまたは0を指定すると無効。<br />
defaultを指定するとバルーン設定の標準に戻る。<br />
disableを指定すると無効表示と同じ設定になる。<br />
toggleを指定すると、いまの状態を反転する（有効なら無効に、無効なら有効にする）。

**対応:** SSP / Ninix

## 記述例

```sakurascript
\f[underline,1]文字に下部線を引く。\f[underline,default]バルーンのデフォルト設定にもどす。
```
