# `\![cancel,whois-get,クエリ]`

**カテゴリ:** 未分類命令

取消進行中的[whois-get](bang-execute-whois-get-query.md)。被取消的查詢，其[OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)的Reference4會設為`artificial`。

- 查詢……與開始取得時指定的查詢相同的字串（忽略前後空白）。

**対応:** SSP 2.9.53
