# OnNSLookupComplete

**カテゴリ:** その他通信イベント

`\![execute,nslookup]`で成功時に発生。

- **Reference0**: --eventで指定した文字列そのもの
- **Reference1**: --hostで指定した文字列そのもの
- **Reference2**: 正引きでlookup、逆引きでreverse
- **Reference3**: 実行結果。正引きでIP、逆引きでホスト名。--typeなどを指定してDNSに直接問い合わせたとき(\[2.9.48\])は、指定した型の最初のレコードの内容(例: MXなら`10 mx.example.com`)。
- **Reference4以降** \[2.9.48\]: --typeなどを指定してDNSに直接問い合わせたときだけ。見つかったレコード1つにつき1つで、名前・TTL(秒)・型・内容・セクションをバイト値1(`\1`)で区切ったもの。セクションは`answer`・`authority`・`additional`のどれか。指定した型のほかに、CNAMEなど関連するレコードも入ることがある。内容を文字列にできない関連レコードは入らない。

**対応:** SSP
