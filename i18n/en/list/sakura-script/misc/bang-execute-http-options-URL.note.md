# http/rss/ical/websocket options

- **--accept=Accept request header contents \[2.7.34\]**: Specifies the Accept header, which specifies the acceptable Content-Type formats.
- **--accept-language=Accept-Language request header contents \[2.7.34\]**: Specifies the Accept-Language header to control internationalization behavior.
- **--async=identification ID**: Continues executing Sakura Script without waiting for the operation and notifies an event when it completes.<br />
  For HTTP, [OnExecuteHTTPComplete](../../shiori-event/other-communication/OnExecuteHTTPComplete.md) or [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md).<br />
  For RSS, [OnExecuteRSSComplete](../../shiori-event/other-communication/OnExecuteRSSComplete.md) or [OnExecuteRSSFailure](../../shiori-event/other-communication/OnExecuteRSSFailure.md).<br />
  For iCal, [OnExecuteICalComplete](../../shiori-event/other-communication/OnExecuteICalComplete.md) or [OnExecuteICalFailure](../../shiori-event/other-communication/OnExecuteICalFailure.md). \[2.8.90\]<br />
  For WebSocket, [OnExecuteWebSocketOpen](../../shiori-event/other-communication/OnExecuteWebSocketOpen.md)/[Receive](../../shiori-event/other-communication/OnExecuteWebSocketReceive.md)/[Reconnect](../../shiori-event/other-communication/OnExecuteWebSocketReconnect.md)/[Close](../../shiori-event/other-communication/OnExecuteWebSocketClose.md)/[Failure](../../shiori-event/other-communication/OnExecuteWebSocketFailure.md) occur on connection, reception, and disconnection (WebSocket always operates asynchronously, so --sync does not apply).<br />
  If the specified ID does not start with On, the events occur under the names listed above.<br />
  If the specified ID starts with On, HTTP/RSS/iCal raises \[specified ID\] (success)/\[specified ID\]Failure (failure). WebSocket raises \[specified ID\]Open/\[specified ID\] (reception)/\[specified ID\]Reconnect/\[specified ID\]Close/\[specified ID\]Failure.<br />
  Example: For --async=OnExample, HTTP/RSS/iCal→OnExample/OnExampleFailure, WebSocket→OnExampleOpen/OnExample/OnExampleReconnect/OnExampleClose/OnExampleFailure<br />
  However, SSLInfo events ([OnExecuteHTTPSSLInfo](../../shiori-event/other-communication/OnExecuteHTTPSSLInfo.md)/[OnExecuteRSS_SSLInfo](../../shiori-event/other-communication/OnExecuteRSS_SSLInfo.md)/[OnExecuteICal_SSLInfo](../../shiori-event/other-communication/OnExecuteICal_SSLInfo.md)/[OnExecuteWebSocket_SSLInfo](../../shiori-event/other-communication/OnExecuteWebSocket_SSLInfo.md)) are excluded and are always notified under the event names above, even if an ID starting with On is specified.<br />
  To pause Sakura Script execution instead, specify --sync (not applicable to WebSocket).
- **--authorization=Authorization request header contents \[2.6.37\]**: Sets the Authorization header in advance when it is required, such as for OAuth.
- **--cookie=cookie data**: Specifies Cookie data; if needed, specify the value of Reference5 from OnExecuteHTTPComplete as is.
- **--content-type=(multipart/form-data | application/x-www-form-urlencoded | any other value)**: http-post only. Specifies the format in which parameters specified by param are sent.<br />
  If omitted, application/x-www-form-urlencoded is used.<br />
  Note that some formats restrict how param can be written.<br />
  As of \[2.6.37\], this information is reflected directly in the Content-Type request header.
- **--expand or --expand=number of days \[2.8.90\]**: ical-get/ical-post only. See [iCal filtering options](bang-execute-ical-post-URL.note.md).<br />
  Expands RRULE recurrences and returns one item per occurrence. If a number of days is specified, it is used as the period length when --to is omitted (default: 30 days).
