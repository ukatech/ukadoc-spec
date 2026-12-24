# `\f[outline,パラメータ]`

**カテゴリ:** 文字變更指令

參數指定為 true 或 1 時啟用空心字。<br />
參數指定為 false 或 0 時停用。<br />
指定 default 時還原為 balloon 設定的預設值。<br />
指定 disable 時使用與停用顯示相同的設定。<br />
指定 toggle 時反轉目前狀態（啟用時停用，停用時啟用）。\[2.9.53\]

**対応:** SSP

## 記述例

```sakurascript
\f[height,30]\f[outline,1]白抜きにする。\f[outline,default]バルーンのデフォルト設定にもどす。
```
