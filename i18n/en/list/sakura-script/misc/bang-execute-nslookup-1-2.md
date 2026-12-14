# `\![execute,nslookup,パラメータ1,パラメータ2,...]`

**カテゴリ:** Uncategorized command

Looks up the IP address for a host name, or the host name for an IP address. Supports IPv6.<br />
The parameters are as follows.

- --host=host name or IP address
- --event=event or identifier: If a string starting with On is specified, that event occurs instead of the events described below
- --type=record type \[2.9.48\]: Queries DNS for records of the specified type. Supported types are `A`, `AAAA`, `NS`, `CNAME`, `SOA`, `PTR`, `MX`, `TXT`, `SRV`, `SVCB`, `HTTPS`, and `CAA`, case-insensitively. A number such as `65` or `TYPE65` can also be used. Other types, such as `TLSA` and `DNSKEY`, fail. If omitted, the type is `PTR` for an IP address (reverse lookup) or `A` for a host name.
- --server=DNS server \[2.9.48\]: The DNS server to query. Must be an IPv4 address or host name; IPv6 servers cannot be specified. If omitted, queries the server configured in Windows.
- --tcp \[2.9.48\]: Queries using TCP only. Takes no value.
- --norecurse \[2.9.48\]: Does not request recursive queries. Takes no value. Results vary by server.

DNS is queried directly only when at least one of --type, --server, --tcp, or --norecurse is specified. If none is specified, Windows name resolution (which also uses the hosts file, etc.) is used as before to look up a single IP address or host name.<br />
When DNS is queried directly, all records found are returned. The format is similar to the dig command, but without a trailing dot on names (e.g., `10 mx.example.com` for MX, `0 issue "example.net"` for CAA, and `1 . alpn="h3,h2"` for HTTPS). If the queried server does not respond, failure is reported after about 10 seconds.

For specifications of events during and after execution, see [OnNSLookupComplete](../../shiori-event/other-communication/OnNSLookupComplete.md) and [OnNSLookupFailure](../../shiori-event/other-communication/OnNSLookupFailure.md).

**対応:** SSP

## 記述例

```sakurascript
\![execute,nslookup,--host=ssp.shillest.net,--event=nslookupテスト]ばぐとら研究所のホスト名指定でIPを調べる。調べた内容は成功時に通知されるOnNSLookupCompleteのReference3に入っている。
```

```sakurascript
\![execute,nslookup,--host=gmail.com,--type=MX]gmail.comのMXレコードを調べる。Reference3に最初の1つ、Reference4以降にすべてのレコードが入る。
```
