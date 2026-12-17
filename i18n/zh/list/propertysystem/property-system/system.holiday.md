# system.holiday.(键)

**カテゴリ:** 属性系统

今天的节假日信息。(键)中填写的字符串如下。

- **name**: 今天的节假日名称。如果今天不是节假日，或节假日表中未列出名称，则为空。(例如元日、Christmas Day。补假名称可能为「振替休日」或「Christmas Day (substitute day)」)
- **country**: 读取的节假日表的国家代码(ISO 3166；holidays-GB.txt则为GB)。如果是非国家专用的默认表(holidays.txt)，则为空。

从SSP语言文件夹中的节假日表(holidays.txt，若有地区设置对应的国家专用表则为holidays-XX.txt)获取。只要语言和地区设置不变，就不会重新读取节假日表(仅修改文件不会生效)。<br />
「今天」受SSP的「当前时间虚拟更改」(时间机器)影响。<br />
其值与[OnNotifyHolidayInfo](../../shiori-event/notify/OnNotifyHolidayInfo.md)的Reference0和Reference2相同。日期(Reference1)可通过[system.year・month・day](system.year.md)读取。但该事件仅在节假日发送，而属性在非节假日也可读取，此时name为空。

**対応:** SSP 2.9.51
