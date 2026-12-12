# OnExecuteHTTPInfo

**カテゴリ:** Other communication events

Occurs once per retrieval with the `--info` option, regardless of whether it succeeds or fails. Reports transfer information using the same names as the variables available with cURL's `-w` (such as `%{time_total}`).

When [OnExecuteHTTPSSLInfo](OnExecuteHTTPSSLInfo.md) occurs, this event is sent immediately afterward, before [OnExecuteHTTPComplete](OnExecuteHTTPComplete.md) or [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md). It does not occur if retrieval was not attempted, such as when retrieval fails because the same URL is already being retrieved and Reference4 is `downloading`.

Even if an ID beginning with On is specified with --async or --sync, the event name is not replaced; this event is always used. Identify the retrieval by the combination of Reference0 and Reference1.

- **Reference0**: async ID (empty if absent)
- **Reference1**: Retrieval URL
- **Reference2～**: Each Reference contains one string consisting of `キー`, byte value 1, and `値` in that order.

Reference2 and subsequent References follow these rules.

- Keys are always unique; the same key never appears more than once. Multiple values use `名前_N` (N starts at 1), and the count is reported under a separate key.
- The order is not guaranteed. Ghosts should look up values by key. Ignore unknown keys.
- Keys whose values could not be obtained and keys that do not apply to the retrieval are omitted.
- Values do not contain byte value 1 or newlines.

## Keys

The names match cURL's `-w` variables. `ssl_version`, `content_encoding`, and `redirect_url_N` are custom keys with similar names that do not exist in cURL.

- **response_code**: Status code of the final response (decimal). Omitted if there is no response.
- **http_version**: One of `1.1`, `2`, or `3`. It is `2` when HTTP/2 is used, or `3` when HTTP/3 is used with [--http3](../../sakura-script/misc/bang-execute-http-options-URL.note.md).
- **url_effective**: The last URL whose retrieval was attempted. When redirects are followed, this is the destination URL. It does not include the username or password. Parameters added with `--param` are also excluded.
- **num_redirects**: Number of redirects followed. Included even when 0. Redirect destinations for which the connection failed are also counted.
- **redirect_url_N**: The Nth redirect destination URL (absolute URL). N ranges from 1 to `num_redirects`. The username and password are excluded.
- **content_type**: The complete value of the response's `Content-Type` header (including parameters).
- **content_encoding**: The content-coding actually decoded (such as `gzip` or `br`). Omitted if the content was not compressed.
- **size_download**: Number of bytes in the received body. If compressed, this is the transfer size before decoding. Omitted for responses whose bodies were not read (HEAD, 204, 304).
- **speed_download**: `size_download` divided by `time_total`, in bytes per second (integer).
- **remote_ip**: IP address of the connection destination. When using an HTTP or HTTPS proxy, this is the proxy's address.
- **remote_port**: Port number of the connection destination. Like `remote_ip`, this is the proxy's port when using a proxy.
- **ssl_version**: Negotiated TLS version (such as `TLSv1.3`). Omitted if TLS is not used.
- **time_namelookup**: Time from the start of retrieval until name resolution completes.
- **time_connect**: Time from the start of retrieval until the TCP connection completes.
- **time_appconnect**: Time from the start of retrieval until the TLS handshake completes. Omitted if TLS is not used.
- **time_starttransfer**: Time from the start of retrieval until the first byte of the final response is received.
- **time_total**: Time from the start of retrieval until it ends.
- **errormsg**: Additional information about the failure (such as `connect() Failed.`). If certificate verification fails, the reason is appended (for example, `TLS handshake failed. Retry limit reached. (certificate verify failed: self-signed certificate)`; the reason uses OpenSSL's wording). Omitted if there is no additional information. This is separate from the error name in the Failure event's `Reference4`, and its wording may change in the future.

## Time format

Values beginning with `time_` are expressed in seconds to three decimal places (example: `0.164`). Their meanings are the same as cURL's `%{time_total}` and similar variables. Values more precise than milliseconds are not reported.

Each value is cumulative from the start of retrieval, not the length of a non-overlapping interval. Their sum does not necessarily equal `time_total`.

- "The start of retrieval" is immediately before the connection begins.
- When redirects are followed, `time_namelookup`, `time_connect`, `time_appconnect`, and `time_starttransfer` refer to the request sent over the last connection. `time_total` is the total time.
- Stages completed before retrieval began, such as when a connection is reused, have a value of 0.

**対応:** SSP 2.9.47
