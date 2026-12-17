# `\![execute,ping,パラメータ1,パラメータ2,...]`

**カテゴリ:** Uncategorized commands

Pings the specified host. Supports IPv6.<br />
The parameters are as follows.

- --host=hostname or IP
- --ttl=TTL (packet lifetime, or how many times it can be routed); default: 255
- --count=number of transmissions; default: 3
- --size=transmission size (--size is disabled when --data is used); default: 32
- --timeout=timeout (ms); default: 5000
- --df=(true|false): true prevents packet fragmentation; false allows it; default: false
- --data=string to embed in the ICMP Echo data field (converted to UTF-8)
- --event=event or identifier; if a string beginning with On is specified, that event occurs instead of the events described below

For the specifications of events during and after execution, see [OnPingProgress](../../shiori-event/other-communication/OnPingProgress.md) and [OnPingComplete](../../shiori-event/other-communication/OnPingComplete.md).

**対応:** SSP

## 記述例

```sakurascript
\![execute,ping,--host=ssp.shillest.net,--event=pingテスト]ばぐとら研究所にデフォルト設定でpingを打つ。
```
