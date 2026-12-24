# `\![open,dialog,color,パラメータ]`

**カテゴリ:** Open command

Opens a color palette dialog. Selecting a color in this dialog does not itself perform any action.<br />
When a selection is confirmed, the SHIORI event [OnSystemDialog](../../shiori-event/dialogbox/OnSystemDialog.md) occurs, with "color" in reference0 and the selected color in "R,G,B" format in Reference2. Each ghost author must implement and execute the actual processing at this point.<br />
When the dialog is closed, the SHIORI event [OnSystemDialogCancel](../../shiori-event/dialogbox/OnSystemDialogCancel.md) occurs.<br />
The following parameters can be specified, separated by commas.

- **--color=R G B**: The initially displayed color. Specify each RGB component from 0 to 255. If omitted, the color last selected in this dialog is used.
- **--id=event ID**: The ID sent to OnSystemDialog/OnSystemDialogCancel<br />
  If the event ID starts with On, an event with that ID occurs. The Reference contents are the same as for OnSystemDialog.<br />
  Reference0 always contains "color".

**対応:** SSP

## 記述例

```sakurascript
\![open,dialog,color,--color=255 0 0,--id=テストカラーダイアログ]初期表示色が赤のカラーパレットダイアログを表示。
```
