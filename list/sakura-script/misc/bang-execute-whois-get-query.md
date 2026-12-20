# `\![execute,whois-get,クエリ,オプション,オプション,オプション...]`

**カテゴリ:** 未分類コマンド

[※オプション](bang-execute-http-options-URL.note.md)付きでwhois(RFC 3912。TCPの43番ポート)の問い合わせを行い、応答をファイルに格納する。`--nofile`を付ければ、ファイルを作らずイベントで内容を受け取れる。<br />
ファイルは\[実行したゴーストのフォルダ\]/ghost/master/varフォルダに`whois_クエリ.txt`の名前で格納される(`--file=`で変えられる)。クエリごとに別のファイルになる。

取得結果は[OnExecuteWhoisComplete](../../shiori-event/other-communication/OnExecuteWhoisComplete.md)、失敗時は[OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)で通知される。<br />
`--sync`・`--async`の扱いは`http-get`と同じで、どちらも付けなければ処理が終わるまでスクリプトの実行が止まる。応答に時間がかかることがあるので、`--async`を付けるのがよい。

- クエリ……調べたいドメイン名・IPアドレス・AS番号のどれか。
  - ドメイン名……`example.com`のように書く。`com`のようにTLDだけでもよい。大文字小文字は区別せず、末尾のピリオドは取り除く。日本語ドメイン名はpunycodeにして問い合わせる。
  - IPアドレス……IPv4・IPv6。`192.0.2.0/24`のように`/`と長さをつけてもよい。
  - AS番号……`AS15169`のように、`AS`と10進の数字(32ビットの範囲)で書く。
  - 前後の空白は取り除く。空白・`/`・`%`・改行などを含むもの、書き方が合わないものは、問い合わせずに[OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)のReference4を`paramerror`にして失敗する。
- 問い合わせ先……`--server=`がなければ、まず`whois.iana.org`に問い合わせる。応答の`refer:`(なければ`whois:`)に書かれたサーバーへ進み、さらにその応答の`Registrar WHOIS Server:`・`ReferralServer:`(`whois://`のもの)・`Whois Server:`・`refer:`に書かれたサーバーへ、IANAを除いて最大3つまで進む。いちばん最後に応答を得たサーバーの応答が結果になる。すでに問い合わせたサーバーには二度と問い合わせない。辿った先が失敗したときは、その手前のサーバーの応答が結果になる(IANAの失敗は失敗のまま)。<br />
  応答を得たサーバーは、イベントのReference6に問い合わせた順に並ぶ。
- `whois.denic.de`(.de)にだけは、ふつうの問い合わせでは登録の詳細が返らないので、`-T dn,ace `を前置して問い合わせる。

使えるオプションは次のとおり。ほかのオプション(`--header=`・`--cookie=`・`--insecure`・`--info`など、HTTPにだけ意味のあるもの)は無視される。

- `--server=サーバー`……問い合わせるwhoisサーバー。`whois.verisign-grs.com`・`whois.example.net:4343`・`[2001:db8::1]:43`のように、ホスト名かIPアドレスに、必要ならポート番号を続けて書く。指定したサーバーだけに問い合わせ、応答の中の参照先は辿らない。
- `--sync=識別ID`・`--async=識別ID`・`--file=ファイル名`・`--nofile=文字コード`・`--nodescript`・`--timeout=秒数`・`--ipv4`・`--ipv6`……[※オプション](bang-execute-http-options-URL.note.md)を参照。`--timeout`は接続と、1回の受信ごとの待ち時間(最大300秒。省略時は15秒)。

応答はサーバーが返したバイト列のままファイルに保存される(文字コードの変換はしない)。`--nofile`で内容を受け取るときは、取得したデータの文字コードを`--nofile=Shift_JIS`のように指定する(省略するとUTF-8)。whoisサーバーによって文字コードはまちまちなので、文字化けするときは指定する。内容は128KBまでで、それを超える分は切り捨てられる(ファイルには全部が保存される。応答の上限は2MB)。<br />
応答の中身は整形しない。サーバーによって書式が違うので、ゴースト側で読むこと。

実行中のものは[`\![cancel,whois-get,クエリ]`](bang-cancel-whois-query.md)でキャンセルできる。同じクエリの問い合わせがすでに進行中のときは、後から出したものは実行されず、[OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)のReference4が`downloading`になる。

!!! note "注"
    ゴーストのスクリプトからだけ実行できる(外部のSSTPからは実行できない。`http-get`と同じ)。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,whois-get,example.com,--async=OnWhoisDone,--nofile]example.comのwhoisを、IANAから登録事業者のサーバーまで辿って調べる。結果はOnWhoisDoneのReference3に入る。
```

```sakurascript
\![execute,whois-get,192.0.2.1,--server=whois.arin.net,--async=OnWhoisDone,--nofile,--timeout=10]whois.arin.netだけに、192.0.2.1を問い合わせる。10秒応答がなければ失敗する。
```
