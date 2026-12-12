# http/rss/ical/websocket options

- **--accept=Accept request header content \[2.7.34\]**: Specifies the Accept header indicating acceptable Content-Type formats.
- **--accept-language=Accept-Language request header content \[2.7.34\]**: Specifies the Accept-Language header for controlling internationalization behavior.
- **--async=identification ID**: Continues executing Sakura Script without waiting for the operation, and raises an event when it completes.<br />
  For HTTP, [OnExecuteHTTPComplete](../../shiori-event/other-communication/OnExecuteHTTPComplete.md) or [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md).<br />
  For RSS, [OnExecuteRSSComplete](../../shiori-event/other-communication/OnExecuteRSSComplete.md) or [OnExecuteRSSFailure](../../shiori-event/other-communication/OnExecuteRSSFailure.md).<br />
  For iCal, [OnExecuteICalComplete](../../shiori-event/other-communication/OnExecuteICalComplete.md) or [OnExecuteICalFailure](../../shiori-event/other-communication/OnExecuteICalFailure.md). \[2.8.90\]<br />
  For WebSocket, [OnExecuteWebSocketOpen](../../shiori-event/other-communication/OnExecuteWebSocketOpen.md)/[Receive](../../shiori-event/other-communication/OnExecuteWebSocketReceive.md)/[Reconnect](../../shiori-event/other-communication/OnExecuteWebSocketReconnect.md)/[Close](../../shiori-event/other-communication/OnExecuteWebSocketClose.md)/[Failure](../../shiori-event/other-communication/OnExecuteWebSocketFailure.md) occur on connection, receipt, and disconnection (WebSocket always operates asynchronously, so --sync cannot be used).<br />
  If the specified ID does not start with On, the events occur with the names shown above.<br />
  If the specified ID starts with On, HTTP/RSS/iCal raise \[specified ID\] (success)/\[specified ID\]Failure (failure). WebSocket raises \[specified ID\]Open/\[specified ID\] (receipt)/\[specified ID\]Reconnect/\[specified ID\]Close/\[specified ID\]Failure.<br />
  Example: With --async=OnExample, HTTP/RSS/iCal→OnExample/OnExampleFailure, WebSocket→OnExampleOpen/OnExample/OnExampleReconnect/OnExampleClose/OnExampleFailure<br />
  However, SSLInfo events ([OnExecuteHTTPSSLInfo](../../shiori-event/other-communication/OnExecuteHTTPSSLInfo.md)/[OnExecuteRSS_SSLInfo](../../shiori-event/other-communication/OnExecuteRSS_SSLInfo.md)/[OnExecuteICal_SSLInfo](../../shiori-event/other-communication/OnExecuteICal_SSLInfo.md)/[OnExecuteWebSocket_SSLInfo](../../shiori-event/other-communication/OnExecuteWebSocket_SSLInfo.md)) are excluded and always use the event names shown above, even if the specified ID starts with On.<br />
  To pause Sakura Script execution instead, specify --sync (not applicable to WebSocket).
- **--authorization=Authorization request header content \[2.6.37\]**: Sets the Authorization header in advance when it is required, such as for OAuth.
- **--cookie=cookie data**: Specifies Cookie data; if needed, pass the value of Reference5 from OnExecuteHTTPComplete unchanged.
- **--content-type=(multipart/form-data | application/x-www-form-urlencoded | any other value)**: http-post only. Specifies the format in which param parameters are sent.<br />
  Defaults to application/x-www-form-urlencoded if omitted.<br />
  Note that some formats impose restrictions on how param is written.<br />
  From \[2.6.37\], this information is reflected directly in the Content-Type request header.
- **--expand or --expand=number of days \[2.8.90\]**: ical-get/ical-post only. See [iCal filtering options](bang-execute-ical-post-URL.note.md).<br />
  Expands RRULE recurrences and returns one entry per occurrence. If a number of days is specified, it becomes the period length when --to is omitted (default: 30 days).
