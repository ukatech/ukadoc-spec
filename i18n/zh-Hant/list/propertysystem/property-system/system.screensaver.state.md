# system.screensaver.state

**カテゴリ:** 屬性系統

螢幕保護程式的狀態。為 running（執行中）或 stopped（未執行）。<br />
狀態切換時會觸發 [OnScreenSaverStart](../../shiori-event/os-state/OnScreenSaverStart.md) 或 [OnScreenSaverEnd](../../shiori-event/os-state/OnScreenSaverEnd.md)。<br />
反映 SSP 啟動後偵測到的變化。啟動時一律為 stopped，無法得知啟動前是否已在執行。

**対応:** SSP
