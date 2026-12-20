# OnExecuteRDAP_Info

**カテゴリ:** Other communication events

Occurs once for each `rdap-get` retrieval with the `--info` option, regardless of whether it succeeds or fails. When [OnExecuteRDAP_SSLInfo](OnExecuteRDAP_SSLInfo.md) occurs, this event is sent immediately afterward, before [OnExecuteRDAPComplete](OnExecuteRDAPComplete.md) or [OnExecuteRDAPFailure](OnExecuteRDAPFailure.md). It does not occur when the operation fails because the query destination could not be determined (such as with `paramerror` or `noserver`), since no retrieval was attempted.

Even if an ID beginning with On is specified with --async or --sync, the event name is not replaced; this event is always sent under its own name.

- **Reference0 and onward**: [Same as OnExecuteHTTPInfo](OnExecuteHTTPInfo.md). Reference1 is not the retrieval URL but the same as Reference2 of [OnExecuteRDAPComplete](OnExecuteRDAPComplete.md) (`rdap://クエリ`). The URL actually retrieved is in `url_effective`.

**対応:** SSP 2.9.53
