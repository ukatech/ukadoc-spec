# system.holiday.(鍵)

**カテゴリ:** 屬性系統

今天的國定假日資訊。(鍵)可填入的字串如下。

- **name**: 今天的國定假日名稱。非國定假日或假日表未列出名稱時為空。(例如元日、Christmas Day。補假則會是「振替休日」或「Christmas Day (substitute day)」等)
- **country**: 讀取的假日表國家代碼(ISO 3166；holidays-GB.txt 為 GB)。若為不區分國家的預設表(holidays.txt)則為空。

從 SSP 語言資料夾中的假日表(holidays.txt，若有符合地區設定的國別表則為 holidays-XX.txt)取得。只要語言或地區設定未變更，就不會重新讀取假日表(僅修改檔案不會生效)。<br />
「今天」會受到 SSP 的「虛擬變更目前時間」(時光機)影響。<br />
其值與[OnNotifyHolidayInfo](../../shiori-event/notify/OnNotifyHolidayInfo.md)的 Reference0、2 相同。日期(Reference1)可透過[system.year・month・day](system.year.md)讀取。不過該事件只在國定假日傳送，屬性則在非國定假日也可讀取，此時 name 為空。

**対応:** SSP 2.9.51
