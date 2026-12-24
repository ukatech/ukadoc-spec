# `\![update,更新対象(,オプション,オプション...)]`

**カテゴリ:** Event command

Starts a network update event for the specified target.<br />
ghost, shell, and balloon can be specified; to update multiple targets simultaneously, separate them with "+".<br />
Specifying all as the target is equivalent to `\![updatebymyself]`.<br />
Unlike `\![updatebymyself]`, `\![update,ghost+shell+balloon]` forces an update regardless of SSP's settings.<br />
When updating something other than a ghost, if updates are available, SHIORI events with OnUpdate replaced by OnUpdateOther, such as [OnUpdateOtherReady](../../shiori-event/network-update/OnUpdateOtherReady.md), are sent; after all updates finish, [OnUpdateResult](../../shiori-event/network-update/OnUpdateResult.md) is raised to summarize the results.<br />
The update target cannot be omitted. If options are omitted, a normal update is performed.<br />
Options are supported only by SSP. See [Update options](note-1.md#補足).

**対応:** SSP

## 記述例

```sakurascript
シェルの更新を実行。\![update,shell]
```
