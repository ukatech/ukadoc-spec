# OnExecuteWebSocket_Info

**カテゴリ:** Other communication events

Occurs once for each initial connection (Upgrade) of a `websocket` with the `--info` option, regardless of success or failure. It does not occur on automatic reconnection. When [OnExecuteWebSocket_SSLInfo](OnExecuteWebSocket_SSLInfo.md) occurs, this event is sent immediately after it, before [OnExecuteWebSocketOpen](OnExecuteWebSocketOpen.md) or [OnExecuteWebSocketFailure](OnExecuteWebSocketFailure.md). The event name is always fixed and cannot be changed by the --async option.

- **Reference0**: The event identifier specified by the --async option in Sakura Script.
- **Reference1～**: [Same as Reference1 onward in OnExecuteHTTPInfo](OnExecuteHTTPInfo.md). However, `size_download`, `speed_download`, `content_type`, and `content_encoding` are not included because communication is message-based. `time_total` is the time until the Upgrade response is received, and `response_code` is normally `101` on success.

**対応:** SSP 2.9.47
