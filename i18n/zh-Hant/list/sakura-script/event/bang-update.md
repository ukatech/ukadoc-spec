# `\![update,更新対象(,オプション,オプション...)]`

**カテゴリ:** 事件指令

啟動更新對象的 network update 事件。<br />
可指定 ghost、shell、balloon，同時更新時可用「+」分隔各個對象。<br />
更新對象設為 all 時，等同於 `\![updatebymyself]`。<br />
指定 `\![update,ghost+shell+balloon]` 時，與 `\![updatebymyself]` 不同，無論 SSP 本體設定為何，都會強制執行更新。<br />
更新 ghost 以外的對象時，若有更新，會通知如 SHIORI 事件 [OnUpdateOtherReady](../../shiori-event/network-update/OnUpdateOtherReady.md) 等將 OnUpdate 改為 OnUpdateOther 的事件群組，所有更新結束後，會觸發 [OnUpdateResult](../../shiori-event/network-update/OnUpdateResult.md) 彙總結果。<br />
更新對象不可省略。省略選項時，會執行一般更新。<br />
只有 SSP 支援指定選項。請參閱[指定更新選項](note-1.md#補足)。

**対応:** SSP

## 記述例

```sakurascript
シェルの更新を実行。\![update,shell]
```
