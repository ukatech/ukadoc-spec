# OnExecuteWebSocket_Info

**カテゴリ:** 其他通信事件

每次使用 `--info` 选项首次连接 `websocket`（Upgrade）时，无论成功与否都会触发一次。自动重连时不会触发。当 [OnExecuteWebSocket_SSLInfo](OnExecuteWebSocket_SSLInfo.md) 触发时，本事件紧随其后通知，并在 [OnExecuteWebSocketOpen](OnExecuteWebSocketOpen.md) 或 [OnExecuteWebSocketFailure](OnExecuteWebSocketFailure.md) 之前通知。事件名始终固定，无法通过 --async 选项更改。

- **Reference0**: Sakura Script 的 --async 选项指定的事件标识符。
- **Reference1～**: [与 OnExecuteHTTPInfo 的 Reference1 及之后的项相同](OnExecuteHTTPInfo.md)。但由于通信以消息为单位，不包含 `size_download`、`speed_download`、`content_type` 和 `content_encoding`。`time_total` 是收到 Upgrade 响应所需的时间，成功时的 `response_code` 通常为 `101`。

**対応:** SSP 2.9.47
