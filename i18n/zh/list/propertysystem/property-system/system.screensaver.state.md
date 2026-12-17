# system.screensaver.state

**カテゴリ:** 属性系统

屏幕保护程序的状态。running（运行中）或stopped（未运行）。<br />
状态切换时会触发[OnScreenSaverStart](../../shiori-event/os-state/OnScreenSaverStart.md)和[OnScreenSaverEnd](../../shiori-event/os-state/OnScreenSaverEnd.md)。<br />
反映SSP启动后检测到的变化。启动时始终为stopped，无法知晓启动前已运行的情况。

**対応:** SSP
