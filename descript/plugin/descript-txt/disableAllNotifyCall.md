# disableAllNotifyCall,数値

**カテゴリ:** descript.txt

1で、ベースウェアが自動で送るPLUGIN Eventを全て止める。必要なときだけ呼ばれればよいプラグインで、無駄な呼び出しを省くために使う。項目名の大文字と小文字は区別しない。

- **止まるもの**: [OnSecondChange](../../../list/plugin-event/plugin-event/OnSecondChange.md)、[OnGhostBoot](../../../list/plugin-event/plugin-event/OnGhostBoot.md)、[OnOtherGhostTalk](../../../list/plugin-event/plugin-event/OnOtherGhostTalk.md)、[installedghostname](../../../list/plugin-event/plugin-event/installedghostname.md)など
- **止まらないもの**: メニューから実行したときの[OnMenuExec](../../../list/plugin-event/plugin-event/OnMenuExec.md)、[`\![raiseplugin]`・`\![notifyplugin]`](../../../list/plugin-event/plugin-event/bang-raiseplugin-bang-notifyplugin.md)による呼び出し、プラグインが返したスクリプトの[選択肢](../../../list/plugin-event/plugin-event/OnChoiceSelect-Ex-OnAnchorSelect-Ex-q.md)など

!!! note "注"

    SSP 2.9.52以前では値の意味が逆で、1を書いても通知は止まらず、0を書くとメニューからの呼び出しなども含めて全て止まる。

**既定値:** 0

**対応:** SSP 2.9.53
