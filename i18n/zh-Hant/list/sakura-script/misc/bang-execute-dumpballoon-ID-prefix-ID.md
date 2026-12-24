# `\![execute,dumpballoon,ディレクトリ,スコープID,prefix,イベントID]`

**カテゴリ:** 未分類指令

將指定 scope 的 balloon 目前繪製內容，以圖片形式輸出至指定目錄。<br />
與 surface 不同，無法指定狀態重新繪製，而是直接輸出當時繪製在 balloon 上的內容。輸出為套用縮放及半透明（包括淡入淡出）前的原始大小圖片。<br />
即使 balloon 隱藏，只要繪製內容仍然保留，就會輸出。<br />
輸出檔名為 prefix+scope ID+.png（例如：balloon0.png）。<br />
scope ID：指定與 `\s` 標籤相同的 ID。<br />
prefix：（可省略）加在輸出檔名開頭的字串。省略時為 balloon。<br />
事件 ID：（可省略）輸出完成後觸發指定事件。Reference0 包含成功輸出的檔案數（0 或 1）。<br />
輸出目的地的限制與 `\![execute,dumpsurface]` 相同。若超出限制範圍，則不輸出任何內容，並記錄於錯誤日誌。

\[2.9.08\] 也可以使用以下格式指定。以 -- 開頭的引數不限定順序，也可以與上述各引數混用（不以 -- 開頭的引數依出現順序視為目錄、scope ID、prefix、事件 ID）。<br />
除目錄外皆可省略，省略 scope ID 時為 0。

- **--dir=目錄**: 輸出目的地目錄。
- **--scope=scope ID**: scope ID。省略時為 0。
- **--prefix=prefix**: 加在輸出檔名開頭的字串。省略時為 balloon。
- **--event=事件 ID**: 事件 ID。--async= 也具有相同作用。省略時不會觸發事件。
- **--hide=項目**: 輸出不繪製指定項目而重新繪製的內容。省略時，直接輸出顯示中的內容。不會影響顯示中的 balloon。指定多個項目時，須如 "--hide=balloonmarker,balloonnum" 一樣以逗號分隔，並以雙引號包住整個引數。<br />
  balloonmarker：SSTP 標記（`\![set,balloonmarker]` 的顯示，以及透過 SSTP 接收的指令碼之來源顯示）<br />
  balloonnum：`\![set,balloonnum]` 的顯示<br />
  指定此選項時，輸出的不是當時的繪製內容，而是根據當時狀態重新繪製的內容（即使在 `\![lock,balloonrepaint]` 期間也會重新繪製）。

**対応:** SSP 2.9.02

## 記述例

```sakurascript
SSTPマーカーとballoonnumを除いて、\0のバルーンをdumpフォルダに出力する。\![execute,dumpballoon,--dir=dump,--scope=0,"--hide=balloonmarker,balloonnum"]
```
