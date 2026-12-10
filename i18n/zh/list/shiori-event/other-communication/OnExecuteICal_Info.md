# OnExecuteICal_Info

**カテゴリ:** 其他通信事件

每次使用`--info`选项执行`ical-get`或`ical-post`获取数据时，无论成功还是失败，都会触发一次。如果触发[OnExecuteICal_SSLInfo](OnExecuteICal_SSLInfo.md)，则紧接其后、在解析iCalendar以及触发[OnExecuteICalComplete](OnExecuteICalComplete.md)或[OnExecuteICalFailure](OnExecuteICalFailure.md)之前通知。

即使通过--async或--sync指定以On开头的ID，也不会替换事件名，始终通过本事件通知。

- **Reference0～**: [与OnExecuteHTTPInfo相同](OnExecuteHTTPInfo.md)

**対応:** SSP 2.9.47
