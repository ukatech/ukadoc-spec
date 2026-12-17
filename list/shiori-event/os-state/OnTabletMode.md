# OnTabletMode

**カテゴリ:** OS状態イベント

OSがタブレット機の操作に最適化された状態に切り替えられた際に発生。<br />
起動直後にNOTIFY(喋れない)で通知され、切り替わった時にGET(喋れる)で通知される。

- **Reference0**: 0/1：1がタブレットモード(OSがタブレット機の操作に最適化された状態)、0がモードOFF

現在の状態は、プロパティシステムの[system.tablet.mode](../../propertysystem/property-system/system.tablet.mode.md)でも読める。

**対応:** SSP 2.5.02
