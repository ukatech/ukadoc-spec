# `\f[italic,パラメータ]`

**カテゴリ:** 文字變更指令

參數指定為 true 或 1 時啟用斜體 Sample。<br />
參數指定為 false 或 0 時停用。<br />
指定 default 時還原為 balloon 設定的預設值。<br />
指定 disable 時使用與停用顯示相同的設定。<br />
指定 toggle 時反轉目前狀態（啟用時停用，停用時啟用）。\[2.9.53\]<br />
若字型不支援，則不會顯示為斜體。

**対応:** SSP / Ninix

## 記述例

```sakurascript
\f[italic,1]This is italic.\f[italic,default]バルーンのデフォルト設定にもどす。
```
