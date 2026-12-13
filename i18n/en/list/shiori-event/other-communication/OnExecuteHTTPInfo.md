# OnExecuteHTTPInfo

**カテゴリ:** Other communication events

This event occurs once for each retrieval with the `--info` option, regardless of whether it succeeds or fails. It reports transfer information using the same names as the variables available with cURL's `-w` option (such as `%{time_total}`).

When [OnExecuteHTTPSSLInfo](OnExecuteHTTPSSLInfo.md) occurs, this event is sent immediately after it, before [OnExecuteHTTPComplete](OnExecuteHTTPComplete.md) or [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md). It does not occur if no retrieval was attempted, such as when a retrieval of the same URL is already in progress and the failure sets Reference4 to `downloading`.

Even if an ID starting with On is specified with --async or --sync, the event name is not replaced; this event is always used. Identify the retrieval by the combination of Reference0 and Reference1.

- **Reference0**: async ID (empty if absent)
- **Reference1**: Retrieval URL
- **Reference2～**: Each Reference contains one string consisting of a `キー`, byte value 1, and a `値`.

Reference2 and later follow these rules.

- Keys are always unique; the same key never appears more than once. Multiple values use `名前_N` (N starts at 1), and their count is reported under a separate key.
- The order is not guaranteed. Ghosts should look up values by key and ignore unknown keys.
- Keys whose values could not be obtained and keys that do not apply to the retrieval are omitted.
- Values do not contain byte value 1 or newlines.

## Keys

The names match cURL's `-w` variables. `ssl_version`, `content_encoding`, and `redirect_url_N` are custom keys with similar names that are not present in cURL.

- **response_code**: Status code of the final response (decimal). Omitted if there is no response.
- **http_version**: One of `1.1`, `2`, or `3`. It is `2` for HTTP/2 communication and `3` for HTTP/3 communication specified with [--http3 / --http3-only](../../sakura-script/misc/bang-execute-http-options-URL.note.md).
- **url_effective**: The last URL whose retrieval was attempted. When redirects are followed, this is the destination URL. It excludes the username and password, as well as parameters added with `--param`.
- **num_redirects**: Number of redirects followed. Included even when 0. Redirect destinations where the connection failed are also counted.
- **redirect_url_N**: The Nth redirect destination URL (absolute URL). N ranges from 1 to `num_redirects`. The username and password are excluded.
- **content_type**: The entire value of the response's `Content-Type` header, including parameters.
- **content_encoding**: The content-coding actually decoded (such as `gzip` or `br`). Omitted if the content was not compressed.
- **size_download**: Number of bytes in the received body. If compressed, this is the transfer size before decoding. Omitted for responses whose body was not read (HEAD, 204, 304).
- **speed_download**: Bytes per second (integer), calculated by dividing `size_download` by `time_total`.
- **remote_ip**: IP address of the connection endpoint. When using an HTTP or HTTPS proxy, this is the proxy's address.
- **remote_port**: Port number of the connection endpoint. Like `remote_ip`, this is the proxy's port when using a proxy.
- **ssl_version**: Negotiated TLS version (such as `TLSv1.3`). Omitted if TLS is not used.
- **time_namelookup**: Time from the start of retrieval until name resolution completes.
- **time_connect**: Time from the start of retrieval until the TCP connection completes.
- **time_appconnect**: Time from the start of retrieval until the TLS handshake completes. Omitted if TLS is not used.
- **time_starttransfer**: Time from the start of retrieval until the first byte of the final response is received.
- **time_total**: Time from the start of retrieval until it ends.
- **errormsg**: Additional details about a failure (such as `connect() Failed.`). If certificate verification fails, the reason is appended (for example, `TLS handshake failed. Retry limit reached. (certificate verify failed: self-signed certificate)`; the reason uses OpenSSL's wording). Omitted if there are no additional details. This is separate from the error name in the Failure event's `Reference4`, and its wording may change in the future.

## Time Format

Values beginning with `time_` are expressed in seconds to three decimal places (for example, `0.164`). Their meanings are the same as cURL's `%{time_total}` and related variables. Values finer than milliseconds are not reported.

Each value is cumulative from the start of retrieval, not the length of a non-overlapping interval. Their sum does not necessarily equal `time_total`.

- "The start of retrieval" is immediately before the connection begins.
- When redirects are followed, `time_namelookup`, `time_connect`, `time_appconnect`, and `time_starttransfer` apply to the request sent over the last connection. `time_total` is the total time.
- Stages completed before retrieval starts, such as when a connection is reused, have a value of 0.

**対応:** SSP 2.9.47
