# OnSessionLock

**カテゴリ:** OS状態イベント

ログイン状態のままロック画面に戻った際に発生。Windowsの場合は簡易ユーザー切り替えでも発生する。<br />
本イベントはNOTIFYではないが、当然何を実行してもユーザーには見えないので注意。

現在の状態は、プロパティシステムの[system.session.state](../../propertysystem/property-system/system.session.state.md)でも読める。

**対応:** SSP 2.5.50
