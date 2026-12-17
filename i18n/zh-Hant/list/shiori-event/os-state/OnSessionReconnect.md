# OnSessionReconnect

**カテゴリ:** OS 狀態事件

透過快速使用者切換功能返回執行中的使用者帳戶時觸發。<br />
在 Windows 上會與 OnSessionUnlock 一併通知，且由於強制最小化狀態會解除，也會觸發 OnWindowStateRestore。<br />
請注意，此行為是 Windows 特有的限制，在其他 OS 上不一定會有相同的行為。

目前的狀態也可從屬性系統的 [system.session.state](../../propertysystem/property-system/system.session.state.md) 讀取。

**対応:** SSP 2.5.53
