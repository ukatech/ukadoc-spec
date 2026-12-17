# system.session.state

**カテゴリ:** プロパティシステム

ログインセッションの状態。次のいずれか。

- active: 通常の状態。
- locked: ロック画面に戻っている。Windowsの場合は簡易ユーザー切り替えでもなる。
- disconnected: リモートデスクトップなどで、セッションが切断されている。ロックも同時に起きている場合は、こちらを優先する。

切り替えられた際には[OnSessionLock](../../shiori-event/os-state/OnSessionLock.md)・[OnSessionUnlock](../../shiori-event/os-state/OnSessionUnlock.md)・[OnSessionDisconnect](../../shiori-event/os-state/OnSessionDisconnect.md)・[OnSessionReconnect](../../shiori-event/os-state/OnSessionReconnect.md)が発生する。<br />
SSPを起動したあとに検知した変化を反映する。起動した時点では常にactiveで、起動前からロックや切断をしていた場合はわからない。

**対応:** SSP
