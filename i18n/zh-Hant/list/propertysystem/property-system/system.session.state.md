# system.session.state

**カテゴリ:** 屬性系統

登入工作階段的狀態。為下列其中一項。

- active: 一般狀態。
- locked: 已返回鎖定畫面。在 Windows 上快速切換使用者時也會進入此狀態。
- disconnected: 工作階段因遠端桌面等原因中斷連線。若同時發生鎖定，則優先使用此狀態。

狀態切換時會觸發 [OnSessionLock](../../shiori-event/os-state/OnSessionLock.md)、[OnSessionUnlock](../../shiori-event/os-state/OnSessionUnlock.md)、[OnSessionDisconnect](../../shiori-event/os-state/OnSessionDisconnect.md) 或 [OnSessionReconnect](../../shiori-event/os-state/OnSessionReconnect.md)。<br />
反映 SSP 啟動後偵測到的變化。啟動時一律為 active，無法得知啟動前是否已鎖定或中斷連線。

**対応:** SSP
