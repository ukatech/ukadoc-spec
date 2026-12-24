# `\x`

**カテゴリ:** 等待指令

使 balloon 等待點擊。<br />
點擊後，scope 會重設為 `\0`，`\f`（文字裝飾）類 Sakura Script 的效果也會解除。由 `\e` 解除的 Sakura Script 效果則會持續。

若要在點擊後保留內容，請使用 [`\x[noclear]`](x-noclear.md)。

**対応:** Materia / SSP / CROW / Ninix

## 記述例

```sakurascript
\1ここで相方が\f[bold,1]トークする。\xクリック後、スコープはデフォルトの本体側に戻り、フォント変更のさくらスクリプトは解除される。
```
