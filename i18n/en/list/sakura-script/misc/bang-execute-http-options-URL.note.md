# http/rss/ical/websocket options

- **--accept=Accept request header value \[2.7.34\]**: Specifies the Accept header, which indicates the Content-Type formats that can be received.
- **--accept-language=Accept-Language request header value \[2.7.34\]**: Specifies the Accept-Language header used to control internationalization-related behavior.
- **--async=identification ID**: Continues executing Sakura Script without waiting for the operation, and notifies an event when it completes.<br />
  For HTTP, this is [OnExecuteHTTPComplete](../../shiori-event/other-communication/OnExecuteHTTPComplete.md) or [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md).<br />
  For RSS, this is [OnExecuteRSSComplete](../../shiori-event/other-communication/OnExecuteRSSComplete.md) or [OnExecuteRSSFailure](../../shiori-event/other-communication/OnExecuteRSSFailure.md).<br />
  For iCal, this is [OnExecuteICalComplete](../../shiori-event/other-communication/OnExecuteICalComplete.md) or [OnExecuteICalFailure](../../shiori-event/other-communication/OnExecuteICalFailure.md). \[2.8.90\]<br />
  For WebSocket, [OnExecuteWebSocketOpen](../../shiori-event/other-communication/OnExecuteWebSocketOpen.md)/[Receive](../../shiori-event/other-communication/OnExecuteWebSocketReceive.md)/[Reconnect](../../shiori-event/other-communication/OnExecuteWebSocketReconnect.md)/[Close](../../shiori-event/other-communication/OnExecuteWebSocketClose.md)/[Failure](../../shiori-event/other-communication/OnExecuteWebSocketFailure.md) occurs on connection, reception, and disconnection (WebSocket always operates asynchronously, so --sync cannot be applied).<br />
  If the specified ID does not start with On, the events occur with the names listed above.<br />
  If the specified ID starts with On, HTTP/RSS/iCal generates \[specified ID\] (success) or \[specified ID\]Failure (failure). WebSocket generates \[specified ID\]Open/\[specified ID\] (reception)/\[specified ID\]Reconnect/\[specified ID\]Close/\[specified ID\]Failure.<br />
  Example: For --async=OnExample, HTTP/RSS/iCal→OnExample/OnExampleFailure, WebSocket→OnExampleOpen/OnExample/OnExampleReconnect/OnExampleClose/OnExampleFailure<br />
  However, SSLInfo events ([OnExecuteHTTPSSLInfo](../../shiori-event/other-communication/OnExecuteHTTPSSLInfo.md)/[OnExecuteRSS_SSLInfo](../../shiori-event/other-communication/OnExecuteRSS_SSLInfo.md)/[OnExecuteICal_SSLInfo](../../shiori-event/other-communication/OnExecuteICal_SSLInfo.md)/[OnExecuteWebSocket_SSLInfo](../../shiori-event/other-communication/OnExecuteWebSocket_SSLInfo.md)) are excluded and always use the event names above, even if the specified ID starts with On.<br />
  To suspend Sakura Script execution temporarily, specify --sync instead (not applicable to WebSocket).
- **--authorization=Authorization request header value \[2.6.37\]**: Sets the Authorization header in advance when it is required, such as for OAuth.
- **--cookie=cookie data**: Specifies the Cookie data, using the value of Reference5 from OnExecuteHTTPComplete as is if needed.
- **--content-type=(multipart/form-data | application/x-www-form-urlencoded | any other value)**: http-post only. Specifies the format in which parameters specified by param are sent.<br />
  Defaults to application/x-www-form-urlencoded if omitted.<br />
  Note that some formats impose restrictions on how param is written.<br />
  As of \[2.6.37\], this information is reflected directly in the Content-Type request header.
- **--expand or --expand=number of days \[2.8.90\]**: ical-get/ical-post only. See [iCal filtering options](bang-execute-ical-post-URL.note.md).<br />
  Expands RRULE recurrences and returns one entry per occurrence. If a number of days is specified, it determines the period length when --to is omitted (default: 30 days).
