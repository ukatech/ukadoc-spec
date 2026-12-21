# 使用率信息

**カテゴリ:** 属性系统 \> 类型

一个 ghost 的使用率记录。可以通过 ghost 的名称或使用率排名指定。排名从0开始，`index(0)`指累计启动时间最长的 ghost。

`name` `sakuraname` `keroname`也存在于[Ghost 信息](ghost-info.md)中，但此处获取的是使用率记录中保存的名称。

## 可获取的内容

| 内容 | 按名称指定的示例 | 按排名指定的示例 |
|---|---|---|
| ghost 的名称 | [`rateofuselist(Emily/Phase4.5).name`](../rateofuselist-.name.md) | [`rateofuselist.index(0).name`](../rateofuselist.index-.name.md) |
| 主角色的名称 | [`rateofuselist(Emily/Phase4.5).sakuraname`](../rateofuselist-.sakuraname.md) | [`rateofuselist.index(0).sakuraname`](../rateofuselist.index-.sakuraname.md) |
| 搭档的名称 | [`rateofuselist(Emily/Phase4.5).keroname`](../rateofuselist-.keroname.md) | [`rateofuselist.index(0).keroname`](../rateofuselist.index-.keroname.md) |
| 启动次数 | [`rateofuselist(Emily/Phase4.5).boottime`](../rateofuselist-.boottime.md) | [`rateofuselist.index(0).boottime`](../rateofuselist.index-.boottime.md) |
| 启动时间（分钟） | [`rateofuselist(Emily/Phase4.5).bootminute`](../rateofuselist-.bootminute.md) | [`rateofuselist.index(0).bootminute`](../rateofuselist.index-.bootminute.md) |
| 启动次数（周报版） | [`rateofuselist(Emily/Phase4.5).boottimeweekly`](../rateofuselist-.boottimeweekly.md) | [`rateofuselist.index(0).boottimeweekly`](../rateofuselist.index-.boottimeweekly.md) |
| 启动时间（分钟）（周报版） | [`rateofuselist(Emily/Phase4.5).bootminuteweekly`](../rateofuselist-.bootminuteweekly.md) | [`rateofuselist.index(0).bootminuteweekly`](../rateofuselist.index-.bootminuteweekly.md) |
| 启动次数（月报版） | [`rateofuselist(Emily/Phase4.5).boottimemonthly`](../rateofuselist-.boottimemonthly.md) | [`rateofuselist.index(0).boottimemonthly`](../rateofuselist.index-.boottimemonthly.md) |
| 启动时间（分钟）（月报版） | [`rateofuselist(Emily/Phase4.5).bootminutemonthly`](../rateofuselist-.bootminutemonthly.md) | [`rateofuselist.index(0).bootminutemonthly`](../rateofuselist.index-.bootminutemonthly.md) |
| 启动时间占比（百分比） | [`rateofuselist(Emily/Phase4.5).percent`](../rateofuselist-.percent.md) | [`rateofuselist.index(0).percent`](../rateofuselist.index-.percent.md) |
| 启动时间占比（百分比）（周报版） | [`rateofuselist(Emily/Phase4.5).percentweekly`](../rateofuselist-.percentweekly.md) | [`rateofuselist.index(0).percentweekly`](../rateofuselist.index-.percentweekly.md) |
| 启动时间占比（百分比）（月报版） | [`rateofuselist(Emily/Phase4.5).percentmonthly`](../rateofuselist-.percentmonthly.md) | [`rateofuselist.index(0).percentmonthly`](../rateofuselist.index-.percentmonthly.md) |

已记录的 ghost 数量可通过[rateofuselist.count](../rateofuselist.count.md)获取。

SSP 2.9.52中存在周报版和月报版属性返回全时段值的缺陷。
