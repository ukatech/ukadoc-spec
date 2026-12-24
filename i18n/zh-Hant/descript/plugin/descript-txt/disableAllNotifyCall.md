# disableAllNotifyCall,數值

**カテゴリ:** descript.txt

設為 1 時，停止 baseware 自動傳送的所有 PLUGIN Event。適用於只需在必要時呼叫的 plugin，以省去不必要的呼叫。項目名稱不區分大小寫。

- **會停止的項目**: [OnSecondChange](../../../list/plugin-event/plugin-event/OnSecondChange.md)、[OnGhostBoot](../../../list/plugin-event/plugin-event/OnGhostBoot.md)、[OnOtherGhostTalk](../../../list/plugin-event/plugin-event/OnOtherGhostTalk.md)、[installedghostname](../../../list/plugin-event/plugin-event/installedghostname.md)等
- **不會停止的項目**: 從選單執行時的[OnMenuExec](../../../list/plugin-event/plugin-event/OnMenuExec.md)、透過[`\![raiseplugin]`・`\![notifyplugin]`](../../../list/plugin-event/plugin-event/bang-raiseplugin-bang-notifyplugin.md)進行的呼叫、plugin 回傳的腳本中的[選項](../../../list/plugin-event/plugin-event/OnChoiceSelect-Ex-OnAnchorSelect-Ex-q.md)等

!!! note "註"

    在 SSP 2.9.52 以前，值的意義相反：填入 1 不會停止通知，填入 0 則會停止所有通知，包括從選單進行的呼叫等。

**既定値:** 0

**対応:** SSP 2.9.53
