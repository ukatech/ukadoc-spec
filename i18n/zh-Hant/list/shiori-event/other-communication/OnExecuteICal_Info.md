# OnExecuteICal_Info

**カテゴリ:** 其他通訊事件

每次使用 `--info` 選項執行 `ical-get`・`ical-post` 取得時，無論成功或失敗都會發生一次。發生 [OnExecuteICal_SSLInfo](OnExecuteICal_SSLInfo.md) 時，會緊接其後、在解析 iCalendar 及 [OnExecuteICalComplete](OnExecuteICalComplete.md) 或 [OnExecuteICalFailure](OnExecuteICalFailure.md) 之前通知。

即使以 --async・--sync 指定以 On 開頭的 ID，事件名稱也不會被替換，始終以此事件通知。

- **Reference0～**: [與 OnExecuteHTTPInfo 相同](OnExecuteHTTPInfo.md)

**対応:** SSP 2.9.47
