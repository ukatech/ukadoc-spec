# `\![cancel,rdap-get,クエリ]`

**カテゴリ:** 未分类命令

取消正在进行的[rdap-get](bang-execute-rdap-get-query.md)。被取消的请求会使[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)的Reference4为`artificial`。

- 查询……与开始获取时指定的查询相同的字符串（忽略前后空白）。

**対応:** SSP 2.9.53
