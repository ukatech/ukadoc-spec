# `\![send,websocket-binary,URL,base64data]`

**カテゴリ:** Uncategorized command

Sends a binary frame to an established WebSocket session. The URL identifies the target session. If the session does not exist, the tag is ignored.

- **URL**: The same string as the URL used to connect.
- **base64data**: Base64-encoded binary data.

**対応:** SSP 2.8.05

## 記述例

```sakurascript
\![send,websocket-binary,ws://example.com/stream,SGVsbG8=]ws://example.com/stream に Base64デコードしたバイナリデータをバイナリフレームとして送信する。
```
