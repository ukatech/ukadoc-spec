# OnNotifyInternationalInfo

**カテゴリ:** Notify事件

通知时区、区域设置(语言)名称等国际化相关信息。*\[NOTIFY\]*

- **Reference0**: 与UTC的时间偏差。单位为分钟。负值＝较早　正值＝较晚<br />
  例如，日本标准时间早9小时，因此为-540。
- **Reference1**: 夏令时是否生效。生效=1 未生效=0<br />
  如果通过SSP的「当前时间虚拟更改」(时间机器)调整了时间，则返回调整后的日期时间是否处于夏令时（SSP 2.9.51及以后版本；此前由实际当前时间决定）。
- **Reference2**: [符合ISO3166的双字符国家名称](https://ja.wikipedia.org/wiki/ISO_3166-1)。
- **Reference3**: [符合ISO639的双字符语言名称](https://ja.wikipedia.org/wiki/ISO_639-1%E3%82%B3%E3%83%BC%E3%83%89%E4%B8%80%E8%A6%A7)。

这些信息的当前值也可通过属性系统的[system.os.(键)](../../propertysystem/property-system/system.os.md)中的`timezone.offset`(Reference0)、`dst`(Reference1)、`locale.country`(Reference2)、`locale.language`(Reference3)读取。

**対応:** SSP
