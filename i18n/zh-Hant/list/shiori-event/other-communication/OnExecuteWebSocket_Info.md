# OnExecuteWebSocket_Info

**カテゴリ:** 其他通訊事件

使用`--info`選項的`websocket`每次初始連線（Upgrade）時，無論成功與否都會觸發一次。自動重新連線時不會觸發。發生[OnExecuteWebSocket_SSLInfo](OnExecuteWebSocket_SSLInfo.md)時，會緊接在其後、[OnExecuteWebSocketOpen](OnExecuteWebSocketOpen.md)或[OnExecuteWebSocketFailure](OnExecuteWebSocketFailure.md)之前通知。事件名稱始終固定，無法透過--async選項變更。

- **Reference0**: 由 Sakura Script 的--async選項指定的事件識別碼。
- **Reference1～**: [與 OnExecuteHTTPInfo 的 Reference1 以後相同](OnExecuteHTTPInfo.md)。但因為通訊以訊息為單位，因此不包含`size_download`、`speed_download`、`content_type`、`content_encoding`。`time_total`是收到 Upgrade 回應之前的時間，成功時的`response_code`通常為`101`。

**対応:** SSP 2.9.47