- **--file=filename**: Specifies the filename under which to save the retrieved data. It is saved to \[executing ghost's folder\]/ghost/master/var/filename.
- **--from=yyyymmdd \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The start date of the period for events to return. Defaults to the current day.<br />
  \[2.8.92\] For rss-get/rss-post, the lower bound on the update timestamp of returned items (from 00:00 on that day). If omitted, there is no lower bound.
- **--header=SomeHeader: request header contents \[2.6.40\]**: Sets a request header with an arbitrary name. The colon separating the name and contents is required.<br />
  This overrides header information provided by SSP, so take care to avoid conflicting settings.
- **--http3 \[2.9.47\]**: Connects using HTTP/3(QUIC). Takes no value. By default, HTTP/3 is not used (HTTP/1.1 is used, or HTTP/2 if selected by the server). This explicit setting is provided for compatibility and is suitable for infrequent communication, such as ghost updates. QUIC is used only for hosts whose DNS HTTPS record (RFC 9460) includes h3 in alpn (Windows 11 or later). If there is no record, h3 is not advertised, the query fails, an IP address is specified, or the system is Windows 10 or earlier, communication uses HTTP/2 or HTTP/1.1 without trying QUIC. If a QUIC connection fails before the request is sent, it also continues with HTTP/2 or HTTP/1.1.<br />
- **--http3-only \[2.9.47\]**: Connects only using HTTP/3(QUIC), without checking the DNS HTTPS record. Takes no value. HTTP/3 can be used with servers that have no HTTPS record, servers specified by IP address, and Windows 10. If a QUIC connection fails, the operation fails without switching to HTTP/2 or HTTP/1.1. Connections that cannot use QUIC, such as those using proxy settings, `http://`, or WebSocket, also fail. If specified together with `--http3`, this option takes precedence.<br />
  If a QUIC connection cannot be established, for example because UDP traffic is blocked or the QUIC handshake fails, retrieval continues over TCP (HTTP/2 or HTTP/1.1), but only if the request has not yet been sent. SSP will not attempt HTTP/3 for that server (host and port) again until it exits. Failures after the request is sent do not trigger a switch and are handled by normal retries.<br />
  This is ignored when SOCKS or proxy settings are in use, for WebSocket, and for http (without TLS); HTTP/3 is not used. Because QUIC uses UDP, if a firewall blocks UDP, the initial connection waits several seconds before switching to TCP.
- **--info \[2.9.47\]**: Reports transfer information for each retrieval (status code, redirects, elapsed time, received size, and so on, using the same names as cURL `-w` variables). Takes no value. The information is reported through [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md) for HTTP, [OnExecuteRSS_Info](../../shiori-event/other-communication/OnExecuteRSS_Info.md) for RSS, [OnExecuteICal_Info](../../shiori-event/other-communication/OnExecuteICal_Info.md) for iCal, and [OnExecuteWebSocket_Info](../../shiori-event/other-communication/OnExecuteWebSocket_Info.md) for WebSocket. No notification is sent if omitted.<br />
  The event is notified on both success and failure, immediately after SSLInfo events and before Complete or Failure. Its name does not change even if an ID starting with On is specified with --async or --sync.
- **--insecure \[2.7.34\]**: Skips TLS certificate verification.
- **--keep-error-body \[2.9.47\]**: Also captures error response bodies (responses with statuses other than 200, 202, or 203, such as 4xx or 5xx) through the same path as successful responses. If --file is specified, the body goes to that file; if --nofile is specified, it goes to memory (Reference3). This applies to both --sync and --async.<br />
  If omitted, error response bodies are read and discarded without being saved. As of \[2.9.47\], they are no longer saved with --async either (previously, --async always saved error response bodies). Ghosts that use error response bodies should specify this option.<br />
  When specified with --file, the error response body replaces the previous contents of that file. To inspect only the body, use --nofile.<br />
  The handling of redirects (3xx), authentication (401), and responses without bodies (HEAD, 204, 304) is unchanged. Reference4 (status number) and Reference6 (response headers) of [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md) are populated regardless of this option. This does not apply to WebSocket.
- **--limit=number of items \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The maximum number of events to return. Defaults to 200; specify 0 for no limit.<br />
  If only --limit is specified, period mode is used with the current day as the start date. If none of --from, --to, --expand, or --limit is specified, there is no limit on the number of items either (all items are returned).<br />
  \[2.8.92\] For rss-get/rss-post, only when specified, results are limited to that number in newest-first order. If omitted or set to 0, there is no limit, and specifying only --limit does not filter by period.
- **--log=filename**: Logs all communication with the server. Primarily for debugging during development.
- **--nodescript**: Does not display the online indicator or download progress.
- **--nofile=parameter (character encoding) \[2.5.77\]**: Expands retrieved data in memory without creating a temporary file and stores it in the event's Reference3.<br />
  The parameter specifies the character encoding used to interpret the retrieved data. If omitted, UTF-8 is assumed.<br />
  Since Reference cannot contain line breaks, line break codes are converted to byte value 1.<br />
  The maximum retrievable size is 128KB.<br />
  \[2.8.90\] This option is ignored for rss-get/rss-post and ical-get/ical-post because a file is required for parsing.
- **--no-cache \[2.7.34\]**: Specifies Cache-Control: no-cache to discourage use of cached data.
- **--param=parameter**: Specifies a get/post/put parameter. Can be specified multiple times.<br />
  For multipart/form-data:<br />
  　Repeat --param=field name=data as many times as needed.<br />
  　Example: --param=message_body=data<br />
  For application/x-www-form-urlencoded:<br />
  　When --param=field name=data is repeated as many times as needed, all entries are joined with & and sent to the server.<br />
  　Otherwise, all entries are joined with newline characters (CRLF) and sent to the server (for backward compatibility).<br />
  For other content-type values:<br />
  　If multiple entries are specified, all are joined with newline characters (CRLF) and sent to the server.
- **--param-charset=character encoding**: Specifies the character encoding, such as Shift_JIS, EUC-JP, or UTF-8. Defaults to UTF-8.
- **--param-input-file=filename \[2.6.40\]**: Specifies a file containing data to send when the data is too large to specify with the --param option.<br />
  If the specified path is not absolute, it is interpreted as relative to \[executing ghost's folder\]/ghost/master/.<br />
  Do not specify --param at the same time.<br />
  The contents are generally not interpreted, so the user is responsible for handling the character encoding and other encoding details.<br />
  However, for multipart/form-data only, the first line is read and interpreted as the boundary between fields.<br />
  The specified file path must be under SSP's control (at or below the location of SSP.exe, or under a folder designated for enumerating ghosts and similar items).
- **--progress-notify \[2.6.44\]**: During a download, notifies the [OnExecuteHTTPProgress](../../shiori-event/other-communication/OnExecuteHTTPProgress.md) event ([OnExecuteICalProgress](../../shiori-event/other-communication/OnExecuteICalProgress.md) for ical-get/ical-post \[2.8.90\]), or an event with Progress appended if the event ID starts with On.<br />
  If an ID starting with On is specified, SHIORI Event \[specified ID\]Progress occurs instead of the above.<br />
  Example: For --async=OnExample, OnExampleProgress<br />
  Download speed decreases because event notifications are processed repeatedly during the download.<br />
  Also, when outputting to a file, the file is temporarily closed for each event notification and reopened after a response is received, further reducing download speed.
- **--streaming or --streaming=type \[2.8.14\]**: Specifies streaming processing for HTTP requests. --streaming=sse uses Server-Sent Events, and --streaming=text uses newline-delimited streaming (such as NDJSON).<br />
  If --streaming is specified without a type, streaming is handled appropriately according to the Content-Type of the server response.<br />
  Received data is notified through the [OnExecuteHTTPStreaming](../../shiori-event/other-communication/OnExecuteHTTPStreaming.md) event, or, if the event ID starts with On, an event with Streaming appended, such as OnHogehogeStreaming.
- **--sync=identification ID \[2.6.44\]**: Behaves like --async, except that Sakura Script execution is paused while waiting for the operation.
- **--timeout=seconds**: Specifies how long to wait for a response (not the time required to download). Maximum: 300 seconds.<br />
  If no response is received within the specified number of seconds, the SHIORI event OnExecuteHTTPFailure is notified, with timeout in Reference4.
- **--to=yyyymmdd \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The end date of the period for events to return (inclusive).<br />
  \[2.8.92\] For rss-get/rss-post, the upper bound on the update timestamp of returned items (through the end of that day). If omitted, there is no upper bound.
- **--websocket-protocol=Sec-Websocket-Protocol \[2.8.08\]**: Specifies the Sec-Websocket-Protocol header used for WebSocket connections. If omitted, the header is not sent.
