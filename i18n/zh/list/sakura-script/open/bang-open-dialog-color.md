# `\![open,dialog,color,パラメータ]`

**カテゴリ:** 打开命令

打开调色板对话框。在此对话框中指定颜色不会直接执行任何操作。<br />
确认时触发 SHIORI 事件 [OnSystemDialog](../../shiori-event/dialogbox/OnSystemDialog.md)，reference0 中存储“color”，Reference2 中以“R,G,B”格式存储所选颜色，因此各 ghost 作者需要在此编写并执行实际处理。<br />
关闭时触发 SHIORI 事件 [OnSystemDialogCancel](../../shiori-event/dialogbox/OnSystemDialogCancel.md)。<br />
可指定以下参数，以逗号分隔。

- **--color=R G B**: 初始显示颜色。分别以0～255指定 RGB。省略时使用上次在此对话框中选择的颜色。
- **--id=事件ID**: 发送给 OnSystemDialog/OnSystemDialogCancel 的 ID<br />
  将事件 ID 设为以 On 开头的名称时，触发该 ID 对应的事件。Reference 的内容与 OnSystemDialog 相同。<br />
  Reference0 固定为“color”。

**対応:** SSP

## 記述例

```sakurascript
\![open,dialog,color,--color=255 0 0,--id=テストカラーダイアログ]初期表示色が赤のカラーパレットダイアログを表示。
```
