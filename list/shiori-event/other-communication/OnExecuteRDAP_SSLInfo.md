# OnExecuteRDAP_SSLInfo

**カテゴリ:** その他通信イベント

取得失敗(HTTPレスポンスが200以外)でも、SSL/TLSレベルでは接続に成功しているので通知される。通知されるのは、問い合わせ先(RDAPサーバー)への接続のもの。bootstrapの取得では通知されない。

--async・--syncでOnから始まるIDを指定した場合でも、イベント名は置き換わらず常に本イベントで通知される。

- **Reference0～**: [OnExecuteHTTPSSLInfoと同じ](OnExecuteHTTPSSLInfo.md)。Reference1は、取得URLではなく、[OnExecuteRDAPComplete](OnExecuteRDAPComplete.md)のReference2と同じ(`rdap://クエリ`)。

**対応:** SSP 2.9.53
