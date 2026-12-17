# system.session.state

**カテゴリ:** Property system

Login session state. One of the following.

- active: Normal state.
- locked: The session is at the lock screen. On Windows, this also occurs with Fast User Switching.
- disconnected: The session is disconnected, such as through Remote Desktop. This takes precedence if the session is also locked.

[OnSessionLock](../../shiori-event/os-state/OnSessionLock.md), [OnSessionUnlock](../../shiori-event/os-state/OnSessionUnlock.md), [OnSessionDisconnect](../../shiori-event/os-state/OnSessionDisconnect.md), or [OnSessionReconnect](../../shiori-event/os-state/OnSessionReconnect.md) occurs when the state changes.<br />
This reflects changes detected after SSP starts. The state is always active at startup, so it does not detect if the session was already locked or disconnected before startup.

**対応:** SSP
