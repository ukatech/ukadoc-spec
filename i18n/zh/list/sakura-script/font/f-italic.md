# `\f[italic,パラメータ]`

**カテゴリ:** 文字修改命令

参数指定为 true 或 1 时启用斜体示例。<br />
参数指定为 false 或 0 时禁用。<br />
指定 default 时恢复 balloon 设置中的默认值。<br />
指定 disable 时使用与禁用显示相同的设置。<br />
指定 toggle 时反转当前状态（启用则禁用，禁用则启用）。\[2.9.53\]<br />
如果字体不支持，则不会显示为斜体。

**対応:** SSP / Ninix

## 記述例

```sakurascript
\f[italic,1]This is italic.\f[italic,default]バルーンのデフォルト設定にもどす。
```
