# `\![execute,filewatch,パス,オプション...]`

**カテゴリ:** 未分類指令

開始監視指定的檔案或目錄，每次發生變化時以 [OnExecuteFileWatchChange](../../shiori-event/other-communication/OnExecuteFileWatchChange.md) 通知。若無法開始監視，或監視期間目標目錄消失，則以 [OnExecuteFileWatchFailure](../../shiori-event/other-communication/OnExecuteFileWatchFailure.md) 通知，並結束該項監視。無法從 SSTP 等外部傳入的腳本執行。<br />
參數如下。

- **路徑**：要監視的檔案或目錄。若指定相對路徑，會解讀為相對於 ghost/master/ 的路徑。
- **--async=事件或識別碼**：指定以 On 開頭的字串時，會觸發該事件，而非下述事件。省略時觸發下述事件，識別碼為空。
- **--debounce=毫秒**：收到變化通知後等待指定時間，若期間沒有新的變化則發出通知。變化持續時會繼續等待，因此寫入過程中的連續變化會合併為一次通知。但即使變化未停止，從第一次變化起經過指定時間的 3 倍後仍會發出通知。省略時為 500。指定 0 時不等待，立即通知。

指定檔案時，會通知更新、建立和刪除。也可指定尚不存在的檔案，建立時會收到通知。但存放該檔案的目錄必須存在。<br />
指定目錄時，僅通知其直屬層級的檔案或目錄發生建立、刪除、重新命名或更新。不會通知是哪個檔案發生變化，也不會通知子目錄內的變化。若要作為目錄監視，該目錄必須在執行時存在（不存在的路徑會作為檔案監視）。<br />
再次指定相同路徑時，會取代先前的設定。ghost 結束時會解除所有監視。

**対応:** SSP 2.8.91

## 記述例

```sakurascript
\![execute,filewatch,config.json,--async=OnConfigChanged]ghost/master/config.jsonが変化するたびに、OnConfigChangedイベントが起きる。
```
