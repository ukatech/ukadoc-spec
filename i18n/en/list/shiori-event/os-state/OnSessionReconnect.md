# OnSessionReconnect

**カテゴリ:** OS state event

Occurs when returning to the running user account with Fast User Switching.<br />
On Windows, it is sent together with OnSessionUnlock, and OnWindowStateRestore also occurs because the forced minimization is reversed.<br />
This behavior is a Windows-specific constraint and may not be the same on other operating systems.

The current state can also be read from [system.session.state](../../propertysystem/property-system/system.session.state.md) in the property system.

**対応:** SSP 2.5.53
