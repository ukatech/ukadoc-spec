# OnExecuteHTTPInfo

**カテゴリ:** Other communication events

Occurs once for each fetch with the `--info` option, regardless of success or failure. Reports transfer information using the same names as the variables available with cURL's `-w` (such as `%{time_total}`).

When [OnExecuteHTTPSSLInfo](OnExecuteHTTPSSLInfo.md) occurs, this event is sent immediately afterward, before [OnExecuteHTTPComplete](OnExecuteHTTPComplete.md) or [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md). It does not occur if no fetch was attempted, such as when a fetch fails with Reference4 set to `downloading` because a fetch of the same URL is already in progress.

Even if an ID starting with On is specified with --async or --sync, the event name is not replaced; this event is always sent. Use the combination of Reference0 and Reference1 to identify the fetch.

- **Reference0**: async ID (empty if absent)
- **Reference1**: Fetch URL
- **Reference2～**: One string per Reference, each consisting of `キー`, byte value 1, and `値` in that order.

Reference2 and later follow these rules.

- Keys are always unique; the same key never appears more than once. Multiple values use `名前_N` (N starts at 1), and the count is reported under a separate key.
- Order is not guaranteed. Ghosts should look up values by key and ignore unknown keys.
- Keys whose values could not be obtained and keys that do not apply to the fetch are omitted.
- Values do not contain byte value 1 or newlines.

## Keys

The names match cURL's `-w` variables. `ssl_version`, `content_encoding`, and `redirect_url_N` are custom keys with similar names that do not exist in cURL.

- **response_code**: Status code of the final response (decimal). Omitted if there is no response.
- **http_version**: `1.1` or `2`. Set to `2` only when communicating over HTTP/2.
- **url_effective**: The last URL for which a fetch was attempted. When redirects are followed, this is the redirect target URL. It does not include the username or password. It also excludes parameters added with `--param`.
- **num_redirects**: Number of redirects followed. Included even when 0. Redirect targets to which the connection failed are also counted.
- **redirect_url_N**: The Nth redirect target URL (absolute URL). N ranges from 1 to `num_redirects`. The username and password are not included.
- **content_type**: The complete value of the response's `Content-Type` header (including parameters).
- **content_encoding**: The content-coding actually decoded (such as `gzip` or `br`). Omitted if the content was not compressed.
- **size_download**: Number of bytes in the received body. If compressed, this is the transferred size before decoding. Omitted for responses whose body was not read (HEAD, 204, 304).
- **speed_download**: Bytes per second (integer), calculated by dividing `size_download` by `time_total`.
- **remote_ip**: IP address of the connection target. When using an HTTP or HTTPS proxy, this is the proxy's address.
- **remote_port**: Port number of the connection target. As with `remote_ip`, this is the proxy's port when using a proxy.
- **ssl_version**: Negotiated TLS version (such as `TLSv1.3`). Omitted if TLS was not used.
- **time_namelookup**: Time from the start of the fetch until name resolution completes.
- **time_connect**: Time from the start of the fetch until the TCP connection is established.
- **time_appconnect**: Time from the start of the fetch until the TLS handshake completes. Omitted if TLS was not used.
- **time_starttransfer**: Time from the start of the fetch until the first byte of the final response is received.
- **time_total**: Time from the start of the fetch until it finishes.
- **errormsg**: Additional failure details (such as `connect() Failed.`). If certificate verification fails, the reason is appended (for example, `TLS handshake failed. Retry limit reached. (certificate verify failed: self-signed certificate)`; the reason is OpenSSL's wording). Omitted if there are no additional details. This is separate from the error name in `Reference4` of the Failure event, and its wording may change in the future.

## Time format

Values starting with `time_` are expressed in seconds to three decimal places (example: `0.164`). Their meanings are the same as cURL's `%{time_total}` and similar variables. Sub-millisecond precision is not reported.

Each value is cumulative from the start of the fetch, not the length of a non-overlapping interval. Their sum does not necessarily equal `time_total`.

- The "start of the fetch" is immediately before the connection begins.
- When redirects are followed, `time_namelookup`, `time_connect`, `time_appconnect`, and `time_starttransfer` apply to the last connection and request. `time_total` is the total time.
- Stages completed before the fetch began, such as when a connection is reused, are 0.

**対応:** SSP 2.9.47
