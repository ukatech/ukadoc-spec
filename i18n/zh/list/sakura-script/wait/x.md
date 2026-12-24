# `\x`

**カテゴリ:** 等待命令

使 balloon 等待点击。<br />
点击后，scope 重置为`\0`，`\f`（文字装饰）类 Sakura Script 的效果也会解除。由`\e`解除的 Sakura Script 效果则继续保留。

如果希望点击后保留内容，请使用[`\x[noclear]`](x-noclear.md)。

**対応:** Materia / SSP / CROW / Ninix

## 記述例

```sakurascript
\1ここで相方が\f[bold,1]トークする。\xクリック後、スコープはデフォルトの本体側に戻り、フォント変更のさくらスクリプトは解除される。
```
