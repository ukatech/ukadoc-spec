# `\![execute,nslookup,パラメータ1,パラメータ2,...]`

**カテゴリ:** 未分類コマンド

ホスト名を指定するとIP、IPを指定するとホスト名を調べる。IPv6対応。<br />
パラメータは以下の通り。

- **--host=ホスト名またはIP**: 調べる対象。省略できない。
- **--event=イベントまたは識別子**: Onではじまる文字列を指定すると(後述のイベントの替わりに)そのイベントが起きる。省略時は後述のイベントが起き、識別子は空になる。
- **--type=レコードの型 \[2.9.48\]**: DNSに問い合わせて、指定した型のレコードを調べる。指定できるのは`A`・`AAAA`・`NS`・`CNAME`・`SOA`・`PTR`・`MX`・`TXT`・`SRV`・`SVCB`・`HTTPS`・`CAA`で、大文字小文字は区別しない。番号(`65`や`TYPE65`)でもよい。それ以外の型(`TLSA`や`DNSKEY`など)は失敗する。省略したときは、IPを指定すれば`PTR`(逆引き)、ホスト名を指定すれば`A`になる。
- **--server=DNSサーバー \[2.9.48\]**: 問い合わせるDNSサーバー。IPv4のアドレスかホスト名で、IPv6のサーバーは指定できない。省略するとWindowsに設定されたサーバーに問い合わせる。
- **--tcp \[2.9.48\]**: TCPだけで問い合わせる。値はない。
- **--norecurse \[2.9.48\]**: 再帰的な問い合わせを求めない。値はない。結果はサーバーによって変わる。

--type・--server・--tcp・--norecurseのどれかを指定したときだけ、DNSに直接問い合わせる。どれも指定しなければ、これまでどおりWindowsの名前解決(hostsファイルなども使う)で、IPかホスト名を1つだけ調べる。<br />
DNSに直接問い合わせたときは、見つかったレコードがすべて通知される。書き方はdigコマンドに近いが、名前の末尾のドットは付かない(例: MXは`10 mx.example.com`、CAAは`0 issue "example.net"`、HTTPSは`1 . alpn="h3,h2"`)。応答しないサーバーに問い合わせると、失敗の通知まで10秒ほどかかる。

動作中・動作後のイベントに関する仕様は[OnNSLookupComplete](../../shiori-event/other-communication/OnNSLookupComplete.md)・[OnNSLookupFailure](../../shiori-event/other-communication/OnNSLookupFailure.md)を参照。

**対応:** SSP

## 記述例

```sakurascript
\![execute,nslookup,--host=ssp.shillest.net,--event=nslookupテスト]ばぐとら研究所のホスト名指定でIPを調べる。調べた内容は成功時に通知されるOnNSLookupCompleteのReference3に入っている。
```

```sakurascript
\![execute,nslookup,--host=gmail.com,--type=MX]gmail.comのMXレコードを調べる。Reference3に最初の1つ、Reference4以降にすべてのレコードが入る。
```
