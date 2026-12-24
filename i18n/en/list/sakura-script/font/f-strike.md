# `\f[strike,パラメータ]`

**カテゴリ:** Text formatting commands

Specify true or 1 as the parameter to enable strikethrough: sample.<br />
Specify false or 0 as the parameter to disable it.<br />
Specify default to restore the balloon's default setting.<br />
Specify disable to use the same setting as disabled display.<br />
Specify toggle to invert the current state (disable it if enabled, or enable it if disabled). \[2.9.53\]

**対応:** SSP / Ninix

## 記述例

```sakurascript
\f[strike,1]文字に打ち消し線を引く。\f[strike,default]バルーンのデフォルト設定にもどす。
```
