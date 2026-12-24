# `\![execute,nslookup,パラメータ1,パラメータ2,...]`

**カテゴリ:** Uncategorized command

Looks up the IP address for a hostname or the hostname for an IP address. Supports IPv6.<br />
The parameters are as follows.

- **--host=hostname or IP**: The target to look up. Required.
- **--event=event or identifier**: If a string beginning with On is specified, that event occurs instead of the events described below. If omitted, the events described below occur and the identifier is empty.
- **--type=record type \[2.9.48\]**: Queries DNS for records of the specified type. Supported types are `A`, `AAAA`, `NS`, `CNAME`, `SOA`, `PTR`, `MX`, `TXT`, `SRV`, `SVCB`, `HTTPS`, and `CAA`, case-insensitively. A number such as `65` or `TYPE65` may also be used. Other types, such as `TLSA` and `DNSKEY`, fail. If omitted, the type is `PTR` (reverse lookup) for an IP address or `A` for a hostname.
- **--server=DNS server \[2.9.48\]**: The DNS server to query. Specify an IPv4 address or hostname; IPv6 servers cannot be specified. If omitted, the server configured in Windows is queried.
- **--tcp \[2.9.48\]**: Queries using TCP only. Takes no value.
- **--norecurse \[2.9.48\]**: Does not request a recursive query. Takes no value. Results vary by server.

DNS is queried directly only when at least one of --type, --server, --tcp, or --norecurse is specified. If none are specified, Windows name resolution is used as before (including the hosts file), and only one IP address or hostname is looked up.<br />
When DNS is queried directly, all records found are reported. The format is similar to the dig command, but names do not have a trailing dot (for example, MX is `10 mx.example.com`, CAA is `0 issue "example.net"`, and HTTPS is `1 . alpn="h3,h2"`). If the server does not respond, failure notification takes about 10 seconds.

For the events during and after execution, see [OnNSLookupComplete](../../shiori-event/other-communication/OnNSLookupComplete.md) and [OnNSLookupFailure](../../shiori-event/other-communication/OnNSLookupFailure.md).

**対応:** SSP

## 記述例

```sakurascript
\![execute,nslookup,--host=ssp.shillest.net,--event=nslookupテスト]ばぐとら研究所のホスト名指定でIPを調べる。調べた内容は成功時に通知されるOnNSLookupCompleteのReference3に入っている。
```

```sakurascript
\![execute,nslookup,--host=gmail.com,--type=MX]gmail.comのMXレコードを調べる。Reference3に最初の1つ、Reference4以降にすべてのレコードが入る。
```
