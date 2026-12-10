# http/rss/ical/websocket options

- **--accept=Accept request header value \[2.7.34\]**: Specifies the Accept header, which indicates the accepted Content-Type formats.
- **--accept-language=Accept-Language request header value \[2.7.34\]**: Specifies the Accept-Language header for controlling internationalization-related behavior.
- **--async=identification ID**: Continues executing Sakura Script without waiting for the operation and notifies an event when it completes.<br />
  For HTTP, this is [OnExecuteHTTPComplete](../../shiori-event/other-communication/OnExecuteHTTPComplete.md) or [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md).<br />
  For RSS, this is [OnExecuteRSSComplete](../../shiori-event/other-communication/OnExecuteRSSComplete.md) or [OnExecuteRSSFailure](../../shiori-event/other-communication/OnExecuteRSSFailure.md).<br />
  For iCal, this is [OnExecuteICalComplete](../../shiori-event/other-communication/OnExecuteICalComplete.md) or [OnExecuteICalFailure](../../shiori-event/other-communication/OnExecuteICalFailure.md). \[2.8.90\]<br />
  For WebSocket, [OnExecuteWebSocketOpen](../../shiori-event/other-communication/OnExecuteWebSocketOpen.md)/[Receive](../../shiori-event/other-communication/OnExecuteWebSocketReceive.md)/[Reconnect](../../shiori-event/other-communication/OnExecuteWebSocketReconnect.md)/[Close](../../shiori-event/other-communication/OnExecuteWebSocketClose.md)/[Failure](../../shiori-event/other-communication/OnExecuteWebSocketFailure.md) events occur on connection, reception, and disconnection (WebSocket always operates asynchronously, so --sync cannot be used).<br />
  If the specified ID does not start with On, the events occur with the names shown above.<br />
  If the ID starts with On, HTTP/RSS/iCal raise \[specified ID\] (success)/\[specified ID\]Failure (failure). WebSocket raises \[specified ID\]Open/\[specified ID\] (reception)/\[specified ID\]Reconnect/\[specified ID\]Close/\[specified ID\]Failure.<br />
  Example: With --async=OnExample, HTTP/RSS/iCal→OnExample/OnExampleFailure, WebSocket→OnExampleOpen/OnExample/OnExampleReconnect/OnExampleClose/OnExampleFailure<br />
  However, SSLInfo events ([OnExecuteHTTPSSLInfo](../../shiori-event/other-communication/OnExecuteHTTPSSLInfo.md)/[OnExecuteRSS_SSLInfo](../../shiori-event/other-communication/OnExecuteRSS_SSLInfo.md)/[OnExecuteICal_SSLInfo](../../shiori-event/other-communication/OnExecuteICal_SSLInfo.md)/[OnExecuteWebSocket_SSLInfo](../../shiori-event/other-communication/OnExecuteWebSocket_SSLInfo.md)) are excluded and always use the event names above, even if the ID starts with On.<br />
  To pause Sakura Script processing, use --sync instead (not applicable to WebSocket).
- **--authorization=Authorization request header value \[2.6.37\]**: Sets the Authorization header in advance when it is required, such as for OAuth.
- **--cookie=cookie data**: Specifies Cookie data; if needed, use the value of Reference5 from OnExecuteHTTPComplete unchanged.
- **--content-type=(multipart/form-data | application/x-www-form-urlencoded | any other value)**: http-post only. Specifies the format in which param parameters are sent.<br />
  Defaults to application/x-www-form-urlencoded if omitted.<br />
  Note that some formats impose restrictions on how param is written.<br />
  Since \[2.6.37\], this information is reflected directly in the Content-Type request header.
- **--expand or --expand=number of days \[2.8.90\]**: ical-get/ical-post only. See [iCal filtering options](bang-execute-ical-post-URL.note.md).<br />
  Expands RRULE recurrences and returns one entry per occurrence. If a number of days is specified, it sets the period length when --to is omitted (default: 30 days).
