# OnExecuteRDAPComplete

**カテゴリ:** その他通信イベント

[`\![execute,rdap-get]`](../../sakura-script/misc/bang-execute-rdap-get-query.md)で正常に取得完了した際に発生。ReferenceはOnExecuteHTTPCompleteと同じ並び。

- **Reference0**: `get`
- **Reference1**: --sync・--asyncオプションで指定した文字列。
- **Reference2**: `rdap://`に続けて、問い合わせたクエリ(前後の空白を除いたもの)。ドメイン名の`example.com`なら`rdap://example.com`。実際に取得したURLではない(実際のURLは--infoの`url_effective`で分かる)。
- **Reference3**: --nofileオプションがある場合、取得したJSONの中身。ただし改行コードはバイト値1に置き換えられている。<br />
  そうでない場合は取得したファイルのフルパス。
- **Reference4**: 取得結果コード。正常に取得できたときは200が入る。失敗したときは[OnExecuteRDAPFailure](OnExecuteRDAPFailure.md)が発生し、そちらのReference4に失敗の理由かステータス番号が入る。
- **Reference5**: Cookieの文字列。
- **Reference6**: 受け取ったすべてのレスポンスヘッダ。改行の代わりにバイト値1で区切られている。

--async・--syncでOnから始まるIDを指定した場合、イベント名は\[指定したID\]になる(失敗は\[指定したID\]Failure)。

**対応:** SSP 2.9.53