- **--file=filename**: Specifies the filename under which to save the retrieved data. It is saved to \[executing ghost's folder\]/ghost/master/var/filename.
- **--from=yyyymmdd \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The start date of the period for returned events. Defaults to today.<br />
  \[2.8.92\] For rss-get/rss-post, the lower bound on the update time of returned items (from 00:00 on that day). No lower bound if omitted.
- **--header=SomeHeader: request header content \[2.6.40\]**: Sets a request header with an arbitrary name. The colon separating the name and content is required.<br />
  This overwrites header information supplied by SSP, so ensure that the settings do not conflict.
- **--http3 \[2.9.47\]**: Connects using HTTP/3 (QUIC). This option takes no value. By default, HTTP/3 is not used (HTTP/1.1 is used, or HTTP/2 if the server selects it). This is an explicit opt-in for compatibility and is suitable for infrequent communication, such as ghost updates.<br />
  If a QUIC connection cannot be established because UDP is blocked, the QUIC handshake fails, or for another reason, retrieval continues over TCP (HTTP/2 or HTTP/1.1), but only if the request has not yet been sent. SSP will not attempt HTTP/3 again for that server (host and port) until SSP exits. Failures after the request is sent do not trigger a switch; normal retries are used instead.<br />
  Ignored when SOCKS or a proxy is configured, for WebSocket, and for http (without TLS); HTTP/3 is not used in these cases. QUIC uses UDP, so if a firewall blocks UDP, the first connection waits a few seconds before switching to TCP.
- **--info \[2.9.47\]**: Reports transfer information for each retrieval (status code, redirects, elapsed time, received size, etc.; names match cURL's `-w` variables). This option takes no value. The information is reported through [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md) for HTTP, [OnExecuteRSS_Info](../../shiori-event/other-communication/OnExecuteRSS_Info.md) for RSS, [OnExecuteICal_Info](../../shiori-event/other-communication/OnExecuteICal_Info.md) for iCal, and [OnExecuteWebSocket_Info](../../shiori-event/other-communication/OnExecuteWebSocket_Info.md) for WebSocket. No notification is sent if omitted.<br />
  The event is raised on both success and failure, immediately after SSLInfo events and before Complete or Failure. Its name does not change even if an ID starting with On is specified with --async or --sync.
- **--insecure \[2.7.34\]**: Skips TLS certificate verification.
- **--keep-error-body \[2.9.47\]**: Also processes the body of an error response (such as 4xx or 5xx, or any response with a status other than 200, 202, or 203) through the same path as a successful response. If --file is specified, it goes into that file; if --nofile is specified, it goes into memory (Reference3). This applies to both --sync and --async.<br />
  If omitted, the error response body is read and discarded without saving it. Since \[2.9.47\], it is no longer saved with --async either (previously, --async always saved error response bodies). Ghosts that use error response bodies should specify this option.<br />
  When specified with --file, the error response body replaces the previous contents of that file. Use --nofile if only the body is needed.<br />
  Handling of redirects (3xx), authentication (401), and responses without a body (HEAD, 204, 304) is unchanged. Reference4 (status code) and Reference6 (response headers) of [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md) are populated whether or not this option is specified. This does not apply to WebSocket.
- **--limit=number of entries \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The maximum number of events to return. Defaults to 200; specify 0 for no limit.<br />
  If only --limit is specified, period mode is used with today as the start date. If none of --from, --to, --expand, or --limit is specified, there is no limit on the number of entries (all are returned).<br />
  \[2.8.92\] For rss-get/rss-post, only when specified, results are limited to that number, newest first. Omission or 0 means no limit, and specifying --limit alone does not filter by period.
- **--log=filename**: Logs all communication with the server. Primarily for debugging during development.
- **--nodescript**: Does not display the online status or download progress.
- **--nofile=parameter (character encoding) \[2.5.77\]**: Loads retrieved data into memory without creating a temporary file and stores it in the event's Reference3.<br />
  The parameter specifies the character encoding in which to interpret the retrieved data. If omitted, UTF-8 is assumed.<br />
  References cannot contain line breaks, so newline codes are converted to byte value 1.<br />
  The maximum retrievable size is 128KB.<br />
  \[2.8.90\] This option is ignored for rss-get/rss-post and ical-get/ical-post because they require a file for parsing.
- **--no-cache \[2.7.34\]**: Specifies Cache-Control: no-cache to discourage cache use.
- **--param=parameter**: Specifies a get/post/put parameter. May be specified multiple times.<br />
  For multipart/form-data:<br />
  　Repeat --param=field name=data as many times as needed.<br />
  　Example: --param=message_body=data<br />
  For application/x-www-form-urlencoded:<br />
  　When --param=field name=data is repeated as many times as needed, all entries are joined with & and sent to the server.<br />
  　Otherwise, all entries are joined with newline characters (CRLF) and sent to the server (for backward compatibility).<br />
  For other content-type values:<br />
  　When multiple entries are defined, all are joined with newline characters (CRLF) and sent to the server.
- **--param-charset=character encoding**: Specifies the character encoding, such as Shift_JIS, EUC-JP, or UTF-8. Defaults to UTF-8.
- **--param-input-file=filename \[2.6.40\]**: Specifies a file containing data to send when the data is too large to specify using the --param option.<br />
  If the path is not absolute, it is interpreted as relative to \[executing ghost's folder\]/ghost/master/.<br />
  Do not specify --param at the same time.<br />
  The contents are generally not interpreted, so the caller is responsible for handling character encoding and other encoding.<br />
  However, for multipart/form-data only, the first line is read and interpreted as the boundary between fields.<br />
  The specified file path must be under SSP's control (at or below the location of SSP.exe, or under a folder configured for enumerating ghosts, etc.).
- **--progress-notify \[2.6.44\]**: During a download, raises the [OnExecuteHTTPProgress](../../shiori-event/other-communication/OnExecuteHTTPProgress.md) event ([OnExecuteICalProgress](../../shiori-event/other-communication/OnExecuteICalProgress.md) \[2.8.90\] for ical-get/ical-post), or an event with Progress appended to the event ID if it starts with On.<br />
  If an ID starting with On is specified, the SHIORI event \[specified ID\]Progress is raised instead.<br />
  Example: With --async=OnExample, OnExampleProgress<br />
  Download speed decreases because event notifications are processed throughout the download.<br />
  Also, when outputting to a file, the file is temporarily closed for each event notification and reopened after receiving the response, further reducing download speed.
- **--streaming or --streaming=type \[2.8.14\]**: Specifies streaming processing for HTTP requests. --streaming=sse enables Server-Sent Events; --streaming=text enables newline-delimited streaming (such as NDJSON).<br />
  If --streaming is specified without a type, streaming is handled according to the Content-Type of the server's response.<br />
  Received data is reported through the [OnExecuteHTTPStreaming](../../shiori-event/other-communication/OnExecuteHTTPStreaming.md) event, or through an event with Streaming appended to the event ID if it starts with On, such as OnHogehogeStreaming.
- **--sync=identification ID \[2.6.44\]**: Behaves like --async, except that Sakura Script execution is paused while waiting for the operation.
- **--timeout=number of seconds**: Specifies how long to wait for a response (not the time required for the download). Maximum: 300 seconds.<br />
  If no response is received within the specified time, the SHIORI event OnExecuteHTTPFailure is raised with timeout in Reference4.
- **--to=yyyymmdd \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The end date of the period for returned events (inclusive).<br />
  \[2.8.92\] For rss-get/rss-post, the upper bound on the update time of returned items (through the end of that day). No upper bound if omitted.
- **--websocket-protocol=Sec-Websocket-Protocol \[2.8.08\]**: Specifies the Sec-Websocket-Protocol header used for a WebSocket connection. If omitted, the header is not sent.
