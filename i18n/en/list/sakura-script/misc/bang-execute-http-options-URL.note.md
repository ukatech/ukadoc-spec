# http/rss/ical/websocket options

All options can be omitted. If neither `--async=` nor `--sync=` is specified, script execution stops until processing finishes, except for WebSocket, and the identification ID is empty.

- **--accept=Accept request header value \[2.7.34\]**: Specifies the Accept header, which identifies acceptable Content-Type formats.
- **--accept-language=Accept-Language request header value \[2.7.34\]**: Specifies the Accept-Language header to control internationalization behavior.
- **--async=identification ID**: Continues executing Sakura Script without waiting for processing, and notifies an event when processing completes.<br />
  For HTTP, [OnExecuteHTTPComplete](../../shiori-event/other-communication/OnExecuteHTTPComplete.md) or [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md).<br />
  For RSS, [OnExecuteRSSComplete](../../shiori-event/other-communication/OnExecuteRSSComplete.md) or [OnExecuteRSSFailure](../../shiori-event/other-communication/OnExecuteRSSFailure.md).<br />
  For iCal, [OnExecuteICalComplete](../../shiori-event/other-communication/OnExecuteICalComplete.md) or [OnExecuteICalFailure](../../shiori-event/other-communication/OnExecuteICalFailure.md). \[2.8.90\]<br />
  For whois-get, [OnExecuteWhoisComplete](../../shiori-event/other-communication/OnExecuteWhoisComplete.md) or [OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md); for rdap-get, [OnExecuteRDAPComplete](../../shiori-event/other-communication/OnExecuteRDAPComplete.md) or [OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md). \[2.9.53\]<br />
  For WebSocket, [OnExecuteWebSocketOpen](../../shiori-event/other-communication/OnExecuteWebSocketOpen.md)/[Receive](../../shiori-event/other-communication/OnExecuteWebSocketReceive.md)/[Reconnect](../../shiori-event/other-communication/OnExecuteWebSocketReconnect.md)/[Close](../../shiori-event/other-communication/OnExecuteWebSocketClose.md)/[Failure](../../shiori-event/other-communication/OnExecuteWebSocketFailure.md) events occur on connection, reception, and disconnection (--sync cannot be applied because operation is always async).<br />
  If the specified ID does not start with On, the events occur with the names listed above.<br />
  If the specified ID starts with On, HTTP/RSS/iCal/whois/rdap generates \[specified ID\] (success)/\[specified ID\]Failure (failure). WebSocket generates \[specified ID\]Open/\[specified ID\] (reception)/\[specified ID\]Reconnect/\[specified ID\]Close/\[specified ID\]Failure.<br />
  Example: For --async=OnExample, HTTP/RSS/iCal/whois/rdap→OnExample/OnExampleFailure, WebSocket→OnExampleOpen/OnExample/OnExampleReconnect/OnExampleClose/OnExampleFailure<br />
  However, SSLInfo events ([OnExecuteHTTPSSLInfo](../../shiori-event/other-communication/OnExecuteHTTPSSLInfo.md)/[OnExecuteRSS_SSLInfo](../../shiori-event/other-communication/OnExecuteRSS_SSLInfo.md)/[OnExecuteICal_SSLInfo](../../shiori-event/other-communication/OnExecuteICal_SSLInfo.md)/[OnExecuteRDAP_SSLInfo](../../shiori-event/other-communication/OnExecuteRDAP_SSLInfo.md)/[OnExecuteWebSocket_SSLInfo](../../shiori-event/other-communication/OnExecuteWebSocket_SSLInfo.md)) are excluded and are always notified with the event names above, even if an ID starting with On is specified.<br />
  To temporarily suspend Sakura Script processing, specify --sync instead (not applicable to WebSocket).
- **--authorization=Authorization request header value \[2.6.37\]**: Sets the Authorization header in advance when it is required, as with OAuth.
- **--cookie=cookie data**: Specifies Cookie data; if necessary, specify the value of Reference5 from OnExecuteHTTPComplete as is.
- **--content-type=(multipart/form-data | application/x-www-form-urlencoded | any other value)**: http-post only. Specifies the format used to send parameters specified with param.<br />
  Defaults to application/x-www-form-urlencoded if omitted.<br />
  Note that some formats impose restrictions on how param is written.<br />
  As of \[2.6.37\], this information is reflected directly in the Content-Type request header.
- **--expand or --expand=number of days \[2.8.90\]**: ical-get/ical-post only. See [iCal filtering options](bang-execute-ical-post-URL.note.md).<br />
  Expands RRULE recurrences and returns one item per occurrence. If a number of days is specified, it sets the period length when --to is omitted (default: 30 days).
