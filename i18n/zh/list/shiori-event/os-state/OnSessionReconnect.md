# OnSessionReconnect

**カテゴリ:** OS状态事件

通过快速用户切换返回正在运行的用户账户时触发。<br />
在Windows上会与OnSessionUnlock一起通知，且由于强制最小化被解除，也会触发OnWindowStateRestore。<br />
请注意，此行为是Windows特有的限制，在其他OS上不一定会有相同行为。

当前状态也可通过属性系统的[system.session.state](../../propertysystem/property-system/system.session.state.md)读取。

**対応:** SSP 2.5.53
