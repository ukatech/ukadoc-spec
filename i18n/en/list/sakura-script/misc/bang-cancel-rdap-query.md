# `\![cancel,rdap-get,クエリ]`

**カテゴリ:** Uncategorized commands

Cancels an in-progress [rdap-get](bang-execute-rdap-get-query.md) request. For a canceled request, Reference4 of [OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md) is `artificial`.

- Query: The same string specified when starting the retrieval (leading and trailing whitespace is ignored).

**対応:** SSP 2.9.53
