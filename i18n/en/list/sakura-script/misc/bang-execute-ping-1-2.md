# `\![execute,ping,パラメータ1,パラメータ2,...]`

**カテゴリ:** Uncategorized command

Pings the specified host. Supports IPv6.<br />
The parameters are as follows.

- **--host=hostname or IP**: The destination. Required.
- **--ttl=TTL**: Packet time to live (the number of times it can be routed). Defaults to 255.
- **--count=number of transmissions**: 1–100. Defaults to 3.
- **--size=transmission size**: Number of bytes. 1–5000. Defaults to 32. Ignored when `--data=` is specified.
- **--timeout=timeout**: Wait time per request in milliseconds. Maximum 99999. Defaults to 5000.
- **--df=(true|false)**: true prevents packet fragmentation; false allows it. Defaults to false.
- **--data=string**: A string to embed in the ICMP Echo data field (converted to UTF-8). If omitted, SSP supplies data of the size specified by `--size=`.
- **--event=event or identifier**: If a string beginning with On is specified, that event occurs instead of the events described below. If omitted, the events described below occur and the identifier is empty.

For the events during and after execution, see [OnPingProgress](../../shiori-event/other-communication/OnPingProgress.md) and [OnPingComplete](../../shiori-event/other-communication/OnPingComplete.md).

**対応:** SSP

## 記述例

```sakurascript
\![execute,ping,--host=ssp.shillest.net,--event=pingテスト]ばぐとら研究所にデフォルト設定でpingを打つ。
```
