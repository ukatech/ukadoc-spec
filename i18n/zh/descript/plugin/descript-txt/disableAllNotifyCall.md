# disableAllNotifyCall,数值

**カテゴリ:** descript.txt

设为 1 时，停止 baseware 自动发送的所有 PLUGIN Event。用于只需在必要时调用的 plugin，以避免不必要的调用。项目名称不区分大小写。

- **停止的内容**: [OnSecondChange](../../../list/plugin-event/plugin-event/OnSecondChange.md)、[OnGhostBoot](../../../list/plugin-event/plugin-event/OnGhostBoot.md)、[OnOtherGhostTalk](../../../list/plugin-event/plugin-event/OnOtherGhostTalk.md)、[installedghostname](../../../list/plugin-event/plugin-event/installedghostname.md)等
- **不停止的内容**: 从菜单执行时的 [OnMenuExec](../../../list/plugin-event/plugin-event/OnMenuExec.md)、通过[ `\![raiseplugin]` 和 `\![notifyplugin]` ](../../../list/plugin-event/plugin-event/bang-raiseplugin-bang-notifyplugin.md)进行的调用、plugin 返回的脚本中的[选项](../../../list/plugin-event/plugin-event/OnChoiceSelect-Ex-OnAnchorSelect-Ex-q.md)等

!!! note "注"

    在 SSP 2.9.52 及以前的版本中，值的含义相反：即使填写 1 也不会停止通知，填写 0 则会停止所有调用，包括从菜单发起的调用等。

**既定値:** 0

**対応:** SSP 2.9.53
