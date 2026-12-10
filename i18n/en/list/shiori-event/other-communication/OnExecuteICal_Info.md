# OnExecuteICal_Info

**カテゴリ:** Other communication events

Occurs once for each `ical-get` or `ical-post` retrieval with the `--info` option, regardless of success or failure. When [OnExecuteICal_SSLInfo](OnExecuteICal_SSLInfo.md) occurs, this event is reported immediately afterward, before iCalendar parsing and [OnExecuteICalComplete](OnExecuteICalComplete.md) or [OnExecuteICalFailure](OnExecuteICalFailure.md).

Even if an ID starting with On is specified with --async or --sync, the event name is not replaced, and this event is always reported.

- **Reference0 onward**: [Same as OnExecuteHTTPInfo](OnExecuteHTTPInfo.md)

**対応:** SSP 2.9.47
