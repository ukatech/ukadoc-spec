# system.session.state

**カテゴリ:** 属性系统

登录会话的状态。为以下值之一。

- active: 正常状态。
- locked: 已返回锁屏界面。在Windows中，快速用户切换也会进入此状态。
- disconnected: 会话因远程桌面等原因而断开。如果同时发生锁定，则优先使用此状态。

状态切换时会触发[OnSessionLock](../../shiori-event/os-state/OnSessionLock.md)、[OnSessionUnlock](../../shiori-event/os-state/OnSessionUnlock.md)、[OnSessionDisconnect](../../shiori-event/os-state/OnSessionDisconnect.md)和[OnSessionReconnect](../../shiori-event/os-state/OnSessionReconnect.md)。<br />
反映SSP启动后检测到的变化。启动时始终为active，无法知晓启动前已锁定或断开的情况。

**対応:** SSP
