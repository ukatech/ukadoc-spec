# OnExecuteHTTPInfo

**カテゴリ:** Other communication events

Occurs once for each retrieval with the `--info` option, regardless of success or failure. Reports transfer information using the same names as the variables available with cURL's `-w` (such as `%{time_total}`).

When [OnExecuteHTTPSSLInfo](OnExecuteHTTPSSLInfo.md) occurs, this event is reported immediately afterward, before [OnExecuteHTTPComplete](OnExecuteHTTPComplete.md) or [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md). It does not occur if no retrieval was attempted, such as when retrieval of the same URL is already in progress and a failure occurs with Reference4 set to `downloading`.

Even if an ID starting with On is specified with --async or --sync, the event name is not replaced, and this event is always reported. Use the combination of Reference0 and Reference1 to identify the retrieval.

- **Reference0**: async ID (empty if none)
- **Reference1**: Retrieval URL
- **Reference2 onward**: Each Reference contains one string consisting of `キー`, byte value 1, and `値`.

Reference2 and subsequent References follow these rules.

- Keys are always unique; the same key never appears more than once. Multiple values use `名前_N` (N starts at 1), and the count is reported under a separate key.
- The order is not guaranteed. Ghosts should look up values by key and ignore unknown keys.
- Keys whose values could not be obtained and keys that do not apply to the retrieval are omitted.
- Values do not contain byte value 1 or newlines.

## Keys

The names follow cURL's `-w` variables. `ssl_version`, `content_encoding`, and `redirect_url_N`, which do not exist in cURL, are custom keys with similar names.

- **response_code**: Status code of the final response (decimal). Omitted if there was no response.
- **http_version**: `1.1` or `2`. The value is `2` only when HTTP/2 was used.
- **url_effective**: The last URL that was requested. If redirects were followed, this is the redirect target URL. Usernames and passwords are excluded. Parameters added with `--param` are also excluded.
- **num_redirects**: Number of redirects followed. Included even when 0. Redirect targets whose connections failed are also counted.
- **redirect_url_N**: The Nth redirect target URL (absolute URL). N ranges from 1 to `num_redirects`. Usernames and passwords are excluded.
- **content_type**: The complete value of the response's `Content-Type` header (including parameters).
- **content_encoding**: The content-coding actually decoded (such as `gzip` or `br`). Omitted if the content was not compressed.
- **size_download**: Number of body bytes received. If compressed, this is the transfer size before decoding. Omitted for responses whose bodies were not read (HEAD, 204, 304).
- **speed_download**: `size_download` divided by `time_total`, in bytes per second (integer).
- **remote_ip**: IP address of the connection endpoint. When using an HTTP or HTTPS proxy, this is the proxy address.
- **remote_port**: Port number of the connection endpoint. Like `remote_ip`, this is the proxy port when using a proxy.
- **ssl_version**: Negotiated TLS version (such as `TLSv1.3`). Omitted if TLS was not used.
- **time_namelookup**: Time from the start of retrieval until name resolution completes.
- **time_connect**: Time from the start of retrieval until the TCP connection is established.
- **time_appconnect**: Time from the start of retrieval until the TLS handshake completes. Omitted if TLS was not used.
- **time_starttransfer**: Time from the start of retrieval until the first byte of the final response is received.
- **time_total**: Time from the start to the end of retrieval.
- **errormsg**: Additional details about a failure (such as `connect() Failed.`). Omitted if no details are available. This is separate from the error name in `Reference4` of the Failure event, and its text may change in the future.

## Time format

Values beginning with `time_` are expressed in seconds to three decimal places (for example, `0.164`). Their meanings are the same as cURL's `%{time_total}` and related variables. Values more precise than milliseconds are not reported.

Each value is cumulative from the start of retrieval, not the length of a non-overlapping interval. Their sum does not necessarily equal `time_total`.

- The start of retrieval is immediately before the connection is initiated.
- When redirects are followed, `time_namelookup`, `time_connect`, `time_appconnect`, and `time_starttransfer` apply to the request sent over the last connection. `time_total` covers the entire retrieval.
- Stages completed before retrieval began, such as when a connection is reused, have a value of 0.

**対応:** SSP 2.9.47
