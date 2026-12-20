# `\![execute,rdap-get,クエリ,オプション,オプション,オプション...]`

**カテゴリ:** Uncategorized commands

Performs an RDAP (Registration Data Access Protocol; RFC 9082 and 9083; the successor to whois, returning JSON over HTTPS) query with [options](bang-execute-http-options-URL.note.md) and saves the JSON response to a file. With `--nofile`, the content can be received in an event without creating a file.<br />
The file is saved as `rdap_クエリ.json` in \[executing ghost's folder\]/ghost/master/var (changeable with `--file=`). Each query has a separate file.

The result is reported by [OnExecuteRDAPComplete](../../shiori-event/other-communication/OnExecuteRDAPComplete.md), or [OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md) on failure.<br />
`--sync` and `--async` work as with `http-get`: if neither is specified, script execution stops until processing finishes. Using `--async` is recommended because another file may be retrieved first to determine the server to query.

- Query: A domain name, IP address, or AS number to look up. The format is the same as for [`\![execute,whois-get,...]`](bang-execute-whois-get-query.md) (`example.com` for a domain name; `192.0.2.1`, `192.0.2.0/24`, or `2001:db8::1` for an IP address; `AS15169` for an AS number). Invalid formats fail without a query, with Reference4 of [OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md) set to `paramerror`. RDAP nameserver and entity queries are not supported.
- Server selection: Without `--server=`, a server is selected from the RDAP bootstrap data published by IANA (RFC 9224; `dns.json`, `ipv4.json`, `ipv6.json`, and `asn.json` at <https://data.iana.org/rdap/>). For domain names, the longest matching trailing labels are selected; for IP addresses, the longest matching prefix; and for AS numbers, the matching range. An https URL is preferred if available. SSP caches the bootstrap data for 1 day; after that, it checks for changes before using it (if the check fails, cached data is used if available). For TLDs and other entries not in the bootstrap data, Reference4 of [OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md) is `noserver` (some ccTLDs have whois but no RDAP; use `whois-get` for those).
- The actual URL retrieved is the server's base URL followed by `domain/example.com`, `ip/192.0.2.1`, or `autnum/15169`. Redirects are followed. The Accept header prefers `application/rdap+json` (changeable with `--accept=`).

The available options are the same as for `http-get`. The following can also be specified.

- `--server=サーバー`: The RDAP server to query. Specify a base URL such as `https://rdap.verisign.com/com/v1/` or a host name (`rdap.example.net` or `rdap.example.net:8443`; https is used if no scheme is specified). Bootstrap data is not used.
- `--sync=識別ID`, `--async=識別ID`, `--file=ファイル名`, `--nofile=文字コード`, `--nodescript`, `--timeout=秒数`, `--insecure`, `--header=`, `--accept=`, `--accept-language=`, `--no-cache`, `--info`, `--keep-error-body`, `--progress-notify`, `--ipv4`, `--ipv6`, `--http3`, `--log=`, etc.: See [options](bang-execute-http-options-URL.note.md). `--streaming` is ignored. `--insecure`, `--header=`, `--accept=`, and similar options apply only to retrieval from the queried server, not to bootstrap retrieval.

For nonexistent domain names and similar cases, the RDAP server responds with 404, so Reference4 of [OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md) is `404`. Use `--keep-error-body` to receive the JSON containing the error details.<br />
The response content is not formatted. Parse the JSON in the ghost.

An in-progress request can be canceled with [`\![cancel,rdap-get,クエリ]`](bang-cancel-rdap-query.md). If a request for the same query is already in progress, the later request is not executed and Reference4 is `downloading`.

!!! note "Note"
    Can only be executed from a ghost's script (not from external SSTP, as with `http-get`).

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,rdap-get,example.com,--async=OnRdapDone,--nofile]example.comのRDAPの応答(JSON)を、OnRdapDoneのReference3で受け取る。問い合わせ先は、IANAのbootstrapから選ばれる。
```

```sakurascript
\![execute,rdap-get,AS15169,--server=https://rdap.arin.net/registry/,--file=as15169.json,--async=OnRdapDone]ARINのRDAPサーバーにAS15169を問い合わせ、[実行したゴーストのフォルダ]/ghost/master/var/as15169.jsonに保存する。
```
