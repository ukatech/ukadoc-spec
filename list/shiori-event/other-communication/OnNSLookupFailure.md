# OnNSLookupFailure

**カテゴリ:** その他通信イベント

`\![execute,nslookup]`で失敗時に発生。

- **Reference0**: --eventで指定した文字列そのもの
- **Reference1**: --hostで指定した文字列そのもの
- **Reference2**: 正引きでlookup、逆引きでreverse
- **Reference3** \[2.9.48\]: --typeなどを指定してDNSに直接問い合わせたときだけ。失敗の理由で、次のどれか。
  - `nxdomain`: その名前がない
  - `nodata`: 名前はあるが、その型のレコードがない
  - `servfail`: サーバーが失敗を返した
  - `refused`: サーバーが問い合わせを拒否した
  - `timeout`: サーバーが応答しない
  - `empty`: 成功したが結果が空だった(Windows 10でHTTPSを調べたときなど)
  - `invalid`: 名前が正しくない、またはIPに対してPTR以外の型を指定した
  - `unsupported`: 調べられない型を指定した
  - `unreadable`: 指定した型のレコードの内容を文字列にできなかった
  - `badserver`: --serverのサーバーがIPv4のアドレスにならない
  - `failed`: その他の失敗

**対応:** SSP
