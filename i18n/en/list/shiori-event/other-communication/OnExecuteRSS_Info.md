# OnExecuteRSS_Info

**カテゴリ:** Other communication events

Occurs once for each `rss-get` or `rss-post` retrieval with the `--info` option, regardless of success or failure. When [OnExecuteRSS_SSLInfo](OnExecuteRSS_SSLInfo.md) occurs, this event is reported immediately afterward, before RSS parsing and [OnExecuteRSSComplete](OnExecuteRSSComplete.md) or [OnExecuteRSSFailure](OnExecuteRSSFailure.md).

Even if an ID starting with On is specified with --async or --sync, the event name is not replaced, and this event is always reported.

- **Reference0 onward**: [Same as OnExecuteHTTPInfo](OnExecuteHTTPInfo.md)

**対応:** SSP 2.9.47
