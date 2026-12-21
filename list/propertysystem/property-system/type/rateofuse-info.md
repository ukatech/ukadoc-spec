# 利用率情報

**カテゴリ:** プロパティシステム \> 型

ゴースト1体の使用率の記録。ゴーストの名前で指定する書き方と、使用率の順位で指定する書き方がある。順位は0から始まり、`index(0)`が、起動時間の合計が最も長いゴーストを指す。

`name` `sakuraname` `keroname`は[ゴースト情報](ghost-info.md)にもあるが、ここで取得できるのは使用率の記録に残っている名前である。

| プロパティ名 | 名前で指定する例 | 順位で指定する例 | 内容 |
|---|---|---|---|
| name | [`rateofuselist(Emily/Phase4.5).name`](../rateofuselist-.name.md) | [`rateofuselist.index(0).name`](../rateofuselist.index-.name.md) | ゴーストの名称 |
| sakuraname | [`rateofuselist(Emily/Phase4.5).sakuraname`](../rateofuselist-.sakuraname.md) | [`rateofuselist.index(0).sakuraname`](../rateofuselist.index-.sakuraname.md) | 本体側の名前 |
| keroname | [`rateofuselist(Emily/Phase4.5).keroname`](../rateofuselist-.keroname.md) | [`rateofuselist.index(0).keroname`](../rateofuselist.index-.keroname.md) | 相方側の名前 |
| boottime | [`rateofuselist(Emily/Phase4.5).boottime`](../rateofuselist-.boottime.md) | [`rateofuselist.index(0).boottime`](../rateofuselist.index-.boottime.md) | 起動回数 |
| bootminute | [`rateofuselist(Emily/Phase4.5).bootminute`](../rateofuselist-.bootminute.md) | [`rateofuselist.index(0).bootminute`](../rateofuselist.index-.bootminute.md) | 起動時間(分) |
| boottimeweekly | [`rateofuselist(Emily/Phase4.5).boottimeweekly`](../rateofuselist-.boottimeweekly.md) | [`rateofuselist.index(0).boottimeweekly`](../rateofuselist.index-.boottimeweekly.md) | 起動回数（週報版） |
| bootminuteweekly | [`rateofuselist(Emily/Phase4.5).bootminuteweekly`](../rateofuselist-.bootminuteweekly.md) | [`rateofuselist.index(0).bootminuteweekly`](../rateofuselist.index-.bootminuteweekly.md) | 起動時間(分)（週報版） |
| boottimemonthly | [`rateofuselist(Emily/Phase4.5).boottimemonthly`](../rateofuselist-.boottimemonthly.md) | [`rateofuselist.index(0).boottimemonthly`](../rateofuselist.index-.boottimemonthly.md) | 起動回数（月報版） |
| bootminutemonthly | [`rateofuselist(Emily/Phase4.5).bootminutemonthly`](../rateofuselist-.bootminutemonthly.md) | [`rateofuselist.index(0).bootminutemonthly`](../rateofuselist.index-.bootminutemonthly.md) | 起動時間(分)（月報版） |
| percent | [`rateofuselist(Emily/Phase4.5).percent`](../rateofuselist-.percent.md) | [`rateofuselist.index(0).percent`](../rateofuselist.index-.percent.md) | 起動時間割合(パーセント) |
| percentweekly | [`rateofuselist(Emily/Phase4.5).percentweekly`](../rateofuselist-.percentweekly.md) | [`rateofuselist.index(0).percentweekly`](../rateofuselist.index-.percentweekly.md) | 起動時間割合(パーセント)（週報版） |
| percentmonthly | [`rateofuselist(Emily/Phase4.5).percentmonthly`](../rateofuselist-.percentmonthly.md) | [`rateofuselist.index(0).percentmonthly`](../rateofuselist.index-.percentmonthly.md) | 起動時間割合(パーセント)（月報版） |

記録されているゴーストの数は[rateofuselist.count](../rateofuselist.count.md)で取得する。

SSP 2.9.52では週報版と月報版のプロパティが全期間の値を返す不具合がある。
