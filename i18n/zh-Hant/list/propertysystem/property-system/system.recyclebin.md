# system.recyclebin.(鍵)

**カテゴリ:** 屬性系統

資源回收筒的狀態。(鍵) 可填入的字串如下。

- **count**: 目前資源回收筒中的檔案數量。為十進位整數。
- **size**: 目前資源回收筒中的檔案大小。單位為位元組，為十進位整數。

每次讀取時不會重新檢查資源回收筒，而是回傳 SSP 記錄的最新數值。資源回收筒的內容會在 SSP 收到變更通知時更新，因此在通知送達前的短暫期間，可能與實際狀態不符。<br />
數值與 [OnRecycleBinStatusUpdate](../../shiori-event/os-state/OnRecycleBinStatusUpdate.md) 的 Reference0、1 相同。

**対応:** SSP
