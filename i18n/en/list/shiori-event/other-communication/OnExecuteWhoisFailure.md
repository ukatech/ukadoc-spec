# OnExecuteWhoisFailure

**カテゴリ:** Other communication events

Occurs when a query made with [`\![execute,whois-get]`](../../sakura-script/misc/bang-execute-whois-get-query.md) fails. References are the same as for Complete, except for the following.

- **Reference3**: Empty if the --nofile option is specified; otherwise, the full path to the destination file (the file is not created).
- **Reference4**: The reason for failure, one of the following. See also [\[Failure reason\]](../network-update/caption_updateresultfailure.md).
  - `paramerror`: The query format is invalid, or `--server=` is incorrectly specified. No query was made.
  - `timeout`: Could not connect, or timed out (no response).
  - `artificial`: Interrupted by [`\![cancel,whois-get,クエリ]`](../../sakura-script/misc/bang-cancel-whois-query.md) or similar.
  - `downloading`: A query for the same content was already in progress (the later query fails).
  - `readonly` or `fileio`: Cannot open or write to the destination file.
  - `error`: A failure not covered above.
- **Reference6**: Empty.

When following referrals from IANA, if only a query to the second or a later server fails, the operation does not fail; the preceding server's response is reported by [OnExecuteWhoisComplete](OnExecuteWhoisComplete.md).

**対応:** SSP 2.9.53
