# OnTabletMode

**カテゴリ:** OS状态事件

OS切换到针对平板设备操作优化的状态时触发。<br />
启动后立即以NOTIFY（无法说话）通知，切换时以GET（可以说话）通知。

- **Reference0**: 0/1：1为平板模式（OS针对平板设备操作优化的状态），0为模式关闭

当前状态也可通过属性系统的[system.tablet.mode](../../propertysystem/property-system/system.tablet.mode.md)读取。

**対応:** SSP 2.5.02
