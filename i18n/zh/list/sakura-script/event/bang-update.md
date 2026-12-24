# `\![update,更新対象(,オプション,オプション...)]`

**カテゴリ:** 事件命令

启动更新对象的 network update 事件。<br />
可指定 ghost、shell、balloon，同时更新时可用「+」分隔各对象。<br />
更新对象设为 all 时，与 `\![updatebymyself]` 等效。<br />
指定 `\![update,ghost+shell+balloon]` 时，与 `\![updatebymyself]` 不同，无论 SSP 本体如何设置都会强制执行更新。<br />
更新 ghost 以外的对象时，如果有更新，会通知 [OnUpdateOtherReady](../../shiori-event/network-update/OnUpdateOtherReady.md) 等将 OnUpdate 替换为 OnUpdateOther 的 SHIORI 事件；全部更新结束后，会触发 [OnUpdateResult](../../shiori-event/network-update/OnUpdateResult.md) 汇总结果。<br />
更新对象不可省略。省略选项时，执行普通更新。<br />
只有 SSP 支持指定选项。参见[指定更新选项](note-1.md#補足)。

**対応:** SSP

## 記述例

```sakurascript
シェルの更新を実行。\![update,shell]
```
