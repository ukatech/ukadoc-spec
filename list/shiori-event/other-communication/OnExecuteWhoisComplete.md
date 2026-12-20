# OnExecuteWhoisComplete

**カテゴリ:** その他通信イベント

[`\![execute,whois-get]`](../../sakura-script/misc/bang-execute-whois-get-query.md)で正常に問い合わせが完了した際に発生。ReferenceはOnExecuteHTTPCompleteと同じ並びで、whoisにないものは空になる。

- **Reference0**: `get`
- **Reference1**: --sync・--asyncオプションで指定した文字列。
- **Reference2**: `whois://`に続けて、問い合わせたクエリ(前後の空白を除いたもの。大文字小文字などの正規化はしない)。ドメイン名の`example.com`なら`whois://example.com`。
- **Reference3**: --nofileオプションがある場合、取得したデータの中身。ただし改行コードはバイト値1に置き換えられている。<br />
  そうでない場合は取得したファイルのフルパス。
- **Reference4**: 取得結果コード。正常に取得できたときは200が入る。失敗したときは[OnExecuteWhoisFailure](OnExecuteWhoisFailure.md)が発生し、そちらのReference4に失敗の理由が入る。
- **Reference5**: 空。
- **Reference6**: 応答を得たサーバー。1件を`Whois-Server: ホスト名`の形(ポートが43以外なら`ホスト名:ポート`)で、問い合わせた順に、改行の代わりにバイト値1で区切って並べる。IANAから辿ったときは先頭が`whois.iana.org`で、最後が結果の応答を返したサーバー。`--server=`を指定したときはそのサーバーの1件だけ。

--async・--syncでOnから始まるIDを指定した場合、イベント名は\[指定したID\]になる(失敗は\[指定したID\]Failure)。

**対応:** SSP 2.9.53
