# `\![execute,ping,パラメータ1,パラメータ2,...]`

**カテゴリ:** 未分类命令

对指定主机执行 ping。支持 IPv6。<br />
参数如下。

- **--host=主机名或 IP**: 目标地址。不可省略。
- **--ttl=TTL**: 数据包生存时间（可路由的次数）。省略时为 255。
- **--count=发送次数**: 1～100。省略时为 3。
- **--size=发送大小**: 字节数。1～5000。省略时为 32。指定`--data=`时忽略此项。
- **--timeout=超时时间**: 每次的等待时间（毫秒）。最大为 99999。省略时为 5000。
- **--df=(true|false)**: true 表示数据包不可分片，false 表示可分片。省略时为 false。
- **--data=字符串**: 嵌入 ICMP Echo 数据字段的字符串（转换为 UTF-8）。省略时，SSP 会准备大小为`--size=`的数据。
- **--event=事件或标识符**: 指定以 On 开头的字符串时，触发该事件（而非下述事件）。省略时触发下述事件，标识符为空。

运行期间及运行后的事件规格请参阅 [OnPingProgress](../../shiori-event/other-communication/OnPingProgress.md) 和 [OnPingComplete](../../shiori-event/other-communication/OnPingComplete.md)。

**対応:** SSP

## 記述例

```sakurascript
\![execute,ping,--host=ssp.shillest.net,--event=pingテスト]ばぐとら研究所にデフォルト設定でpingを打つ。
```
