# `\![close,websocket,URL]`

**カテゴリ:** Miscellaneous command

Sends a Close frame according to RFC 6455 and disconnects normally. The connection is closed after waiting for the server's Close frame response. After disconnection, [OnExecuteWebSocketClose](../../shiori-event/other-communication/OnExecuteWebSocketClose.md) (Reference2="1000") is raised.

- **URL**: The same string as the URL used to connect.
- **Status code**: Defaults to 1000 (normal closure). Examples include 1001=going away and 1008=policy violation (RFC 6455 §7.4.1).

**対応:** SSP 2.8.05

## 記述例

```sakurascript
\![close,websocket,ws://example.com/chat]ws://example.com/chat を正常に切断する。
```

```sakurascript
\![close,websocket,ws://example.com/chat,1001]ステータスコード1001 (going away) で切断する。
```
