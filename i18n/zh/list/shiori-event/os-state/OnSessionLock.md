# OnSessionLock

**カテゴリ:** OS状态事件

保持登录状态返回锁屏界面时触发。在Windows中，快速用户切换时也会触发。<br />
此事件不是NOTIFY，但请注意，无论执行什么操作，用户都无法看到。

当前状态也可通过属性系统的[system.session.state](../../propertysystem/property-system/system.session.state.md)读取。

**対応:** SSP 2.5.50
