# 使用率資訊

**カテゴリ:** 屬性系統 \> 型別

單一 ghost 的使用率記錄。可以依 ghost 名稱或使用率排名指定。排名從 0 開始，`index(0)` 指啟動時間總計最長的 ghost。

`name` `sakuraname` `keroname` 也存在於 [Ghost 資訊](ghost-info.md)中，但此處取得的是使用率記錄中保留的名稱。

| 屬性名稱 | 依名稱指定的範例 | 依排名指定的範例 | 內容 |
|---|---|---|---|
| name | [`rateofuselist(Emily/Phase4.5).name`](../rateofuselist-.name.md) | [`rateofuselist.index(0).name`](../rateofuselist.index-.name.md) | ghost 的名稱 |
| sakuraname | [`rateofuselist(Emily/Phase4.5).sakuraname`](../rateofuselist-.sakuraname.md) | [`rateofuselist.index(0).sakuraname`](../rateofuselist.index-.sakuraname.md) | 本體側的名稱 |
| keroname | [`rateofuselist(Emily/Phase4.5).keroname`](../rateofuselist-.keroname.md) | [`rateofuselist.index(0).keroname`](../rateofuselist.index-.keroname.md) | 搭檔側的名稱 |
| boottime | [`rateofuselist(Emily/Phase4.5).boottime`](../rateofuselist-.boottime.md) | [`rateofuselist.index(0).boottime`](../rateofuselist.index-.boottime.md) | 啟動次數 |
| bootminute | [`rateofuselist(Emily/Phase4.5).bootminute`](../rateofuselist-.bootminute.md) | [`rateofuselist.index(0).bootminute`](../rateofuselist.index-.bootminute.md) | 啟動時間（分鐘） |
| boottimeweekly | [`rateofuselist(Emily/Phase4.5).boottimeweekly`](../rateofuselist-.boottimeweekly.md) | [`rateofuselist.index(0).boottimeweekly`](../rateofuselist.index-.boottimeweekly.md) | 啟動次數（週報版） |
| bootminuteweekly | [`rateofuselist(Emily/Phase4.5).bootminuteweekly`](../rateofuselist-.bootminuteweekly.md) | [`rateofuselist.index(0).bootminuteweekly`](../rateofuselist.index-.bootminuteweekly.md) | 啟動時間（分鐘）（週報版） |
| boottimemonthly | [`rateofuselist(Emily/Phase4.5).boottimemonthly`](../rateofuselist-.boottimemonthly.md) | [`rateofuselist.index(0).boottimemonthly`](../rateofuselist.index-.boottimemonthly.md) | 啟動次數（月報版） |
| bootminutemonthly | [`rateofuselist(Emily/Phase4.5).bootminutemonthly`](../rateofuselist-.bootminutemonthly.md) | [`rateofuselist.index(0).bootminutemonthly`](../rateofuselist.index-.bootminutemonthly.md) | 啟動時間（分鐘）（月報版） |
| percent | [`rateofuselist(Emily/Phase4.5).percent`](../rateofuselist-.percent.md) | [`rateofuselist.index(0).percent`](../rateofuselist.index-.percent.md) | 啟動時間比例（百分比） |
| percentweekly | [`rateofuselist(Emily/Phase4.5).percentweekly`](../rateofuselist-.percentweekly.md) | [`rateofuselist.index(0).percentweekly`](../rateofuselist.index-.percentweekly.md) | 啟動時間比例（百分比）（週報版） |
| percentmonthly | [`rateofuselist(Emily/Phase4.5).percentmonthly`](../rateofuselist-.percentmonthly.md) | [`rateofuselist.index(0).percentmonthly`](../rateofuselist.index-.percentmonthly.md) | 啟動時間比例（百分比）（月報版） |

使用 [rateofuselist.count](../rateofuselist.count.md) 取得記錄中的 ghost 數量。

SSP 2.9.52 的週報版和月報版屬性有回傳全期間數值的問題。
