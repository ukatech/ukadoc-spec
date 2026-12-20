# `\![cancel,whois-get,クエリ]`

**カテゴリ:** 未分类命令

取消正在进行的[whois-get](bang-execute-whois-get-query.md)。被取消的请求会使[OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)的Reference4为`artificial`。

- 查询……与开始获取时指定的查询相同的字符串（忽略前后空白）。

**対応:** SSP 2.9.53
