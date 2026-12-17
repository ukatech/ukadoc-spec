# system.monitor.power

**カテゴリ:** 屬性系統

螢幕的電源狀態。為 on（亮起，包括亮度降低時）或 off（熄滅）。筆記型電腦闔上螢幕時也會變成 off。<br />
狀態切換時會觸發 [OnDisplayPowerStatus](../../shiori-event/os-state/OnDisplayPowerStatus.md)。<br />
反映 SSP 啟動後偵測到的變化。啟動時一律為 on，無法得知啟動前是否已熄滅。

**対応:** SSP
