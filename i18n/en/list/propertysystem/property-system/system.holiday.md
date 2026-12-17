# system.holiday.(key)

**カテゴリ:** Property system

Information about today's holiday. The strings for (key) are as follows.

- **name**: Today's holiday name. Empty if today is not a holiday or the holiday list does not include names. (For example, New Year's Day or Christmas Day. Substitute holidays are named something like "Substitute Holiday" or "Christmas Day (substitute day)".)
- **country**: Country code of the loaded holiday list (ISO 3166; GB for holidays-GB.txt). Empty for the default list (holidays.txt), which is not country-specific.

Taken from the holiday list in SSP's language folder (holidays.txt, or holidays-XX.txt if a country-specific list exists for the regional settings). The holiday list is not reloaded unless the language or regional settings change (simply modifying the file has no effect).<br />
"Today" is affected by SSP's "virtual current time adjustment" (time machine).<br />
The values are the same as Reference0 and Reference2 of [OnNotifyHolidayInfo](../../shiori-event/notify/OnNotifyHolidayInfo.md). The date (Reference1) can be read from [system.year, month, and day](system.year.md). However, the event is sent only on holidays, while the property can also be read on other days, when name is empty.

**対応:** SSP 2.9.51
