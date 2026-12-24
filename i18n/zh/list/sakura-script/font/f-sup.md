# `\f[sup,パラメータ]`

**カテゴリ:** 文字修改命令

参数指定为 true 或 1 时启用上标文字 <sup>示例</sup>。<br />
参数指定为 false 或 0 时禁用。<br />
指定 default 时恢复 balloon 设置中的默认值。<br />
指定 disable 时使用与禁用显示相同的设置。<br />
指定 toggle 时反转当前状态（上标或下标变为普通文字，普通文字则启用上标）。

**対応:** SSP / Ninix

## 記述例

```sakurascript
文字を\f[sup,1]上付き文字にする。\f[sup,default]バルーンのデフォルト設定にもどす。
```
