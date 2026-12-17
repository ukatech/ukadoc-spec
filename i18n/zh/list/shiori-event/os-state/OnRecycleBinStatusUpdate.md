# OnRecycleBinStatusUpdate

**カテゴリ:** OS状态事件

文件被放入回收站或在资源管理器中清空回收站时触发，并通知所有运行中的ghost。<br />
此外，ghost启动时也会通过*\[NOTIFY\]*通知。

- **Reference0**: 当前回收站中的文件数量
- **Reference1**: 当前回收站中的文件大小，单位为字节
- **Reference2**: 当前回收站中的文件数量与上次的差值
- **Reference3**: 当前回收站中的文件大小与上次的差值，单位为字节
- **Reference4**: 始终为1（为兼容OnRecycleBinEmpty而设的占位值）
- **Reference5**: 始终为空（为兼容OnRecycleBinEmpty而设的占位值）

当前数量和大小也可通过属性系统的[system.recyclebin.(键)](../../propertysystem/property-system/system.recyclebin.md)读取。

**対応:** SSP 2.6.04/Ref4为2.6.35
