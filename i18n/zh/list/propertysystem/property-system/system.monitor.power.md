# system.monitor.power

**カテゴリ:** 属性系统

显示器的电源状态。on（亮起，包括调暗）或off（熄灭）。笔记本电脑合上盖子时也会变为off。<br />
状态切换时会触发[OnDisplayPowerStatus](../../shiori-event/os-state/OnDisplayPowerStatus.md)。<br />
反映SSP启动后检测到的变化。启动时始终为on，无法知晓启动前已熄灭的情况。

**対応:** SSP
