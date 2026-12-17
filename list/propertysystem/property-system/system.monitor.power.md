# system.monitor.power

**カテゴリ:** プロパティシステム

モニタの電源状態。on（点灯中。減光中を含む）またはoff（消灯中）。ノート型で蓋を閉じた場合もoffになる。<br />
切り替えられた際には[OnDisplayPowerStatus](../../shiori-event/os-state/OnDisplayPowerStatus.md)が発生する。<br />
SSPを起動したあとに検知した変化を反映する。起動した時点では常にonで、起動前から消灯していた場合はわからない。

**対応:** SSP
