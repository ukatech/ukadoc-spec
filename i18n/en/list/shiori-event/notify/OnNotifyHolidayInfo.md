# OnNotifyHolidayInfo

**カテゴリ:** Notify event

Notifies the ghost of today's holiday name. Sent at startup, immediately after [OnNotifyUserInfo](OnNotifyUserInfo.md). *\[NOTIFY\]*<br />
Sent only when today's holiday name can be obtained from the holiday list in SSP's language folder (holidays.txt, or holidays-XX.txt if a country-specific list exists for the regional settings). It is not sent on non-holidays or when the holiday list does not include names.<br />
"Today" is affected by SSP's "virtual current time adjustment" (time machine).

- **Reference0**: Holiday name. (For example, New Year's Day or Christmas Day. Substitute holidays are named something like "Substitute Holiday" or "Christmas Day (substitute day)".)
- **Reference1**: Date. (Comma-separated, as in 2026,01,01.)
- **Reference2**: Country code of the loaded holiday list (ISO 3166; GB for holidays-GB.txt). Empty for the default list (holidays.txt), which is not country-specific.

Today's holiday name and country code can also be read from [system.holiday.(key)](../../propertysystem/property-system/system.holiday.md) in the property system.

**対応:** SSP 2.9.11
