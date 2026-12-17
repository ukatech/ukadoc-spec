# system.screensaver.state

**カテゴリ:** Property system

Screen saver state. Either running or stopped.<br />
[OnScreenSaverStart](../../shiori-event/os-state/OnScreenSaverStart.md) or [OnScreenSaverEnd](../../shiori-event/os-state/OnScreenSaverEnd.md) occurs when the state changes.<br />
This reflects changes detected after SSP starts. The state is always stopped at startup, so it does not detect if the screen saver was already running before startup.

**対応:** SSP
