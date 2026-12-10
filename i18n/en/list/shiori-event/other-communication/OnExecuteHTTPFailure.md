# OnExecuteHTTPFailure

**カテゴリ:** Other communication events

Occurs when execute-http encounters a retrieval error. The References are the same as for Complete, except for the following.

- **Reference3**: The contents of the retrieved data if the --nofile option is specified; otherwise, the full path of the destination file. The body of an error response (such as 4xx or 5xx) is included only when `--keep-error-body` is specified. Without it, the value is empty with --nofile, and the file contents are unchanged with --file.\[2.9.47\]
- **Reference4**: The failure reason or HTTP status code (such as 404 or 500). Reasons include timeout, fileio, readonly, artificial (interrupted), parse, virusdetect, toomanyredirect, downloading, paramerror, and error. See also [\[Failure reasons\]](../network-update/caption_updateresultfailure.md).
- **Reference6**: The response headers, if a response was received. Included regardless of whether --keep-error-body is specified.

\[2.8.90\] If retrieval of the same URL is already in progress, the subsequent request is not executed and this event occurs (Reference4=downloading). Previously, the tag was silently ignored.

**対応:** SSP / Ninix
