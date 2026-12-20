# OnExecuteRDAP_SSLInfo

**カテゴリ:** Other communication events

This event is reported even if retrieval fails (the HTTP response is not 200), because the connection succeeded at the SSL/TLS level. It reports the connection to the query destination (RDAP server). It is not reported when retrieving bootstrap data.

Even if an ID starting with On is specified with --async or --sync, the event name is not replaced; this event is always reported.

- **Reference0～**: [Same as OnExecuteHTTPSSLInfo](OnExecuteHTTPSSLInfo.md). Reference1 is the same as Reference2 of [OnExecuteRDAPComplete](OnExecuteRDAPComplete.md) (`rdap://クエリ`), not the retrieval URL.

**対応:** SSP 2.9.53
