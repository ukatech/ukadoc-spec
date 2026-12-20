# OnExecuteRDAPComplete

**カテゴリ:** Other communication events

Occurs when retrieval with [`\![execute,rdap-get]`](../../sakura-script/misc/bang-execute-rdap-get-query.md) completes successfully. References are in the same order as in OnExecuteHTTPComplete.

- **Reference0**: `get`
- **Reference1**: The string specified with the --sync or --async option.
- **Reference2**: `rdap://` followed by the query, with leading and trailing whitespace removed. For the domain name `example.com`, this is `rdap://example.com`. This is not the URL actually retrieved (the actual URL is available in `url_effective` with --info).
- **Reference3**: If the --nofile option is present, the retrieved JSON content. However, line breaks are replaced with byte value 1.<br />
  Otherwise, the full path to the retrieved file.
- **Reference4**: The retrieval result code. This is 200 on successful retrieval. On failure, [OnExecuteRDAPFailure](OnExecuteRDAPFailure.md) occurs, and its Reference4 contains the reason for failure or a status code.
- **Reference5**: The Cookie string.
- **Reference6**: All received response headers, separated by byte value 1 instead of line breaks.

If an ID beginning with On is specified with --async or --sync, the event name becomes \[specified ID\] (or \[specified ID\]Failure on failure).

**対応:** SSP 2.9.53
