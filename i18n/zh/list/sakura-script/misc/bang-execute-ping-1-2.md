# `\![execute,ping,パラメータ1,パラメータ2,...]`

**カテゴリ:** 未分类命令

对指定主机执行 ping。支持 IPv6。<br />
参数如下。

- --host=主机名或IP
- --ttl=TTL……数据包生存期（可路由的次数），默认为255
- --count=发送次数……默认为3
- --size=发送大小……（--data有效时--size无效），默认为32
- --timeout=超时时间（ms）……默认为5000
- --df=(true|false)……true表示数据包不可分片，false表示可分片，默认为false
- --data=字符串……嵌入ICMP Echo数据字段的字符串（会转换为UTF-8）
- --event=事件或标识符……指定以On开头的字符串时，会触发该事件（而不是下述事件）

运行中及运行后的事件规格请参阅[OnPingProgress](../../shiori-event/other-communication/OnPingProgress.md)和[OnPingComplete](../../shiori-event/other-communication/OnPingComplete.md)。

**対応:** SSP

## 記述例

```sakurascript
\![execute,ping,--host=ssp.shillest.net,--event=pingテスト]ばぐとら研究所にデフォルト設定でpingを打つ。
```
