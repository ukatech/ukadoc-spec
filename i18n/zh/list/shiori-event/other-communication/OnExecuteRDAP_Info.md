# OnExecuteRDAP_Info

**カテゴリ:** 其他通信事件

每次使用`--info`选项执行`rdap-get`获取时，无论结果成功还是失败，都会发生一次。如果发生[OnExecuteRDAP_SSLInfo](OnExecuteRDAP_SSLInfo.md)，则在其后立即通知，并在[OnExecuteRDAPComplete](OnExecuteRDAPComplete.md)或[OnExecuteRDAPFailure](OnExecuteRDAPFailure.md)之前通知。因无法确定查询目标而失败时（如`paramerror`、`noserver`），由于未尝试获取，因此不会发生。

即使通过--async或--sync指定以On开头的ID，事件名也不会被替换，始终以本事件通知。

- **Reference0～**: [与OnExecuteHTTPInfo相同](OnExecuteHTTPInfo.md)。Reference1不是获取URL，而是与[OnExecuteRDAPComplete](OnExecuteRDAPComplete.md)的Reference2相同（`rdap://クエリ`）。实际获取的URL保存在`url_effective`中。

**対応:** SSP 2.9.53
