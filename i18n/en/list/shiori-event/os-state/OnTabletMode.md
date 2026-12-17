# OnTabletMode

**カテゴリ:** OS state event

Occurs when the OS switches to or from a state optimized for tablet operation.<br />
Reported by NOTIFY (cannot speak) immediately after startup and by GET (can speak) when the mode changes.

- **Reference0**: 0/1: 1 means tablet mode (the OS is optimized for tablet operation), and 0 means the mode is off.

The current state can also be read from [system.tablet.mode](../../propertysystem/property-system/system.tablet.mode.md) in the property system.

**対応:** SSP 2.5.02
