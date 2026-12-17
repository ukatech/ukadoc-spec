# OnTabletMode

**カテゴリ:** OS 狀態事件

OS 切換至針對平板裝置操作最佳化的狀態時觸發。<br />
啟動後立即以 NOTIFY（無法發話）通知，切換時則以 GET（可以發話）通知。

- **Reference0**: 0/1：1 表示平板模式（OS 針對平板裝置操作最佳化的狀態），0 表示模式關閉

目前狀態也可從屬性系統的 [system.tablet.mode](../../propertysystem/property-system/system.tablet.mode.md) 讀取。

**対応:** SSP 2.5.02
