# OnExecuteWebSocket_Info

**カテゴリ:** その他通信イベント

`--info`オプションを付けた`websocket`の初回接続(Upgrade)ごとに、成否にかかわらず1回発生する。自動再接続では発生しない。[OnExecuteWebSocket_SSLInfo](OnExecuteWebSocket_SSLInfo.md)が発生するときはその直後、[OnExecuteWebSocketOpen](OnExecuteWebSocketOpen.md)または[OnExecuteWebSocketFailure](OnExecuteWebSocketFailure.md)の前に通知される。イベント名は常に固定で、--asyncオプションによる変更はできない。

- **Reference0**: Sakura Scriptの--asyncオプションで指定されたイベント識別子。
- **Reference1～**: [OnExecuteHTTPInfoのReference1以降と同じ](OnExecuteHTTPInfo.md)。ただし、メッセージ単位の通信になるため`size_download`、`speed_download`、`content_type`、`content_encoding`は含まれない。`time_total`はUpgradeの応答を受け取るまでの時間で、成功したときの`response_code`は通常`101`である。

**対応:** SSP 2.9.47
