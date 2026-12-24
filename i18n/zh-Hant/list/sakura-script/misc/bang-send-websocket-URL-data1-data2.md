# `\![send,websocket,URL,data1,data2,...]`

**カテゴリ:** 未分類指令

向已連線的 WebSocket 工作階段傳送文字影格。透過 URL 指定目標工作階段。指定兩個以上的 data 時，會以 CRLF 串接後傳送文字。若工作階段不存在（連線前或斷線後），則會忽略此標籤。

- **URL**: 與連線時使用的 URL 相同的字串。
- **data1,data2,...**: 要傳送的 UTF-8 文字。指定兩個以上時會以 CRLF 串接。

**対応:** SSP 2.8.05

## 記述例

```sakurascript
\![send,websocket,ws://example.com/chat,Hello!,World]ws://example.com/chat に "Hello!\r\nWorld" をテキストフレームとして送信する。
```
