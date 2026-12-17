# system.screensaver.state

**カテゴリ:** プロパティシステム

スクリーンセーバーの状態。running（起動中）またはstopped（起動していない）。<br />
切り替えられた際には[OnScreenSaverStart](../../shiori-event/os-state/OnScreenSaverStart.md)・[OnScreenSaverEnd](../../shiori-event/os-state/OnScreenSaverEnd.md)が発生する。<br />
SSPを起動したあとに検知した変化を反映する。起動した時点では常にstoppedで、起動前から動いていた場合はわからない。

**対応:** SSP
