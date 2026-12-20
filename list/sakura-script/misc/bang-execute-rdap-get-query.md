# `\![execute,rdap-get,クエリ,オプション,オプション,オプション...]`

**カテゴリ:** 未分類コマンド

[※オプション](bang-execute-http-options-URL.note.md)付きでRDAP(Registration Data Access Protocol。RFC 9082・9083。whoisの後継で、HTTPSでJSONを返す)の問い合わせを行い、応答のJSONをファイルに格納する。`--nofile`を付ければ、ファイルを作らずイベントで内容を受け取れる。<br />
ファイルは\[実行したゴーストのフォルダ\]/ghost/master/varフォルダに`rdap_クエリ.json`の名前で格納される(`--file=`で変えられる)。クエリごとに別のファイルになる。

取得結果は[OnExecuteRDAPComplete](../../shiori-event/other-communication/OnExecuteRDAPComplete.md)、失敗時は[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)で通知される。<br />
`--sync`・`--async`の扱いは`http-get`と同じで、どちらも付けなければ処理が終わるまでスクリプトの実行が止まる。問い合わせ先を決めるために先に別のファイルを取得することがあるので、`--async`を付けるのがよい。

- クエリ……調べたいドメイン名・IPアドレス・AS番号のどれか。書き方は[`\![execute,whois-get,...]`](bang-execute-whois-get-query.md)と同じ(ドメイン名は`example.com`、IPアドレスは`192.0.2.1`・`192.0.2.0/24`・`2001:db8::1`、AS番号は`AS15169`)。書き方が合わないものは、問い合わせずに[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)のReference4を`paramerror`にして失敗する。RDAPのnameserverやentityの問い合わせはできない。
- 問い合わせ先……`--server=`がなければ、IANAが公開しているRDAPのbootstrap(RFC 9224。<https://data.iana.org/rdap/>の`dns.json`・`ipv4.json`・`ipv6.json`・`asn.json`)から選ぶ。ドメイン名は末尾のラベルが最も長く一致するもの、IPアドレスはプレフィックスが最も長く一致するもの、AS番号は範囲が合うものを選び、httpsのURLがあればそちらを使う。bootstrapはSSPが1日間覚えていて、1日を過ぎたら変更の有無を確かめてから使う(確かめに失敗しても、覚えているものがあればそれを使う)。bootstrapに載っていないTLDなどは、[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)のReference4が`noserver`になる(ccTLDには、RDAPがなくwhoisだけのものがある。そのときは`whois-get`を使うとよい)。
- 実際に取得するURLは、問い合わせ先のベースURLに`domain/example.com`・`ip/192.0.2.1`・`autnum/15169`を続けたものになる。リダイレクトは追う。Acceptヘッダは`application/rdap+json`を優先する(`--accept=`で変えられる)。

使えるオプションは`http-get`と同じ。そのうえで、次の指定ができる。

- `--server=サーバー`……問い合わせるRDAPサーバー。`https://rdap.verisign.com/com/v1/`のようなベースURLか、ホスト名(`rdap.example.net`・`rdap.example.net:8443`。スキームがなければhttps)。bootstrapは使わない。
- `--sync=識別ID`・`--async=識別ID`・`--file=ファイル名`・`--nofile=文字コード`・`--nodescript`・`--timeout=秒数`・`--insecure`・`--header=`・`--accept=`・`--accept-language=`・`--no-cache`・`--info`・`--keep-error-body`・`--progress-notify`・`--ipv4`・`--ipv6`・`--http3`・`--log=`など……[※オプション](bang-execute-http-options-URL.note.md)を参照。`--streaming`は無視される。`--insecure`・`--header=`・`--accept=`などは、問い合わせ先への取得にだけ効き、bootstrapの取得には使われない。

存在しないドメイン名などはRDAPサーバーが404で応えるので、[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)のReference4が`404`になる。このときのJSON(エラーの内容)を受け取りたいときは`--keep-error-body`を付ける。<br />
応答の中身は整形しない。JSONをゴースト側で読むこと。

実行中のものは[`\![cancel,rdap-get,クエリ]`](bang-cancel-rdap-query.md)でキャンセルできる。同じクエリの問い合わせがすでに進行中のときは、後から出したものは実行されず、Reference4が`downloading`になる。

!!! note "注"
    ゴーストのスクリプトからだけ実行できる(外部のSSTPからは実行できない。`http-get`と同じ)。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,rdap-get,example.com,--async=OnRdapDone,--nofile]example.comのRDAPの応答(JSON)を、OnRdapDoneのReference3で受け取る。問い合わせ先は、IANAのbootstrapから選ばれる。
```

```sakurascript
\![execute,rdap-get,AS15169,--server=https://rdap.arin.net/registry/,--file=as15169.json,--async=OnRdapDone]ARINのRDAPサーバーにAS15169を問い合わせ、[実行したゴーストのフォルダ]/ghost/master/var/as15169.jsonに保存する。
```
