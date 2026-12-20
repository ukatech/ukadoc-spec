# http/rss/ical/websocket options

- **--accept=Accept request header content \[2.7.34\]**: Specifies the Accept header, which identifies the acceptable Content-Type formats.
- **--accept-language=Accept-Language request header content \[2.7.34\]**: Specifies the Accept-Language header to control internationalization behavior.
- **--async=identifier ID**: Continues executing Sakura Script without waiting for the operation, and notifies an event when it completes.<br />
  For HTTP, this is [OnExecuteHTTPComplete](../../shiori-event/other-communication/OnExecuteHTTPComplete.md) or [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md).<br />
  For RSS, this is [OnExecuteRSSComplete](../../shiori-event/other-communication/OnExecuteRSSComplete.md) or [OnExecuteRSSFailure](../../shiori-event/other-communication/OnExecuteRSSFailure.md).<br />
  For iCal, this is [OnExecuteICalComplete](../../shiori-event/other-communication/OnExecuteICalComplete.md) or [OnExecuteICalFailure](../../shiori-event/other-communication/OnExecuteICalFailure.md). \[2.8.90\]<br />
  For whois-get, this is [OnExecuteWhoisComplete](../../shiori-event/other-communication/OnExecuteWhoisComplete.md) or [OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md); for rdap-get, it is [OnExecuteRDAPComplete](../../shiori-event/other-communication/OnExecuteRDAPComplete.md) or [OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md). \[2.9.53\]<br />
  For WebSocket, [OnExecuteWebSocketOpen](../../shiori-event/other-communication/OnExecuteWebSocketOpen.md)/[Receive](../../shiori-event/other-communication/OnExecuteWebSocketReceive.md)/[Reconnect](../../shiori-event/other-communication/OnExecuteWebSocketReconnect.md)/[Close](../../shiori-event/other-communication/OnExecuteWebSocketClose.md)/[Failure](../../shiori-event/other-communication/OnExecuteWebSocketFailure.md) occur on connection, receipt, disconnection, and related transitions (--sync cannot be used because operation is always asynchronous).<br />
  If the specified ID does not start with On, the events occur with the names shown above.<br />
  If the specified ID starts with On, HTTP/RSS/iCal/whois/rdap generate \[specified ID\] (success)/\[specified ID\]Failure (failure). WebSocket generates \[specified ID\]Open/\[specified ID\] (receive)/\[specified ID\]Reconnect/\[specified ID\]Close/\[specified ID\]Failure.<br />
  Example: with --async=OnExample, HTTP/RSS/iCal/whois/rdap→OnExample/OnExampleFailure, WebSocket→OnExampleOpen/OnExample/OnExampleReconnect/OnExampleClose/OnExampleFailure<br />
  However, SSLInfo events ([OnExecuteHTTPSSLInfo](../../shiori-event/other-communication/OnExecuteHTTPSSLInfo.md)/[OnExecuteRSS_SSLInfo](../../shiori-event/other-communication/OnExecuteRSS_SSLInfo.md)/[OnExecuteICal_SSLInfo](../../shiori-event/other-communication/OnExecuteICal_SSLInfo.md)/[OnExecuteRDAP_SSLInfo](../../shiori-event/other-communication/OnExecuteRDAP_SSLInfo.md)/[OnExecuteWebSocket_SSLInfo](../../shiori-event/other-communication/OnExecuteWebSocket_SSLInfo.md)) are excluded and are always notified with the event names above, even if the ID starts with On.<br />
  To pause Sakura Script execution, specify --sync instead (not applicable to WebSocket).
- **--authorization=Authorization request header content \[2.6.37\]**: Sets the Authorization header in advance when it is required, such as for OAuth.
- **--cookie=cookie data**: Specifies Cookie data; if needed, use the value of Reference5 from OnExecuteHTTPComplete as-is.
- **--content-type=(multipart/form-data | application/x-www-form-urlencoded | any other value)**: http-post only. Specifies the format in which parameters specified by param are sent.<br />
  If omitted, application/x-www-form-urlencoded is used.<br />
  Note that some formats impose restrictions on how param is written.<br />
  As of \[2.6.37\], this information is reflected directly in the Content-Type request header.
- **--expand or --expand=number of days \[2.8.90\]**: ical-get/ical-post only. See [iCal filtering options](bang-execute-ical-post-URL.note.md).<br />
  Expands RRULE recurrences and returns one entry per occurrence. If a number of days is specified, it is the period length when --to is omitted (default: 30 days).
