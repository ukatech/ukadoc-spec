# OnExecuteWebSocket_SSLInfo

**カテゴリ:** 其他通訊事件

透過 wss:// 連線時，於 SSL/TLS 連線建立後觸發。僅在初始連線時觸發，無論 Upgrade 成功與否都會觸發。事件名稱始終固定，無法透過--async選項變更。自 \[2.9.47\] 起，Upgrade 成功時也會觸發（在此之前，成功時不會觸發）。

- **Reference0**: 由 Sakura Script 的--async選項指定的事件識別碼。
- **Reference1～**: [與 OnExecuteHTTPSSLInfo 的 Reference1 以後相同](OnExecuteHTTPSSLInfo.md)。

**対応:** SSP 2.8.05
