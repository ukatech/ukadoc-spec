# `\f[sub,パラメータ]`

**カテゴリ:** 文字變更指令

參數指定為 true 或 1 時啟用下標 <sub>範例</sub>。<br />
參數指定為 false 或 0 時停用。<br />
指定 default 時還原為 balloon 設定的預設值。<br />
指定 disable 時使用與停用顯示相同的設定。<br />
指定 toggle 時反轉目前狀態（上標或下標變為一般文字，一般文字則啟用下標）。

**対応:** SSP / Ninix

## 記述例

```sakurascript
文字を\f[sub,1]下付き文字にする。\f[sub,default]バルーンのデフォルト設定にもどす。
```
