# disableAllNotifyCall,Number

**カテゴリ:** descript.txt

Set to 1 to stop all PLUGIN Events automatically sent by the baseware. Use this to avoid unnecessary calls to plugins that only need to be called when needed. The key name is case-insensitive.

- **Stopped**: [OnSecondChange](../../../list/plugin-event/plugin-event/OnSecondChange.md), [OnGhostBoot](../../../list/plugin-event/plugin-event/OnGhostBoot.md), [OnOtherGhostTalk](../../../list/plugin-event/plugin-event/OnOtherGhostTalk.md), [installedghostname](../../../list/plugin-event/plugin-event/installedghostname.md), and others
- **Not stopped**: [OnMenuExec](../../../list/plugin-event/plugin-event/OnMenuExec.md) when run from the menu, calls via [`\![raiseplugin]` and `\![notifyplugin]`](../../../list/plugin-event/plugin-event/bang-raiseplugin-bang-notifyplugin.md), [choices](../../../list/plugin-event/plugin-event/OnChoiceSelect-Ex-OnAnchorSelect-Ex-q.md) in scripts returned by the plugin, and others

!!! note "Note"

    In SSP 2.9.52 and earlier, the values have the opposite meaning: setting 1 does not stop notifications, while setting 0 stops all calls, including those from the menu.

**既定値:** 0

**対応:** SSP 2.9.53
