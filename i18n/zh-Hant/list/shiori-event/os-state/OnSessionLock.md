# OnSessionLock

**カテゴリ:** OS 狀態事件

保持登入狀態並返回鎖定畫面時觸發。在 Windows 上快速切換使用者時也會觸發。<br />
此事件不是 NOTIFY，但請注意，無論執行什麼操作，使用者都無法看到。

目前的狀態也可從屬性系統的 [system.session.state](../../propertysystem/property-system/system.session.state.md) 讀取。

**対応:** SSP 2.5.50
