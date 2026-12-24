# `\![open,dialog,color,パラメータ]`

**カテゴリ:** 開啟指令

開啟調色盤對話方塊。在此對話方塊中指定顏色，並不會實際執行任何動作。<br />
確認時會觸發 SHIORI 事件 [OnSystemDialog](../../shiori-event/dialogbox/OnSystemDialog.md)，reference0 儲存「color」，Reference2 以「R,G,B」格式儲存選取的顏色，因此各 ghost 作者須在此自行編寫並執行實際處理。<br />
關閉時會觸發 SHIORI 事件 [OnSystemDialogCancel](../../shiori-event/dialogbox/OnSystemDialogCancel.md)。<br />
可指定以下參數，以逗號分隔。

- **--color=R G B**: 初始顯示顏色。RGB 分別以0～255指定。省略時為上次在此對話方塊中選取的顏色。
- **--id=事件ID**: 傳送至 OnSystemDialog/OnSystemDialogCancel 的 ID<br />
  將事件 ID 設為以 On 開頭時，會觸發該 ID 的事件。Reference 的內容與 OnSystemDialog 相同。<br />
  Reference0 固定填入「color」。

**対応:** SSP

## 記述例

```sakurascript
\![open,dialog,color,--color=255 0 0,--id=テストカラーダイアログ]初期表示色が赤のカラーパレットダイアログを表示。
```
