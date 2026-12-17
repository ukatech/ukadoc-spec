# system.monitor.power

**カテゴリ:** Property system

Monitor power state. Either on (lit, including when dimmed) or off (unlit). It is also off when a laptop lid is closed.<br />
[OnDisplayPowerStatus](../../shiori-event/os-state/OnDisplayPowerStatus.md) occurs when the state changes.<br />
This reflects changes detected after SSP starts. The state is always on at startup, so it does not detect if the monitor was already off before startup.

**対応:** SSP
