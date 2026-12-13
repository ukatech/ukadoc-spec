# OnExecuteHTTPInfo

**カテゴリ:** その他通信イベント

`--info`オプションを付けた取得ごとに、結果の成否にかかわらず1回発生する。cURLの`-w`で使える変数(`%{time_total}`など)と同じ名前で、転送の情報を通知する。

[OnExecuteHTTPSSLInfo](OnExecuteHTTPSSLInfo.md)が発生するときはその直後、[OnExecuteHTTPComplete](OnExecuteHTTPComplete.md)または[OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)の前に通知される。同じURLの取得がすでに進行中でReference4が`downloading`になる失敗のように、取得を試みなかった場合は発生しない。

--async・--syncでOnから始まるIDを指定した場合でも、イベント名は置き換わらず常に本イベントで通知される。どの取得のものかはReference0とReference1の組で判別すること。

- **Reference0**: async ID (無ければからっぽ)
- **Reference1**: 取得URL
- **Reference2～**: `キー`、バイト値1、`値`を並べた文字列を、1件ずつ1つのReferenceに入れる。

Reference2以降は次の決まりに従う。

- キーは必ず一意で、同じキーが複数並ぶことはない。複数ある値は`名前_N`(Nは1から)とし、個数は別のキーで通知する。
- 並びの順序は保証しない。ゴーストはキーで値を引くこと。知らないキーは無視すること。
- 値が取れなかったキーと、その取得に当てはまらないキーは含まれない。
- 値にバイト値1と改行は含まれない。

## キー

名前はcURLの`-w`の変数に合わせてある。cURLに無い`ssl_version`、`content_encoding`、`redirect_url_N`は、近い名前を付けた独自のキーである。

- **response_code**: 最終応答のステータスコード(10進)。応答が無ければ含まれない。
- **http_version**: `1.1`、`2`、`3`のいずれか。HTTP/2で通信したときは`2`、[--http3 / --http3-only](../../sakura-script/misc/bang-execute-http-options-URL.note.md)で指定してHTTP/3で通信したときは`3`になる。
- **url_effective**: 最後に取得しようとしたURL。リダイレクトを追ったときは転送先のURLになる。ユーザー名とパスワードは含まれない。`--param`で付けたパラメータも含まれない。
- **num_redirects**: 追った転送の回数。0のときも含まれる。接続に失敗した転送先も数える。
- **redirect_url_N**: N番目の転送先URL(絶対URL)。Nは1から`num_redirects`まで。ユーザー名とパスワードは含まれない。
- **content_type**: 応答の`Content-Type`ヘッダの値全体(パラメータつき)。
- **content_encoding**: 実際に復号したcontent-coding(`gzip`、`br`など)。圧縮されていなければ含まれない。
- **size_download**: 受信した本文のバイト数。圧縮されていたときは、復号前の転送量になる。本文を読まなかった応答(HEAD、204、304)では含まれない。
- **speed_download**: `size_download`を`time_total`で割った、1秒あたりのバイト数(整数)。
- **remote_ip**: 接続先のIPアドレス。HTTPプロキシやHTTPSプロキシを経由したときは、プロキシのアドレスになる。
- **remote_port**: 接続先のポート番号。`remote_ip`と同じく、プロキシを経由したときはプロキシのポートになる。
- **ssl_version**: 交渉されたTLSのバージョン(`TLSv1.3`など)。TLSでなければ含まれない。
- **time_namelookup**: 取得を始めてから、名前解決が終わるまでの時間。
- **time_connect**: 取得を始めてから、TCP接続が終わるまでの時間。
- **time_appconnect**: 取得を始めてから、TLSハンドシェイクが終わるまでの時間。TLSでなければ含まれない。
- **time_starttransfer**: 取得を始めてから、最終応答の最初の1バイトを受け取るまでの時間。
- **time_total**: 取得を始めてから、終わるまでの時間。
- **errormsg**: 失敗の補足(`connect() Failed.`など)。証明書の検証に失敗したときは、末尾に理由が付く(`TLS handshake failed. Retry limit reached. (certificate verify failed: self-signed certificate)`など。理由はOpenSSLの文言)。補足が無ければ含まれない。Failureイベントの`Reference4`のエラー名とは別のもので、文面は将来変わることがある。

## 時間の表記

`time_`で始まる値は秒を小数点以下3桁で書く(例:`0.164`)。意味はcURLの`%{time_total}`などと同じである。ミリ秒より細かい値は通知しない。

各値は取得を始めてからの累計で、互いに重ならない区間の長さではない。足し算の結果が`time_total`と一致するとは限らない。

- 「取得を始めた時点」は接続を始める直前である。
- リダイレクトを追ったときの`time_namelookup`、`time_connect`、`time_appconnect`、`time_starttransfer`は、最後に接続して送った要求のぶんである。`time_total`は全体の時間である。
- 接続を使い回したときなど、取得を始める前に済んでいた段階は0になる。

**対応:** SSP 2.9.47
