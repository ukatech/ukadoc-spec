# Usage rate information

**カテゴリ:** Property system \> type

Usage records for one ghost. A ghost can be specified by name or by usage rank. Ranks start at 0, with `index(0)` referring to the ghost with the longest total running time.

`name`, `sakuraname`, and `keroname` are also available in [Ghost information](ghost-info.md), but the names obtained here are those stored in the usage records.

## Available properties

| Description | Example by name | Example by rank |
|---|---|---|
| Ghost name | [`rateofuselist(Emily/Phase4.5).name`](../rateofuselist-.name.md) | [`rateofuselist.index(0).name`](../rateofuselist.index-.name.md) |
| Main character name | [`rateofuselist(Emily/Phase4.5).sakuraname`](../rateofuselist-.sakuraname.md) | [`rateofuselist.index(0).sakuraname`](../rateofuselist.index-.sakuraname.md) |
| Companion name | [`rateofuselist(Emily/Phase4.5).keroname`](../rateofuselist-.keroname.md) | [`rateofuselist.index(0).keroname`](../rateofuselist.index-.keroname.md) |
| Launch count | [`rateofuselist(Emily/Phase4.5).boottime`](../rateofuselist-.boottime.md) | [`rateofuselist.index(0).boottime`](../rateofuselist.index-.boottime.md) |
| Running time (minutes) | [`rateofuselist(Emily/Phase4.5).bootminute`](../rateofuselist-.bootminute.md) | [`rateofuselist.index(0).bootminute`](../rateofuselist.index-.bootminute.md) |
| Launch count (weekly report) | [`rateofuselist(Emily/Phase4.5).boottimeweekly`](../rateofuselist-.boottimeweekly.md) | [`rateofuselist.index(0).boottimeweekly`](../rateofuselist.index-.boottimeweekly.md) |
| Running time (minutes) (weekly report) | [`rateofuselist(Emily/Phase4.5).bootminuteweekly`](../rateofuselist-.bootminuteweekly.md) | [`rateofuselist.index(0).bootminuteweekly`](../rateofuselist.index-.bootminuteweekly.md) |
| Launch count (monthly report) | [`rateofuselist(Emily/Phase4.5).boottimemonthly`](../rateofuselist-.boottimemonthly.md) | [`rateofuselist.index(0).boottimemonthly`](../rateofuselist.index-.boottimemonthly.md) |
| Running time (minutes) (monthly report) | [`rateofuselist(Emily/Phase4.5).bootminutemonthly`](../rateofuselist-.bootminutemonthly.md) | [`rateofuselist.index(0).bootminutemonthly`](../rateofuselist.index-.bootminutemonthly.md) |
| Running time percentage | [`rateofuselist(Emily/Phase4.5).percent`](../rateofuselist-.percent.md) | [`rateofuselist.index(0).percent`](../rateofuselist.index-.percent.md) |
| Running time percentage (weekly report) | [`rateofuselist(Emily/Phase4.5).percentweekly`](../rateofuselist-.percentweekly.md) | [`rateofuselist.index(0).percentweekly`](../rateofuselist.index-.percentweekly.md) |
| Running time percentage (monthly report) | [`rateofuselist(Emily/Phase4.5).percentmonthly`](../rateofuselist-.percentmonthly.md) | [`rateofuselist.index(0).percentmonthly`](../rateofuselist.index-.percentmonthly.md) |

The number of recorded ghosts can be obtained with [rateofuselist.count](../rateofuselist.count.md).

In SSP 2.9.52, a bug causes the weekly and monthly report properties to return values for the entire period.
