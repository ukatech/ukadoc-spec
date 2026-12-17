# OnSessionDisconnect

**カテゴリ:** OS state event

Occurs when switching to another user account with Fast User Switching.<br />
On Windows, it is sent together with OnSessionLock, and OnWindowStateMinimize also occurs because the window is forcibly minimized.<br />
This behavior is a Windows-specific constraint and may not be the same on other operating systems.

The current state can also be read from [system.session.state](../../propertysystem/property-system/system.session.state.md) in the property system.

**対応:** SSP 2.5.53
