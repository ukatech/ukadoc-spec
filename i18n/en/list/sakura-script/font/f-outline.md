# `\f[outline,パラメータ]`

**カテゴリ:** Text formatting commands

Specify true or 1 as the parameter to enable outlined text.<br />
Specify false or 0 as the parameter to disable it.<br />
Specify default to restore the balloon's default setting.<br />
Specify disable to use the same setting as disabled display.<br />
Specify toggle to invert the current state (disable it if enabled, or enable it if disabled). \[2.9.53\]

**対応:** SSP

## 記述例

```sakurascript
\f[height,30]\f[outline,1]白抜きにする。\f[outline,default]バルーンのデフォルト設定にもどす。
```
