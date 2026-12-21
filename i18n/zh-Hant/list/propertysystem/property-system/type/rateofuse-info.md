# 使用率資訊

**カテゴリ:** 屬性系統 \> 型別

單一 ghost 的使用率紀錄。可透過 ghost 名稱或使用率排名指定。排名從 0 開始，`index(0)` 指啟動時間總計最長的 ghost。

[Ghost 資訊](ghost-info.md)中也有 `name` `sakuraname` `keroname`，但此處取得的是使用率紀錄中保留的名稱。

## 可取得的內容

| 內容 | 以名稱指定的範例 | 以排名指定的範例 |
|---|---|---|
| ghost 的名稱 | [`rateofuselist(Emily/Phase4.5).name`](../rateofuselist-.name.md) | [`rateofuselist.index(0).name`](../rateofuselist.index-.name.md) |
| 本體的名稱 | [`rateofuselist(Emily/Phase4.5).sakuraname`](../rateofuselist-.sakuraname.md) | [`rateofuselist.index(0).sakuraname`](../rateofuselist.index-.sakuraname.md) |
| 搭檔的名稱 | [`rateofuselist(Emily/Phase4.5).keroname`](../rateofuselist-.keroname.md) | [`rateofuselist.index(0).keroname`](../rateofuselist.index-.keroname.md) |
| 啟動次數 | [`rateofuselist(Emily/Phase4.5).boottime`](../rateofuselist-.boottime.md) | [`rateofuselist.index(0).boottime`](../rateofuselist.index-.boottime.md) |
| 啟動時間（分鐘） | [`rateofuselist(Emily/Phase4.5).bootminute`](../rateofuselist-.bootminute.md) | [`rateofuselist.index(0).bootminute`](../rateofuselist.index-.bootminute.md) |
| 啟動次數（週報版） | [`rateofuselist(Emily/Phase4.5).boottimeweekly`](../rateofuselist-.boottimeweekly.md) | [`rateofuselist.index(0).boottimeweekly`](../rateofuselist.index-.boottimeweekly.md) |
| 啟動時間（分鐘）（週報版） | [`rateofuselist(Emily/Phase4.5).bootminuteweekly`](../rateofuselist-.bootminuteweekly.md) | [`rateofuselist.index(0).bootminuteweekly`](../rateofuselist.index-.bootminuteweekly.md) |
| 啟動次數（月報版） | [`rateofuselist(Emily/Phase4.5).boottimemonthly`](../rateofuselist-.boottimemonthly.md) | [`rateofuselist.index(0).boottimemonthly`](../rateofuselist.index-.boottimemonthly.md) |
| 啟動時間（分鐘）（月報版） | [`rateofuselist(Emily/Phase4.5).bootminutemonthly`](../rateofuselist-.bootminutemonthly.md) | [`rateofuselist.index(0).bootminutemonthly`](../rateofuselist.index-.bootminutemonthly.md) |
| 啟動時間比例（百分比） | [`rateofuselist(Emily/Phase4.5).percent`](../rateofuselist-.percent.md) | [`rateofuselist.index(0).percent`](../rateofuselist.index-.percent.md) |
| 啟動時間比例（百分比）（週報版） | [`rateofuselist(Emily/Phase4.5).percentweekly`](../rateofuselist-.percentweekly.md) | [`rateofuselist.index(0).percentweekly`](../rateofuselist.index-.percentweekly.md) |
| 啟動時間比例（百分比）（月報版） | [`rateofuselist(Emily/Phase4.5).percentmonthly`](../rateofuselist-.percentmonthly.md) | [`rateofuselist.index(0).percentmonthly`](../rateofuselist.index-.percentmonthly.md) |

已記錄的 ghost 數量可透過 [rateofuselist.count](../rateofuselist.count.md) 取得。

SSP 2.9.52 的週報版與月報版屬性有回傳全期間數值的錯誤。