- **--file=file name**: Specifies the name under which to save the retrieved data. It is saved to \[executing ghost's folder\]/ghost/master/var/file name.
- **--from=yyyymmdd \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The start date of the period for returned events. Defaults to the current day.<br />
  \[2.8.92\] For rss-get/rss-post, the lower bound of the update date and time of returned items (from 0:00 on that day). If omitted, there is no lower bound.
- **--header=SomeHeader: request header value \[2.6.40\]**: Sets a request header with an arbitrary name. The colon separating the name and value is required.<br />
  This overrides header information provided by SSP, so ensure that the settings are consistent.
- **--info \[2.9.47\]**: Reports transfer information for each retrieval (status code, redirects, elapsed time, received size, etc.; names match cURL `-w` variables). This option takes no value. Information is reported via [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md) for HTTP, [OnExecuteRSS_Info](../../shiori-event/other-communication/OnExecuteRSS_Info.md) for RSS, [OnExecuteICal_Info](../../shiori-event/other-communication/OnExecuteICal_Info.md) for iCal, and [OnExecuteWebSocket_Info](../../shiori-event/other-communication/OnExecuteWebSocket_Info.md) for WebSocket. No notification is sent if omitted.<br />
  The notification is sent on both success and failure, immediately after SSLInfo events and before Complete or Failure. The event name does not change even if an ID starting with On is specified with --async or --sync.
- **--insecure \[2.7.34\]**: Skips TLS certificate verification.
- **--keep-error-body \[2.9.47\]**: Processes the body of an error response (a response with a status other than 200, 202, or 203, such as 4xx or 5xx) through the same path as a successful response. If --file is specified, it is saved to that file; if --nofile is specified, it is placed in memory (Reference3). This applies to both --sync and --async.<br />
  If omitted, error response bodies are read and discarded without saving. Since \[2.9.47\], they are also discarded with --async (previously, --async always saved error response bodies). Ghosts that use error response bodies should specify this option.<br />
  When specified with --file, the error response body replaces the previous contents of that file. Use --nofile if you only want to inspect the body.<br />
  The handling of redirects (3xx), authentication (401), and responses without a body (HEAD, 204, 304) remains unchanged. Reference4 (status number) and Reference6 (response headers) of [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md) are populated regardless of this option. This does not apply to WebSocket.
- **--limit=number of entries \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The maximum number of events to return. Defaults to 200; specify 0 for no limit.<br />
  Specifying --limit alone enables period mode with the start date set to the current day. If none of --from, --to, --expand, or --limit is specified, there is no limit on the number of entries either (all entries are returned).<br />
  \[2.8.92\] For rss-get/rss-post, only when specified, limits results to this number in newest-first order. If omitted or set to 0, there is no limit; specifying --limit alone does not filter by period.
- **--log=file name**: Logs all communication with the server. Primarily for debugging during development.
- **--nodescript**: Does not display the online status or download progress.
- **--nofile=parameter (character encoding) \[2.5.77\]**: Retrieves data into memory without creating a temporary file and stores it in the event's Reference3.<br />
  The parameter specifies the character encoding used to interpret the retrieved data. If omitted, UTF-8 is assumed.<br />
  Because Reference values cannot contain line breaks, newline codes are converted to byte value 1.<br />
  The maximum retrieval size is 128KB.<br />
  \[2.8.90\] This option is ignored for rss-get/rss-post and ical-get/ical-post because a file is required for parsing.
- **--no-cache \[2.7.34\]**: Specifies Cache-Control: no-cache to suppress use of caches.
- **--param=parameter**: Specifies a get/post/put parameter. May be specified multiple times.<br />
  For multipart/form-data:<br />
  　Repeat --param=field name=data as many times as needed.<br />
  　Example: --param=message_body=data<br />
  For application/x-www-form-urlencoded:<br />
  　When --param=field name=data is repeated as many times as needed, all entries are joined with & and sent to the server.<br />
  　Otherwise, all entries are joined with newline characters (CRLF) and sent to the server (for backward compatibility).<br />
  For other content-type values:<br />
  　If multiple entries are defined, all are joined with newline characters (CRLF) and sent to the server.
- **--param-charset=character encoding**: Specifies the character encoding, such as Shift_JIS, EUC-JP, or UTF-8. Defaults to UTF-8.
- **--param-input-file=file name \[2.6.40\]**: Specifies a file containing data to send when the data is too large to specify with the --param option.<br />
  If the specified path is not absolute, it is interpreted relative to \[executing ghost's folder\]/ghost/master/.<br />
  Do not specify --param at the same time.<br />
  The contents are generally not interpreted, so the caller is responsible for handling the character encoding and other encoding as needed.<br />
  However, for multipart/form-data only, the first line is read and interpreted as the delimiter between fields.<br />
  The specified file path must be under SSP's control (at or below the location of SSP.exe, or within a folder designated for enumerating ghosts and similar items).
- **--progress-notify \[2.6.44\]**: During a download, notifies the [OnExecuteHTTPProgress](../../shiori-event/other-communication/OnExecuteHTTPProgress.md) event ([OnExecuteICalProgress](../../shiori-event/other-communication/OnExecuteICalProgress.md) \[2.8.90\] for ical-get/ical-post), or an event with Progress appended if the event ID starts with On.<br />
  If an ID starting with On is specified, the SHIORI event \[specified ID\]Progress occurs instead of the above event.<br />
  Example: With --async=OnExample, OnExampleProgress<br />
  Download speed decreases because event notifications are processed throughout the download.<br />
  Note that outputting to a file slows the download further because the file is temporarily closed when an event is notified and reopened after the response is received.
- **--streaming or --streaming=type \[2.8.14\]**: Specifies streaming processing for HTTP requests. --streaming=sse enables Server-Sent Events, and --streaming=text enables newline-delimited streaming (such as NDJSON).<br />
  If --streaming is specified without a type, streaming is handled according to the Content-Type of the server response.<br />
  Received data is notified via the [OnExecuteHTTPStreaming](../../shiori-event/other-communication/OnExecuteHTTPStreaming.md) event, or an event with Streaming appended, such as OnHogehogeStreaming, if the event ID starts with On.
- **--sync=identification ID \[2.6.44\]**: Behaves like --async, except that Sakura Script execution is paused while waiting for the operation.
- **--timeout=seconds**: Specifies how long to wait for a response (not the time required for downloading). Maximum: 300 seconds.<br />
  If no response is received within the specified time, the SHIORI event OnExecuteHTTPFailure is notified with "timeout" in Reference4.
- **--to=yyyymmdd \[2.8.90\]**: ical-get/ical-post and rss-get/rss-post \[2.8.92\] only. See [iCal filtering options](bang-execute-ical-post-URL.note.md) and [RSS filtering options](bang-execute-rss-post-URL.note.md).<br />
  The end date of the period for returned events (inclusive).<br />
  \[2.8.92\] For rss-get/rss-post, the upper bound of the update date and time of returned items (through the end of that day). If omitted, there is no upper bound.
- **--websocket-protocol=Sec-Websocket-Protocol \[2.8.08\]**: Specifies the Sec-Websocket-Protocol header used for the WebSocket connection. If omitted, the header is not sent.
