# `\x`

**カテゴリ:** Wait command

Makes the balloon wait for a click.<br />
After the click, the scope resets to `\0`, and the effects of `\f` (text formatting) Sakura Script commands are cleared. Sakura Script effects cleared by `\e` remain active.

To retain the contents after the click, use [`\x[noclear]`](x-noclear.md).

**対応:** Materia / SSP / CROW / Ninix

## 記述例

```sakurascript
\1ここで相方が\f[bold,1]トークする。\xクリック後、スコープはデフォルトの本体側に戻り、フォント変更のさくらスクリプトは解除される。
```