- **--file=file name**: Specifies the name under which to save the retrieved data. It is saved to \[executing ghost's folder\]/ghost/master/var/file name.
- **--from=yyyymmdd \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The start date of the period for returned events. Defaults to the current day.<br />
  \[2.8.92\] For rss-get/rss-post, the lower bound on the update date and time of returned items (from 00:00 on that day). There is no lower bound if omitted.
- **--header=SomeHeader: request header content \[2.6.40\]**: Sets a request header with an arbitrary name. The colon separating the name and content is required.<br />
  This overwrites header information supplied by SSP, so ensure that the values do not conflict.
- **--http3 \[2.9.47\]**: Connects using HTTP/3 (QUIC). Takes no value. HTTP/3 is not used by default (HTTP/1.1 is used, or HTTP/2 if selected by the server). This is an explicit option for compatibility and is suited to infrequent communication such as ghost updates. QUIC is used only for hosts whose DNS HTTPS record (RFC 9460) includes h3 in alpn (Windows 11 or later). If the record is absent, h3 is not advertised, the lookup fails, an IP address is specified, or Windows 10 or earlier is used, communication uses HTTP/2 or HTTP/1.1 without trying QUIC. If the QUIC connection fails, it also continues with HTTP/2 or HTTP/1.1 provided the request has not yet been sent.<br />
- **--http3-only \[2.9.47\]**: Connects using only HTTP/3 (QUIC), without checking the DNS HTTPS record. Takes no value. HTTP/3 can be used with servers that lack an HTTPS record, servers specified by IP address, and Windows 10. If the QUIC connection fails, the operation fails without switching to HTTP/2 or HTTP/1.1. Connections that cannot use QUIC, such as proxy configurations, `http://`, and WebSocket, also fail. If specified together with `--http3`, this option takes precedence.<br />
  If a QUIC connection cannot be established because UDP is blocked, the QUIC handshake fails, or for another reason, retrieval continues over TCP (HTTP/2 or HTTP/1.1) only if the request has not yet been sent. HTTP/3 is not tried again for that server (host and port) until SSP exits. Failures after the request is sent do not trigger a switch; normal retry behavior applies.<br />
  This is ignored when SOCKS or a proxy is configured, for WebSocket, and for http (without TLS); HTTP/3 is not used. Because QUIC uses UDP, if a firewall blocks UDP, the initial connection waits for several seconds before switching to TCP.
- **--info \[2.9.47\]**: For each retrieval, notifies transfer information (status code, redirects, elapsed time, received size, and so on, using the same names as cURL `-w` variables). Takes no value. Notifications use [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md) for HTTP, [OnExecuteRSS_Info](../../shiori-event/other-communication/OnExecuteRSS_Info.md) for RSS, [OnExecuteICal_Info](../../shiori-event/other-communication/OnExecuteICal_Info.md) for iCal, [OnExecuteRDAP_Info](../../shiori-event/other-communication/OnExecuteRDAP_Info.md) for rdap-get \[2.9.53\], and [OnExecuteWebSocket_Info](../../shiori-event/other-communication/OnExecuteWebSocket_Info.md) for WebSocket. No notification is sent if omitted.<br />
  Notification occurs on both success and failure, immediately after any SSLInfo event and before Complete or Failure. The event name does not change even if an ID starting with On is specified with --async or --sync.
- **--insecure \[2.7.34\]**: Skips TLS certificate verification.
- **--ipv4 \[2.9.51\]**: Connects using only IPv4 addresses obtained through name resolution (equivalent to cURL `-4`). Takes no value. If no IPv4 address is available, the operation fails without switching to IPv6. Takes precedence over SSP's settings (IPv4/IPv6 preference). If specified together with `--ipv6`, the last option takes effect.<br />
  Also applies to HTTP/3 (`--http3` and `--http3-only`) connections. When a proxy is configured, it applies to the connection to the proxy (with an HTTP proxy, the proxy resolves the destination name). The address used can be identified from `remote_ip` in [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md) (when `--info` is specified).
- **--ipv6 \[2.9.51\]**: Connects using only IPv6 addresses obtained through name resolution (equivalent to cURL `-6`). Takes no value. If no IPv6 address is available, the operation fails without switching to IPv4. Otherwise, this is the same as `--ipv4`.
- **--keep-error-body \[2.9.47\]**: Also captures the body of error responses (such as 4xx and 5xx responses, with a status other than 200, 202, or 203) through the same path as successful responses. If --file is specified, it goes to that file; if --nofile is specified, it goes into memory (Reference3). This applies equally to --sync and --async.<br />
  If omitted, error response bodies are read and discarded without being saved. Since \[2.9.47\], they are no longer saved with --async either (earlier versions of --async always saved error response bodies). Ghosts that use error response bodies should specify this option.<br />
  When specified with --file, the error response body replaces the previous contents of that file. Use --nofile if only the body is needed.<br />
  The handling of redirects (3xx), authentication (401), and responses without a body (HEAD, 204, 304) does not change. Reference4 (status number) and Reference6 (response headers) of [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md) are populated regardless of this option. It does not apply to WebSocket.
- **--limit=number of items \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The maximum number of events to return. Defaults to 200; specify 0 for no limit.<br />
  If only --limit is specified, period mode is used with the current day as the start date. If none of --from, --to, --expand, or --limit is specified, there is no limit on the number of items (all items are returned).<br />
  \[2.8.92\] For rss-get/rss-post, only when specified, limits the results to that number in newest-first order. Omission or 0 means no limit, and specifying only --limit does not restrict the period.
- **--log=file name**: Logs all communication with the server. Mainly for debugging during development.
- **--nodescript**: Does not display the online status or download progress.
- **--nofile=parameter (character encoding) \[2.5.77\]**: Loads retrieved data into memory without creating a temporary file and stores it in the event's Reference3.<br />
  The parameter specifies the character encoding used to interpret the retrieved data. If omitted, UTF-8 is assumed.<br />
  Because Reference values cannot contain line breaks, line break codes are converted to byte value 1.<br />
  The maximum retrievable size is 128KB.<br />
  \[2.8.90\] This option is ignored for rss-get/rss-post and ical-get/ical-post because they require a file for parsing.
- **--no-cache \[2.7.34\]**: Specifies Cache-Control: no-cache to discourage cache use.
- **--param=parameter**: Specifies a get/post/put parameter. May be specified multiple times.<br />
  For multipart/form-data:<br />
  　Repeat --param=field name=data as many times as needed.<br />
  　Example: --param=message_body=data<br />
  For application/x-www-form-urlencoded:<br />
  　When --param=field name=data is repeated as needed, all entries are joined with & and sent to the server.<br />
  　Otherwise, all entries are joined with line breaks (CRLF) and sent to the server (for backward compatibility).<br />
  For other content-type values:<br />
  　If multiple entries are specified, all are joined with line breaks (CRLF) and sent to the server.
- **--param-charset=character encoding**: Specifies the character encoding, such as Shift_JIS, EUC-JP, or UTF-8. Defaults to UTF-8.
- **--param-input-file=file name \[2.6.40\]**: Specifies a file containing data to send when the data is too large to specify with the --param option.<br />
  If the path is not absolute, it is interpreted relative to \[executing ghost's folder\]/ghost/master/.<br />
  Do not specify --param at the same time.<br />
  The contents are generally not interpreted, so the caller is responsible for character encoding and other encoding.<br />
  However, for multipart/form-data only, the first line is read and interpreted as the boundary between fields.<br />
  The specified file path must be under SSP's control (under the directory containing SSP.exe or a folder configured for enumerating ghosts and similar items).
- **--progress-notify \[2.6.44\]**: During a download, notifies the [OnExecuteHTTPProgress](../../shiori-event/other-communication/OnExecuteHTTPProgress.md) event ([OnExecuteICalProgress](../../shiori-event/other-communication/OnExecuteICalProgress.md) for ical-get/ical-post \[2.8.90\]), or an event with Progress appended if the event ID starts with On.<br />
  If an ID starting with On is specified, the SHIORI event \[specified ID\]Progress occurs instead of the above.<br />
  Example: with --async=OnExample, OnExampleProgress<br />
  Download speed decreases because event notifications are processed repeatedly during the download.<br />
  Note that when outputting to a file, the file is also temporarily closed for each event notification and reopened after receiving the response, further reducing download speed.
- **--server=server \[2.9.53\]**: whois-get/rdap-get only. Specifies the server to query.<br />
  For [whois-get](bang-execute-whois-get-query.md), a whois server hostname or IP address (`whois.example.net`, `whois.example.net:4343`, or `[2001:db8::1]:43`). Only the specified server is queried; referrals in the response are not followed. If omitted, referrals are followed starting from IANA.<br />
  For [rdap-get](bang-execute-rdap-get-query.md), an RDAP base URL (`https://rdap.example.net/`) or hostname (https is used if there is no scheme). If omitted, the server is selected from the IANA bootstrap.
- **--streaming or --streaming=type \[2.8.14\]**: Specifies streaming processing for HTTP requests. --streaming=sse uses Server-Sent Events, and --streaming=text uses newline-delimited streaming (such as NDJSON).<br />
  If --streaming is specified without a type, the appropriate streaming processing is used according to the Content-Type of the server response.<br />
  Received data is notified through the [OnExecuteHTTPStreaming](../../shiori-event/other-communication/OnExecuteHTTPStreaming.md) event, or an event with Streaming appended, such as OnHogehogeStreaming, if the event ID starts with On.
- **--sync=identifier ID \[2.6.44\]**: Behaves like --async, except that Sakura Script execution is paused while waiting for the operation.
- **--timeout=number of seconds**: Specifies how long to wait for a response (not the time required for the download). Maximum: 300 seconds.<br />
  If no response is received within the specified number of seconds, the SHIORI event "OnExecuteHTTPFailure" is notified and Reference4 contains "timeout".<br />
  For whois-get \[2.9.53\], this is the timeout for connection and for each individual receive operation (15 seconds if omitted).
- **--to=yyyymmdd \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The end date of the period for returned events (inclusive).<br />
  \[2.8.92\] For rss-get/rss-post, the upper bound on the update date and time of returned items (through the end of that day). There is no upper bound if omitted.
- **--websocket-protocol=Sec-Websocket-Protocol \[2.8.08\]**: Specifies the Sec-Websocket-Protocol header used for a WebSocket connection. If omitted, the header itself is not sent.
