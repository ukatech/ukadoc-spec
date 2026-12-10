# OnExecuteWebSocket_SSLInfo

**カテゴリ:** 其他通信事件

通过 wss:// 连接时，在 SSL/TLS 连接建立后触发。仅在首次连接时触发，且无论 Upgrade 成功与否都会触发。事件名始终固定，无法通过 --async 选项更改。自 \[2.9.47\] 起，Upgrade 成功时也会触发（在此之前，成功时不会触发）。

- **Reference0**: Sakura Script 的 --async 选项指定的事件标识符。
- **Reference1～**: [与 OnExecuteHTTPSSLInfo 的 Reference1 及之后的项相同](OnExecuteHTTPSSLInfo.md)。

**対応:** SSP 2.8.05
