# lastboot_time

**カテゴリ:** 屬性系統 \> 通用屬性名稱

**型別:** [Ghost 資訊](../type/ghost-info.md)

最後一次啟動目標 ghost 的日期和時間。格式為年,月,日,時,分,秒（本地時間）。若無記錄則為 0,0,0,0,0,0。<br />
由於在 ghost 啟動時記錄，因此執行中的 ghost 會顯示本次而非上次的啟動時間。一旦取得，該值可能要到結束 SSP 前都不會更新。

**対応:** SSP

## 可用的路徑

- **Ghost 資訊**: `currentghost.lastboot_time` / `ghostlist.current.lastboot_time` / `ghostlist(Emily/Phase4.5).lastboot_time` / `ghostlist.index(0).lastboot_time` / `activeghostlist.current.lastboot_time` / `activeghostlist(Emily/Phase4.5).lastboot_time` / `activeghostlist.index(0).lastboot_time` / `history.ghost(Emily/Phase4.5).lastboot_time` / `history.ghost.index(0).lastboot_time`
