# OnRecycleBinStatusUpdate

**カテゴリ:** OS 狀態事件

檔案被放入資源回收筒，或在檔案總管中清空資源回收筒時觸發，並通知所有執行中的 ghost。<br />
此外，ghost 啟動時也會以 *\[NOTIFY\]* 通知。

- **Reference0**: 目前資源回收筒中的檔案數量
- **Reference1**: 目前資源回收筒中的檔案大小，單位為位元組
- **Reference2**: 目前資源回收筒中的檔案數量與前一次的差值
- **Reference3**: 目前資源回收筒中的檔案大小與前一次的差值，單位為位元組
- **Reference4**: 一律為 1（為相容 OnRecycleBinEmpty 而設的佔位值）
- **Reference5**: 一律為空（為相容 OnRecycleBinEmpty 而設的佔位值）

目前的數量和大小也可從屬性系統的 [system.recyclebin.(鍵)](../../propertysystem/property-system/system.recyclebin.md) 讀取。

**対応:** SSP 2.6.04／Ref4 為 2.6.35
