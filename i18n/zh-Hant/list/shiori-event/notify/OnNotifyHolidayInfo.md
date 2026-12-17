# OnNotifyHolidayInfo

**カテゴリ:** Notify 事件

通知今天的國定假日名稱。啟動時緊接在[OnNotifyUserInfo](OnNotifyUserInfo.md)之後傳送。*\[NOTIFY\]*<br />
僅在能從 SSP 語言資料夾中的假日表(holidays.txt，若有符合地區設定的國別表則為 holidays-XX.txt)取得今天的國定假日名稱時傳送；非國定假日或假日表未列出名稱時不會傳送。<br />
「今天」會受到 SSP 的「虛擬變更目前時間」(時光機)影響。

- **Reference0**: 國定假日名稱。(例如元日、Christmas Day。補假則會是「振替休日」或「Christmas Day (substitute day)」等)
- **Reference1**: 日期。(以逗號分隔，例如 2026,01,01)
- **Reference2**: 讀取的假日表國家代碼(ISO 3166；holidays-GB.txt 為 GB)。若為不區分國家的預設表(holidays.txt)則為空。

今天的國定假日名稱與國家代碼也可透過屬性系統的[system.holiday.(鍵)](../../propertysystem/property-system/system.holiday.md)讀取。

**対応:** SSP 2.9.11
