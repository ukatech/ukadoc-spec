# OnExecuteWhoisComplete

**カテゴリ:** Other communication events

Occurs when a query made with [`\![execute,whois-get]`](../../sakura-script/misc/bang-execute-whois-get-query.md) completes successfully. References are in the same order as in OnExecuteHTTPComplete; those not applicable to whois are empty.

- **Reference0**: `get`
- **Reference1**: The string specified with the --sync or --async option.
- **Reference2**: `whois://` followed by the query (with leading and trailing whitespace removed; case and other aspects are not normalized). For the domain name `example.com`, this is `whois://example.com`.
- **Reference3**: If the --nofile option is specified, the contents of the retrieved data. Line endings are replaced with byte value 1.<br />
  Otherwise, the full path to the retrieved file.
- **Reference4**: The retrieval result code. It is 200 on success. On failure, [OnExecuteWhoisFailure](OnExecuteWhoisFailure.md) occurs and its Reference4 contains the reason for failure.
- **Reference5**: Empty.
- **Reference6**: The servers that responded. Each entry has the form `Whois-Server: ホスト名` (or `ホスト名:ポート` if the port is not 43). Entries are listed in query order, separated by byte value 1 instead of line breaks. When following referrals from IANA, the first is `whois.iana.org` and the last is the server that returned the result. If `--server=` is specified, only that server is listed.

If an ID starting with On is specified with --async or --sync, the event name becomes \[specified ID\] (or \[specified ID\]Failure on failure).

**対応:** SSP 2.9.53
