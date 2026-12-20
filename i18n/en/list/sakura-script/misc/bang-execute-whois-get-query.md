# `\![execute,whois-get,クエリ,オプション,オプション,オプション...]`

**カテゴリ:** Uncategorized commands

Performs a whois (RFC 3912; TCP port 43) query with [options](bang-execute-http-options-URL.note.md) and saves the response to a file. With `--nofile`, the content can be received in an event without creating a file.<br />
The file is saved as `whois_クエリ.txt` in \[executing ghost's folder\]/ghost/master/var (changeable with `--file=`). Each query has a separate file.

The result is reported by [OnExecuteWhoisComplete](../../shiori-event/other-communication/OnExecuteWhoisComplete.md), or [OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md) on failure.<br />
`--sync` and `--async` work as with `http-get`: if neither is specified, script execution stops until processing finishes. Using `--async` is recommended because responses can take time.

- Query: A domain name, IP address, or AS number to look up.
  - Domain name: Write it like `example.com`. A TLD alone, such as `com`, is also valid. Names are case-insensitive, and a trailing period is removed. Japanese domain names are converted to punycode before querying.
  - IP address: IPv4 or IPv6. A `/` and length may be appended, as in `192.0.2.0/24`.
  - AS number: Write `AS` followed by a decimal number in the 32-bit range, as in `AS15169`.
  - Leading and trailing whitespace is removed. Inputs containing whitespace, `/`, `%`, line breaks, and so on, or with an invalid format, fail without a query, with Reference4 of [OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md) set to `paramerror`.
- Server selection: Without `--server=`, `whois.iana.org` is queried first. The request proceeds to the server specified in the response's `refer:` field (or `whois:` if absent), then follows servers specified in subsequent responses' `Registrar WHOIS Server:`, `ReferralServer:` (for `whois://` entries), `Whois Server:`, or `refer:` fields, up to 3 servers excluding IANA. The response from the last server to respond is the result. A server already queried is not queried again. If a referral fails, the preceding server's response is the result (an IANA failure remains a failure).<br />
  Servers that responded are listed in the event's Reference6 in the order queried.
- For `whois.denic.de` (.de) only, ordinary queries do not return registration details, so `-T dn,ace ` is prepended to the query.

The available options are listed below. Other options, such as `--header=`, `--cookie=`, `--insecure`, and `--info`, which are meaningful only for HTTP, are ignored.

- `--server=サーバー`: The whois server to query. Specify a host name or IP address, optionally followed by a port number, as in `whois.verisign-grs.com`, `whois.example.net:4343`, or `[2001:db8::1]:43`. Only the specified server is queried; referrals in the response are not followed.
- `--sync=識別ID`, `--async=識別ID`, `--file=ファイル名`, `--nofile=文字コード`, `--nodescript`, `--timeout=秒数`, `--ipv4`, `--ipv6`: See [options](bang-execute-http-options-URL.note.md). `--timeout` specifies the timeout for connection and for each receive operation (maximum 300 seconds; default 15 seconds).

The response is saved to the file as the bytes returned by the server, without character encoding conversion. When receiving the content with `--nofile`, specify the retrieved data's character encoding as in `--nofile=Shift_JIS` (UTF-8 by default). Whois servers use various encodings, so specify one if the text is garbled. The content is limited to 128KB; anything beyond that is truncated (the entire response is saved to the file; the response limit is 2MB).<br />
The response content is not formatted. Formats vary by server, so parse it in the ghost.

An in-progress request can be canceled with [`\![cancel,whois-get,クエリ]`](bang-cancel-whois-query.md). If a request for the same query is already in progress, the later request is not executed and Reference4 of [OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md) is `downloading`.

!!! note "Note"
    Can only be executed from a ghost's script (not from external SSTP, as with `http-get`).

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,whois-get,example.com,--async=OnWhoisDone,--nofile]example.comのwhoisを、IANAから登録事業者のサーバーまで辿って調べる。結果はOnWhoisDoneのReference3に入る。
```

```sakurascript
\![execute,whois-get,192.0.2.1,--server=whois.arin.net,--async=OnWhoisDone,--nofile,--timeout=10]whois.arin.netだけに、192.0.2.1を問い合わせる。10秒応答がなければ失敗する。
```
