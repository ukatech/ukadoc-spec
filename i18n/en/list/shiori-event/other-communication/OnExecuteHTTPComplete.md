# OnExecuteHTTPComplete

**カテゴリ:** Other communication events

Occurs when execute-http completes a retrieval successfully.

- **Reference0**: One of post/get/head/put/delete/patch/options.
- **Reference1**: The string specified with the --sync or --async option.
- **Reference2**: The target URL.
- **Reference3**: If the --nofile option is specified, the contents of the retrieved data. Newline codes are replaced with byte value 1.<br />
  Otherwise, the full path of the retrieved file.
- **Reference4**: The result code. Contains 200 on success. On failure, [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md) occurs, and its Reference4 contains the failure reason or status code. See also [\[Failure reasons\]](../network-update/caption_updateresultfailure.md).
- **Reference5**: The Cookie string.
- **Reference6**: All received response headers, separated by byte value 1 instead of newlines. \[2.6.40\]

**対応:** SSP / Ninix
