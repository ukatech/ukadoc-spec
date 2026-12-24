# `\f[sub,パラメータ]`

**カテゴリ:** Text formatting commands

Specify true or 1 as the parameter to enable subscript: <sub>sample</sub>.<br />
Specify false or 0 as the parameter to disable it.<br />
Specify default to restore the balloon's default setting.<br />
Specify disable to use the same setting as disabled display.<br />
Specify toggle to invert the current state (restore normal text if superscript or subscript is enabled, or enable subscript if the text is normal).

**対応:** SSP / Ninix

## 記述例

```sakurascript
文字を\f[sub,1]下付き文字にする。\f[sub,default]バルーンのデフォルト設定にもどす。
```