- **--file=filename**: Specifies the name under which retrieved data is saved. It is saved to \[executing ghost's folder\]/ghost/master/var/filename.<br />
  If omitted, the portion after the last `/` in the URL (excluding `?` or `#` and everything after it) is used as the filename. If that portion is empty, `index.html` is used. For rss/ical, the file is temporary and does not remain in the var folder.
- **--from=yyyymmdd \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The start date of the period for returned events. Defaults to the current day.<br />
  \[2.8.92\] For rss-get/rss-post, the lower bound for the update date and time of returned items (from 0:00 on that day). No lower bound if omitted.
- **--header=SomeHeader: request header value \[2.6.40\]**: Sets a request header with an arbitrary name. The colon separating the name and value is required.<br />
  This overwrites header information provided by SSP, so ensure that the specifications do not conflict.
- **--http3 \[2.9.47\]**: Connects using HTTP/3 (QUIC). Takes no value; HTTP/3 is not used by default (HTTP/1.1 is used, or HTTP/2 if the server selects it). This is an explicit option for compatibility and is suited to infrequent communications such as ghost updates. QUIC is used only for hosts whose DNS HTTPS record (RFC 9460) has h3 in alpn (Windows 11 or later). If the record is absent, h3 is not advertised, the query fails, an IP address is specified, or Windows 10 or earlier is used, communication uses HTTP/2 or HTTP/1.1 without trying QUIC. If a QUIC connection fails before the request is sent, it also continues with HTTP/2 or HTTP/1.1.<br />
- **--http3-only \[2.9.47\]**: Connects using HTTP/3 (QUIC) only, without checking DNS HTTPS records. Takes no value. HTTP/3 can be used with servers that have no HTTPS record, servers specified by IP address, and Windows 10. If a QUIC connection fails, the operation fails without switching to HTTP/2 or HTTP/1.1. Connections that cannot use QUIC, such as those configured to use a proxy, `http://`, and WebSocket, also fail. If specified with `--http3`, this option takes precedence.<br />
  If a QUIC connection cannot be established because UDP is blocked, the QUIC handshake fails, or for another reason, retrieval continues over TCP (HTTP/2 or HTTP/1.1) only if the request has not yet been sent. HTTP/3 is not attempted again for that server (host and port) until SSP exits. Failures after the request is sent do not trigger a switch; normal retry behavior applies.<br />
  This is ignored and HTTP/3 is not used when SOCKS or a proxy is configured, for WebSocket, or for http (without TLS). Because QUIC uses UDP, if a firewall blocks UDP, the first connection waits several seconds before switching to TCP.
- **--info \[2.9.47\]**: Notifies transfer information for each retrieval (status code, redirects, elapsed time, received size, and so on, using the same names as cURL `-w` variables). Takes no value. Notifications use [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md) for HTTP, [OnExecuteRSS_Info](../../shiori-event/other-communication/OnExecuteRSS_Info.md) for RSS, [OnExecuteICal_Info](../../shiori-event/other-communication/OnExecuteICal_Info.md) for iCal, [OnExecuteRDAP_Info](../../shiori-event/other-communication/OnExecuteRDAP_Info.md) for rdap-get \[2.9.53\], and [OnExecuteWebSocket_Info](../../shiori-event/other-communication/OnExecuteWebSocket_Info.md) for WebSocket. No notification is sent if omitted.<br />
  Notifications are sent on both success and failure, immediately after SSLInfo events and before Complete or Failure. The event name does not change even if an ID starting with On is specified with --async or --sync.
- **--insecure \[2.7.34\]**: Skips TLS certificate verification.
- **--ipv4 \[2.9.51\]**: Connects using only IPv4 addresses obtained by name resolution (the same as cURL `-4`). Takes no value. If no IPv4 address is available, the operation fails without switching to IPv6. Takes precedence over SSP settings (IPv4/IPv6 preference). If specified with `--ipv6`, the last option takes effect.<br />
  Also applies to HTTP/3 (`--http3` and `--http3-only`) connections. When a proxy is configured, it applies to the connection to the proxy (with an HTTP proxy, the proxy resolves the destination name). The address used can be checked in `remote_ip` in [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md) (when `--info` is specified).
- **--ipv6 \[2.9.51\]**: Connects using only IPv6 addresses obtained by name resolution (the same as cURL `-6`). Takes no value. If no IPv6 address is available, the operation fails without switching to IPv4. Otherwise, behaves like `--ipv4`.
- **--keep-error-body \[2.9.47\]**: Also retrieves error response bodies (responses with statuses other than 200, 202, or 203, such as 4xx and 5xx) through the same path as successful responses. The body goes to the specified file if --file is used, or to memory (Reference3) if --nofile is used. This applies to both --sync and --async.<br />
  If omitted, error response bodies are read and discarded without being saved. As of \[2.9.47\], they are no longer saved with --async either (earlier versions always saved error response bodies with --async). Ghosts that use error response bodies should specify this option.<br />
  When specified with --file, the error response body replaces the previous contents of that file. Use --nofile if you only want to inspect the body.<br />
  Handling of redirects (3xx), authentication (401), and responses without bodies (HEAD, 204, 304) does not change. Reference4 (status number) and Reference6 (response headers) in [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md) are populated regardless of this option. Does not apply to WebSocket.
- **--limit=number of items \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  Maximum number of events to return. Defaults to 200; specify 0 for no limit.<br />
  If only --limit is specified, period mode is used with the current day as the start date. If none of --from, --to, --expand, or --limit is specified, there is no limit on the number of items (all are returned).<br />
  \[2.8.92\] For rss-get/rss-post, only when specified, results are limited to that number in newest-first order. If omitted or set to 0, there is no limit; specifying only --limit does not filter by period.
- **--log=filename**: Logs all communication with the server. Primarily for debugging during development.
- **--nodescript**: Does not display the online indicator or download status.
- **--nofile=parameter (character encoding) \[2.5.77\]**: Expands retrieved data in memory without creating a temporary file and stores it in the event's Reference3.<br />
  The parameter specifies the character encoding used to interpret the retrieved data. If omitted, UTF-8 is assumed.<br />
  Because Reference values cannot contain line breaks, line break codes are converted to byte value 1.<br />
  The maximum retrievable size is 128KB.<br />
  \[2.8.90\] This option is ignored for rss-get/rss-post and ical-get/ical-post because a file is required for parsing.
- **--no-cache \[2.7.34\]**: Specifies Cache-Control: no-cache to discourage cache use.
- **--param=parameter**: Specifies a get/post/put parameter. Can be specified multiple times.<br />
  For multipart/form-data:<br />
  　Repeat --param=field name=data as many times as needed.<br />
  　Example: --param=message_body=data<br />
  For application/x-www-form-urlencoded:<br />
  　When --param=field name=data is repeated as many times as needed, all entries are joined with & and sent to the server.<br />
  　Otherwise, all entries are joined with line breaks (CRLF) and sent to the server (for backward compatibility).<br />
  For other content-type values:<br />
  　If multiple entries are defined, all are joined with line breaks (CRLF) and sent to the server.
- **--param-charset=character encoding**: Specifies the character encoding, such as Shift_JIS, EUC-JP, or UTF-8. Defaults to UTF-8.
- **--param-input-file=filename \[2.6.40\]**: Specifies a file containing data to send when the data is too large to specify with --param.<br />
  If the path is not absolute, it is interpreted relative to \[executing ghost's folder\]/ghost/master/.<br />
  Do not specify --param at the same time.<br />
  The contents are generally not examined, so the caller is responsible for character encoding and other encoding.<br />
  However, for multipart/form-data only, the first line is read and interpreted as the separator between fields.<br />
  The specified file path must be under SSP's control (at or below the location of SSP.exe, or under a folder specified for enumerating ghosts and similar items).
- **--progress-notify \[2.6.44\]**: During downloads, notifies the [OnExecuteHTTPProgress](../../shiori-event/other-communication/OnExecuteHTTPProgress.md) event ([OnExecuteICalProgress](../../shiori-event/other-communication/OnExecuteICalProgress.md) \[2.8.90\] for ical-get/ical-post), or, if the event ID starts with On, an event with Progress appended.<br />
  If an ID starting with On is specified, the SHIORI event \[specified ID\]Progress occurs instead of the above.<br />
  Example: For --async=OnExample, OnExampleProgress<br />
  Download speed decreases because event notifications are processed throughout the download.<br />
  Note that when outputting to a file, the file is also temporarily closed for each event notification and reopened after receiving the response, further reducing download speed.
- **--server=server \[2.9.53\]**: whois-get/rdap-get only. Specifies the server to query.<br />
  For [whois-get](bang-execute-whois-get-query.md), the whois server hostname or IP address (`whois.example.net`, `whois.example.net:4343`, or `[2001:db8::1]:43`). Only the specified server is queried; referrals in the response are not followed. If omitted, lookup starts from IANA.<br />
  For [rdap-get](bang-execute-rdap-get-query.md), the RDAP base URL (`https://rdap.example.net/`) or hostname (https if no scheme is specified). If omitted, a server is selected from the IANA bootstrap.
- **--streaming or --streaming=type \[2.8.14\]**: Specifies streaming processing for HTTP requests. Use --streaming=sse for Server-Sent Events, or --streaming=text for newline-delimited streaming (such as NDJSON).<br />
  If --streaming is specified without a type, streaming is handled according to the Content-Type of the server response.<br />
  Received data is notified through the [OnExecuteHTTPStreaming](../../shiori-event/other-communication/OnExecuteHTTPStreaming.md) event or, if the event ID starts with On, an event with Streaming appended, such as OnHogehogeStreaming.
- **--sync=identification ID \[2.6.44\]**: Behaves like --async, except that Sakura Script execution is temporarily stopped while waiting for processing.
- **--timeout=seconds**: Specifies how long to wait for a response (not the time required for downloading). Maximum 300 seconds. Defaults to 10 seconds (30 seconds for WebSocket).<br />
  If no response is received within the specified time, the SHIORI event "OnExecuteHTTPFailure" is notified with "timeout" in Reference4.<br />
  For whois-get \[2.9.53\], this is the timeout for the connection and for each receive operation (15 seconds by default).
- **--to=yyyymmdd \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The end date of the period for returned events (inclusive).<br />
  \[2.8.92\] For rss-get/rss-post, the upper bound for the update date and time of returned items (through the end of that day). No upper bound if omitted.
- **--websocket-protocol=Sec-Websocket-Protocol \[2.8.08\]**: Specifies the Sec-Websocket-Protocol header used for WebSocket connections. If omitted, the header itself is not sent.
