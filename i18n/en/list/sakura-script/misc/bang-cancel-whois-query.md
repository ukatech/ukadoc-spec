# `\![cancel,whois-get,クエリ]`

**カテゴリ:** Uncategorized commands

Cancels an in-progress [whois-get](bang-execute-whois-get-query.md) request. For a canceled request, Reference4 of [OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md) is `artificial`.

- Query: The same string specified when starting the retrieval (leading and trailing whitespace is ignored).

**対応:** SSP 2.9.53
