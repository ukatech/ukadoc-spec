# OnSessionLock

**カテゴリ:** OS state event

Occurs when returning to the lock screen while remaining logged in. On Windows, it also occurs with Fast User Switching.<br />
This event is not a NOTIFY, but note that anything executed will naturally not be visible to the user.

The current state can also be read from [system.session.state](../../propertysystem/property-system/system.session.state.md) in the property system.

**対応:** SSP 2.5.50