- **--file=filename**: Specifies the filename under which to save the retrieved data. It is saved to \[executing ghost's folder\]/ghost/master/var/filename.
- **--from=yyyymmdd \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The start date of the period for events to return. Defaults to the current day.<br />
  \[2.8.92\] For rss-get/rss-post, this is the lower bound on the update date and time of returned items (from 00:00 on that day). There is no lower bound if omitted.
- **--header=SomeHeader: request header value \[2.6.40\]**: Sets a request header with an arbitrary name. The colon separating the name and value is required.<br />
  This overwrites header information provided by SSP, so ensure that the settings do not conflict.
- **--http3 \[2.9.47\]**: Connects using HTTP/3(QUIC). Takes no value; by default HTTP/3 is not used (HTTP/1.1 is used, or HTTP/2 if the server selects it). This is an explicit setting for compatibility and is suited to infrequent communication such as ghost updates. QUIC is used only for hosts whose DNS HTTPS record (RFC 9460) includes h3 in alpn (Windows 11 and later). If the record is absent, h3 is not advertised, the lookup fails, an IP address is specified, or the system is Windows 10 or earlier, communication uses HTTP/2 or HTTP/1.1 without attempting QUIC. If a QUIC connection fails before the request is sent, communication also continues over HTTP/2 or HTTP/1.1.<br />
  If a QUIC connection cannot be established because UDP is blocked, the QUIC handshake fails, or for similar reasons, retrieval continues over TCP (HTTP/2 or HTTP/1.1) only if the request has not yet been sent. SSP will not attempt HTTP/3 again for that server (host and port) until it exits. Failures after the request is sent do not trigger a switch; normal retries apply instead.<br />
  Ignored when SOCKS or a proxy is configured, for WebSocket, and for http (without TLS); HTTP/3 is not used in these cases. Because QUIC uses UDP, a firewall blocking UDP causes a wait of several seconds on the first connection before switching to TCP.
- **--info \[2.9.47\]**: Reports transfer information for each retrieval (status code, redirects, elapsed time, received size, etc.; the names match cURL `-w` variables). Takes no value. The information is reported through [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md) for HTTP, [OnExecuteRSS_Info](../../shiori-event/other-communication/OnExecuteRSS_Info.md) for RSS, [OnExecuteICal_Info](../../shiori-event/other-communication/OnExecuteICal_Info.md) for iCal, and [OnExecuteWebSocket_Info](../../shiori-event/other-communication/OnExecuteWebSocket_Info.md) for WebSocket. No notification is sent if omitted.<br />
  The event is sent on both success and failure, immediately after the SSLInfo event and before Complete or Failure. Its name does not change even if an ID starting with On is specified with --async or --sync.
- **--insecure \[2.7.34\]**: Skips TLS certificate verification.
- **--keep-error-body \[2.9.47\]**: Also loads error response bodies (responses with a status other than 200, 202, or 203, such as 4xx or 5xx) through the same path as successful responses. If --file is specified, the body goes into that file; if --nofile is specified, it goes into memory (Reference3). This is the same for both --sync and --async.<br />
  If omitted, error response bodies are read and discarded without being saved. As of \[2.9.47\], they are no longer saved with --async either (previously, --async always saved error response bodies). Ghosts that use error response bodies should specify this option.<br />
  When specified with --file, the error response body replaces the previous contents of that file. Use --nofile if only the body is needed.<br />
  The handling of redirects (3xx), authentication (401), and responses without a body (HEAD, 204, 304) does not change. Reference4 (status number) and Reference6 (response headers) of [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md) are populated regardless of whether this option is specified. This does not apply to WebSocket.
- **--limit=number of entries \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The maximum number of events to return. Defaults to 200; specify 0 for no limit.<br />
  If only --limit is specified, period mode is used with the current day as the start date. If none of --from, --to, --expand, or --limit is specified, there is no limit on the number of entries either (all entries are returned).<br />
  \[2.8.92\] For rss-get/rss-post, only if specified, limits the results to that number in newest-first order. Omission or 0 means no limit, and specifying only --limit does not filter by period.
- **--log=filename**: Logs all communication with the server. Intended mainly for debugging during development.
- **--nodescript**: Does not display the online indicator or download progress.
- **--nofile=parameter (character encoding) \[2.5.77\]**: Loads retrieved data into memory without creating a temporary file and stores it in Reference3 of the event.<br />
  The parameter specifies the character encoding used to interpret the retrieved data. If omitted, UTF-8 is assumed.<br />
  Since Reference cannot contain line breaks, line breaks are converted to byte value 1.<br />
  The maximum retrieval size is 128KB.<br />
  \[2.8.90\] This option is ignored for rss-get/rss-post and ical-get/ical-post because a file is required for parsing.
- **--no-cache \[2.7.34\]**: Specifies Cache-Control: no-cache to suppress cache use.
- **--param=parameter**: Specifies a get/post/put parameter. Can be specified multiple times.<br />
  For multipart/form-data:<br />
  　Repeat --param=field name=data as many times as needed.<br />
  　Example: --param=message_body=data<br />
  For application/x-www-form-urlencoded:<br />
  　When --param=field name=data is repeated as many times as needed, all entries are joined with & and sent to the server.<br />
  　Otherwise, all entries are joined with line breaks (CRLF) and sent to the server (legacy compatibility behavior).<br />
  For other content-type values:<br />
  　If multiple entries are specified, they are all joined with line breaks (CRLF) and sent to the server.
- **--param-charset=character encoding**: Specifies the character encoding, such as Shift_JIS, EUC-JP, or UTF-8. Defaults to UTF-8.
- **--param-input-file=filename \[2.6.40\]**: Specifies a file containing data to send when the data is too large to specify with --param.<br />
  If the specified path is not absolute, it is interpreted relative to \[executing ghost's folder\]/ghost/master/.<br />
  Do not specify --param at the same time.<br />
  The contents are generally not interpreted, so the caller is responsible for handling character encoding and other encoding.<br />
  However, for multipart/form-data only, the first line is read and interpreted as the separator between fields.<br />
  The specified file path must be under SSP's control (within the directory containing SSP.exe or a folder designated for enumerating ghosts and the like).
- **--progress-notify \[2.6.44\]**: During a download, notifies the [OnExecuteHTTPProgress](../../shiori-event/other-communication/OnExecuteHTTPProgress.md) event ([OnExecuteICalProgress](../../shiori-event/other-communication/OnExecuteICalProgress.md) for ical-get/ical-post \[2.8.90\]), or, if the event ID starts with On, an event with Progress appended to it.<br />
  If an ID starting with On is specified, the SHIORI event \[specified ID\]Progress occurs instead of the above.<br />
  Example: For --async=OnExample, OnExampleProgress<br />
  Download speed decreases because event notifications are processed throughout the download.<br />
  Note that when outputting to a file, the file is also closed temporarily for each event notification and reopened after a response is received, further reducing download speed.
- **--streaming or --streaming=type \[2.8.14\]**: Specifies streaming processing for HTTP requests. --streaming=sse selects Server-Sent Events; --streaming=text selects newline-delimited streaming (such as NDJSON).<br />
  If --streaming is specified without a type, streaming is handled according to the Content-Type of the server response.<br />
  Received data is reported through the [OnExecuteHTTPStreaming](../../shiori-event/other-communication/OnExecuteHTTPStreaming.md) event, or, if the event ID starts with On, an event with Streaming appended, such as OnHogehogeStreaming.
- **--sync=identification ID \[2.6.44\]**: Behaves the same as --async, except that Sakura Script execution is suspended while waiting for the operation.
- **--timeout=seconds**: Specifies how long to wait for a response (not the time required for the download). Maximum: 300 seconds.<br />
  If no response is received within the specified time, the SHIORI event OnExecuteHTTPFailure is notified with "timeout" in Reference4.
- **--to=yyyymmdd \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The end date of the period for events to return (inclusive).<br />
  \[2.8.92\] For rss-get/rss-post, this is the upper bound on the update date and time of returned items (through the end of that day). There is no upper bound if omitted.
- **--websocket-protocol=Sec-Websocket-Protocol \[2.8.08\]**: Specifies the Sec-Websocket-Protocol header used for a WebSocket connection. If omitted, the header itself is not sent.
