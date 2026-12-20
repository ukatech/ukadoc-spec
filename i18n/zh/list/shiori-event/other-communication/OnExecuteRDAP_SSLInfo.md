# OnExecuteRDAP_SSLInfo

**カテゴリ:** 其他通信事件

即使获取失败（HTTP 响应不是 200），由于 SSL/TLS 层面的连接成功，也会发出通知。通知的是与查询目标（RDAP 服务器）的连接信息。获取 bootstrap 时不会发出通知。

即使通过 --async、--sync 指定了以 On 开头的 ID，事件名也不会被替换，始终通过本事件通知。

- **Reference0～**: [与 OnExecuteHTTPSSLInfo 相同](OnExecuteHTTPSSLInfo.md)。Reference1 不是获取 URL，而是与 [OnExecuteRDAPComplete](OnExecuteRDAPComplete.md) 的 Reference2 相同（`rdap://クエリ`）。

**対応:** SSP 2.9.53
