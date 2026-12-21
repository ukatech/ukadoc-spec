# 使用率信息

**カテゴリ:** 属性系统 \> 类型

一个 ghost 的使用率记录。可以按 ghost 名称或使用率排名指定。排名从0开始，`index(0)`指累计启动时间最长的 ghost。

`name` `sakuraname` `keroname`也存在于[Ghost 信息](ghost-info.md)中，但此处获取的是使用率记录中保存的名称。

| 属性名 | 按名称指定的示例 | 按排名指定的示例 | 内容 |
|---|---|---|---|
| name | [`rateofuselist(Emily/Phase4.5).name`](../rateofuselist-.name.md) | [`rateofuselist.index(0).name`](../rateofuselist.index-.name.md) | ghost 的名称 |
| sakuraname | [`rateofuselist(Emily/Phase4.5).sakuraname`](../rateofuselist-.sakuraname.md) | [`rateofuselist.index(0).sakuraname`](../rateofuselist.index-.sakuraname.md) | 本体侧的名称 |
| keroname | [`rateofuselist(Emily/Phase4.5).keroname`](../rateofuselist-.keroname.md) | [`rateofuselist.index(0).keroname`](../rateofuselist.index-.keroname.md) | 搭档侧的名称 |
| boottime | [`rateofuselist(Emily/Phase4.5).boottime`](../rateofuselist-.boottime.md) | [`rateofuselist.index(0).boottime`](../rateofuselist.index-.boottime.md) | 启动次数 |
| bootminute | [`rateofuselist(Emily/Phase4.5).bootminute`](../rateofuselist-.bootminute.md) | [`rateofuselist.index(0).bootminute`](../rateofuselist.index-.bootminute.md) | 启动时间（分钟） |
| boottimeweekly | [`rateofuselist(Emily/Phase4.5).boottimeweekly`](../rateofuselist-.boottimeweekly.md) | [`rateofuselist.index(0).boottimeweekly`](../rateofuselist.index-.boottimeweekly.md) | 启动次数（周报版） |
| bootminuteweekly | [`rateofuselist(Emily/Phase4.5).bootminuteweekly`](../rateofuselist-.bootminuteweekly.md) | [`rateofuselist.index(0).bootminuteweekly`](../rateofuselist.index-.bootminuteweekly.md) | 启动时间（分钟）（周报版） |
| boottimemonthly | [`rateofuselist(Emily/Phase4.5).boottimemonthly`](../rateofuselist-.boottimemonthly.md) | [`rateofuselist.index(0).boottimemonthly`](../rateofuselist.index-.boottimemonthly.md) | 启动次数（月报版） |
| bootminutemonthly | [`rateofuselist(Emily/Phase4.5).bootminutemonthly`](../rateofuselist-.bootminutemonthly.md) | [`rateofuselist.index(0).bootminutemonthly`](../rateofuselist.index-.bootminutemonthly.md) | 启动时间（分钟）（月报版） |
| percent | [`rateofuselist(Emily/Phase4.5).percent`](../rateofuselist-.percent.md) | [`rateofuselist.index(0).percent`](../rateofuselist.index-.percent.md) | 启动时间占比（百分比） |
| percentweekly | [`rateofuselist(Emily/Phase4.5).percentweekly`](../rateofuselist-.percentweekly.md) | [`rateofuselist.index(0).percentweekly`](../rateofuselist.index-.percentweekly.md) | 启动时间占比（百分比）（周报版） |
| percentmonthly | [`rateofuselist(Emily/Phase4.5).percentmonthly`](../rateofuselist-.percentmonthly.md) | [`rateofuselist.index(0).percentmonthly`](../rateofuselist.index-.percentmonthly.md) | 启动时间占比（百分比）（月报版） |

记录中的 ghost 数量可通过[rateofuselist.count](../rateofuselist.count.md)获取。

SSP 2.9.52存在周报版和月报版属性返回全部时间段的值的缺陷。
