# OnExecuteRDAP_Info

**カテゴリ:** その他通信イベント

`--info`オプションを付けた`rdap-get`の取得ごとに、結果の成否にかかわらず1回発生する。[OnExecuteRDAP_SSLInfo](OnExecuteRDAP_SSLInfo.md)が発生するときはその直後、[OnExecuteRDAPComplete](OnExecuteRDAPComplete.md)または[OnExecuteRDAPFailure](OnExecuteRDAPFailure.md)の前に通知される。問い合わせ先を決められずに失敗したとき(`paramerror`・`noserver`など)は、取得を試みていないので発生しない。

--async・--syncでOnから始まるIDを指定した場合でも、イベント名は置き換わらず常に本イベントで通知される。

- **Reference0～**: [OnExecuteHTTPInfoと同じ](OnExecuteHTTPInfo.md)。Reference1は、取得URLではなく、[OnExecuteRDAPComplete](OnExecuteRDAPComplete.md)のReference2と同じ(`rdap://クエリ`)。実際に取得したURLは`url_effective`に入る。

**対応:** SSP 2.9.53
