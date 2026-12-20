# OnExecuteRDAP_SSLInfo

**カテゴリ:** 其他通訊事件

即使取得失敗（HTTP 回應不是 200），由於 SSL/TLS 層級的連線已成功，仍會發出通知。通知的是與查詢對象（RDAP 伺服器）的連線資訊。取得 bootstrap 時不會通知。

即使以 --async・--sync 指定以 On 開頭的 ID，事件名稱也不會被替換，始終以本事件通知。

- **Reference0～**: [與 OnExecuteHTTPSSLInfo 相同](OnExecuteHTTPSSLInfo.md)。Reference1 不是取得的 URL，而是與 [OnExecuteRDAPComplete](OnExecuteRDAPComplete.md) 的 Reference2 相同（`rdap://クエリ`）。

**対応:** SSP 2.9.53
