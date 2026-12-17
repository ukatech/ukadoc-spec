# OnNotifyHolidayInfo

**カテゴリ:** Notify事件

通知今天的节假日名称。启动时，在[OnNotifyUserInfo](OnNotifyUserInfo.md)之后立即发送。*\[NOTIFY\]*<br />
仅当能从SSP语言文件夹中的节假日表(holidays.txt，若有地区设置对应的国家专用表则为holidays-XX.txt)获取今天的节假日名称时才会发送；非节假日或节假日表中未列出名称时不会发送。<br />
「今天」受SSP的「当前时间虚拟更改」(时间机器)影响。

- **Reference0**: 节假日名称。(例如元日、Christmas Day。补假名称可能为「振替休日」或「Christmas Day (substitute day)」)
- **Reference1**: 日期。(以逗号分隔，例如2026,01,01)
- **Reference2**: 读取的节假日表的国家代码(ISO 3166；holidays-GB.txt则为GB)。如果是非国家专用的默认表(holidays.txt)，则为空。

今天的节假日名称和国家代码也可通过属性系统的[system.holiday.(键)](../../propertysystem/property-system/system.holiday.md)读取。

**対応:** SSP 2.9.11
