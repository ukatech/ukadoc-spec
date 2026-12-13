# http/rss/ical/websocket 选项

- **--accept=Accept 请求头的内容 \[2.7.34\]**: 指定 Accept 头，用于指定可接收的 Content-Type 格式。
- **--accept-language=Accept-Language 请求头的内容 \[2.7.34\]**: 指定 Accept-Language 头，用于控制国际化相关行为。
- **--async=识别ID**: 不等待处理完成，继续执行 Sakura Script，并在处理完成后通知事件。<br />
  HTTP 的情况下为 [OnExecuteHTTPComplete](../../shiori-event/other-communication/OnExecuteHTTPComplete.md) 或 [OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md)。<br />
  RSS 的情况下为 [OnExecuteRSSComplete](../../shiori-event/other-communication/OnExecuteRSSComplete.md) 或 [OnExecuteRSSFailure](../../shiori-event/other-communication/OnExecuteRSSFailure.md)。<br />
  iCal 的情况下为 [OnExecuteICalComplete](../../shiori-event/other-communication/OnExecuteICalComplete.md) 或 [OnExecuteICalFailure](../../shiori-event/other-communication/OnExecuteICalFailure.md)。 \[2.8.90\]<br />
  WebSocket 的情况下，在连接、接收和断开时分别触发 [OnExecuteWebSocketOpen](../../shiori-event/other-communication/OnExecuteWebSocketOpen.md)/[Receive](../../shiori-event/other-communication/OnExecuteWebSocketReceive.md)/[Reconnect](../../shiori-event/other-communication/OnExecuteWebSocketReconnect.md)/[Close](../../shiori-event/other-communication/OnExecuteWebSocketClose.md)/[Failure](../../shiori-event/other-communication/OnExecuteWebSocketFailure.md)（由于始终异步运行，不能使用 --sync）。<br />
  指定不以 On 开头的 ID 时，触发上述名称的事件。<br />
  指定以 On 开头的 ID 时，HTTP/RSS/iCal 触发 \[指定的ID\]（成功）/\[指定的ID\]Failure（失败）。WebSocket 触发 \[指定的ID\]Open/\[指定的ID\]（接收）/\[指定的ID\]Reconnect/\[指定的ID\]Close/\[指定的ID\]Failure。<br />
  例如：--async=OnExample 时，HTTP/RSS/iCal→OnExample/OnExampleFailure，WebSocket→OnExampleOpen/OnExample/OnExampleReconnect/OnExampleClose/OnExampleFailure<br />
  但 SSLInfo 类事件（[OnExecuteHTTPSSLInfo](../../shiori-event/other-communication/OnExecuteHTTPSSLInfo.md)/[OnExecuteRSS_SSLInfo](../../shiori-event/other-communication/OnExecuteRSS_SSLInfo.md)/[OnExecuteICal_SSLInfo](../../shiori-event/other-communication/OnExecuteICal_SSLInfo.md)/[OnExecuteWebSocket_SSLInfo](../../shiori-event/other-communication/OnExecuteWebSocket_SSLInfo.md)）不受此规则影响，即使指定以 On 开头的 ID，也始终以上述事件名通知。<br />
  如需暂时中断 Sakura Script 的执行，请改用 --sync（不适用于 WebSocket）。
- **--authorization=Authorization 请求头的内容 \[2.6.37\]**: 在 OAuth 等必须使用 Authorization 头的情况下预先设置。
- **--cookie=Cookie数据**: 指定 Cookie 数据，必要时可直接使用 OnExecuteHTTPComplete 的 Reference5 的值。
- **--content-type=(multipart/form-data | application/x-www-form-urlencoded | 其他任意指定值)**: 仅限 http-post。指定通过 param 指定的参数以何种格式发送。<br />
  不指定时为 application/x-www-form-urlencoded。<br />
  注意，param 的写法可能因指定格式而受到限制。<br />
  从 \[2.6.37\] 起，此信息会直接反映到 Content-Type 请求头中。
- **--expand 或 --expand=天数 \[2.8.90\]**: 仅限 ical-get/ical-post。参见[※iCal 筛选选项](bang-execute-ical-post-URL.note.md)。<br />
  展开 RRULE 定义的重复事件，每次「发生」返回一条。指定天数时，该值用作省略 --to 时的时间段长度（默认为 30 天）。
- **--file=文件名**: 指定获取的数据的保存名称。保存到 \[执行该操作的ghost的文件夹\]/ghost/master/var/文件名。
- **--from=yyyymmdd \[2.8.90\]**: 仅限 ical-get/ical-post 和 rss-get/rss-post \[2.8.92\]。参见[※iCal 筛选选项](bang-execute-ical-post-URL.note.md)和[※RSS 筛选选项](bang-execute-rss-post-URL.note.md)。<br />
  返回事件的时间段起始日期。省略时为当天。<br />
  \[2.8.92\] 对于 rss-get/rss-post，这是返回项目的更新时间下限（从当天 0 时起）。省略时无下限。
- **--header=SomeHeader: 请求头的内容 \[2.6.40\]**: 设置任意名称的请求头。分隔名称和内容的冒号不可省略。<br />
  此选项会覆盖 SSP 设置的头信息，使用时应注意避免指定内容互相矛盾。
- **--http3 \[2.9.47\]**: 使用 HTTP/3(QUIC) 连接。此选项无值，默认不使用 HTTP/3（使用 HTTP/1.1，或在服务器选择时使用 HTTP/2）。这是为兼容性而提供的显式指定选项，适合 ghost 更新等不太频繁的通信。仅当主机的 DNS HTTPS 记录(RFC 9460)的 alpn 包含 h3 时才使用 QUIC 连接（Windows 11 及以后版本）。如果没有记录、未声明 h3、查询失败、使用 IP 地址指定，或使用 Windows 10 及以前版本，则不尝试 QUIC，而使用 HTTP/2 或 HTTP/1.1 通信。无法通过 QUIC 连接时，只要尚未发送请求，也会改用 HTTP/2 或 HTTP/1.1 继续。<br />
  当 UDP 不通或 QUIC 握手无法完成等导致 QUIC 连接无法建立时，仅在发送请求之前，改用 TCP(HTTP/2 或 HTTP/1.1) 继续获取。此后在 SSP 退出前，不再对该服务器（主机和端口）尝试 HTTP/3。发送请求后发生失败时不切换，而是执行常规重试。<br />
  配置 SOCKS 或代理时，以及使用 WebSocket 或 http（无 TLS）时，此选项会被忽略，不使用 HTTP/3。由于 QUIC 使用 UDP，如果防火墙阻止 UDP，首次连接会等待数秒后才切换到 TCP。
- **--info \[2.9.47\]**: 每次获取时通知传输信息（状态码、重定向、耗时、接收大小等；名称与 cURL 的 `-w` 变量相同）。此选项无值，HTTP 通过 [OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md)、RSS 通过 [OnExecuteRSS_Info](../../shiori-event/other-communication/OnExecuteRSS_Info.md)、iCal 通过 [OnExecuteICal_Info](../../shiori-event/other-communication/OnExecuteICal_Info.md)、WebSocket 通过 [OnExecuteWebSocket_Info](../../shiori-event/other-communication/OnExecuteWebSocket_Info.md) 通知。不指定时不通知。<br />
  无论成功或失败都会通知，在 SSLInfo 类事件之后、Complete 或 Failure 之前触发。即使通过 --async 或 --sync 指定以 On 开头的 ID，事件名也不会改变。
- **--insecure \[2.7.34\]**: 跳过 TLS 证书验证。
- **--keep-error-body \[2.9.47\]**: 将错误响应（4xx、5xx 等状态码不是 200、202、203 的响应）的正文也通过与正常响应相同的途径接收。指定 --file 时写入该文件，指定 --nofile 时存入内存（Reference3）。--sync 和 --async 的行为相同。<br />
  不指定时，错误响应的正文会被读取并丢弃，不予保存。从 \[2.9.47\] 起，--async 也不再保存（此前的 --async 始终保存错误响应正文）。使用错误响应正文的 ghost 应添加此选项。<br />
  与 --file 一起指定时，错误响应正文会替换该文件原有的内容。如果只想查看正文，建议使用 --nofile。<br />
  对重定向(3xx)、认证(401)、无正文响应(HEAD、204、304)的处理不变。无论是否指定此选项，[OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md) 的 Reference4（状态码）和 Reference6（响应头）都会填入数据。不适用于 WebSocket。
- **--limit=条数 \[2.8.90\]**: 仅限 ical-get/ical-post 和 rss-get/rss-post \[2.8.92\]。参见[※iCal 筛选选项](bang-execute-ical-post-URL.note.md)和[※RSS 筛选选项](bang-execute-rss-post-URL.note.md)。<br />
  返回事件的最大条数。省略时为 200 条，指定 0 时不限制。<br />
  仅指定 --limit 时，进入以当天为起始日期的时间段模式。如果 --from、--to、--expand、--limit 均未指定，则条数也没有上限（返回全部）。<br />
  \[2.8.92\] 对于 rss-get/rss-post，仅在指定此选项时按从新到旧的顺序截取指定条数。省略或指定 0 时不限制，且仅指定 --limit 不会筛选时间段。
- **--log=文件名**: 将与服务器的所有通信内容记录到日志中。主要用于开发时调试。
- **--nodescript**: 不显示在线状态和下载进度。
- **--nofile=参数(字符编码) \[2.5.77\]**: 不创建临时文件，在内存中展开获取的数据，并存入事件的 Reference3。<br />
  参数指定用于解释获取数据的字符编码。不指定时视为 UTF-8。<br />
  由于 Reference 不能包含换行符，换行码会转换为字节值 1。<br />
  可获取的数据大小最多为 128KB。<br />
  \[2.8.90\] 由于 rss-get/rss-post 和 ical-get/ical-post 需要文件进行解析，此选项会被忽略。
- **--no-cache \[2.7.34\]**: 指定 Cache-Control: no-cache，抑制缓存使用。
- **--param=参数**: 指定 get/post/put 的参数。可多次指定。<br />
  multipart/form-data 时：<br />
  　按需重复指定 --param=字段名=数据 格式。<br />
  　例如： --param=message_body=数据<br />
  application/x-www-form-urlencoded 时：<br />
  　按需重复指定 --param=字段名=数据 格式时，所有参数以 & 连接后发送到服务器。<br />
  　其他情况下，所有参数以换行符(CRLF)连接后发送到服务器（兼容旧版的处理）。<br />
  指定其他 content-type 时：<br />
  　定义多个参数时，所有参数以换行符(CRLF)连接后发送到服务器。
- **--param-charset=字符编码**: 指定字符编码，如 Shift_JIS、EUC-JP、UTF-8 等，默认为 UTF-8。
- **--param-input-file=文件名 \[2.6.40\]**: 需要发送无法通过 --param 选项完整指定的大量数据时，指定存放发送数据的文件。<br />
  如果指定的不是绝对路径，则解释为相对于 \[执行该操作的ghost的文件夹\]/ghost/master/ 的路径。<br />
  不要同时指定 --param。<br />
  基本上不会处理文件内容，因此字符编码和编码转换等由使用方负责。<br />
  但仅在 multipart/form-data 时，会读取第一行并将其解释为字段间分隔符。<br />
  指定的文件路径仅限 SSP 管辖范围内（SSP.exe 所在位置及其下级目录，或指定用于列举 ghost 等的文件夹及其下级目录）。
- **--progress-notify \[2.6.44\]**: 下载过程中通知 [OnExecuteHTTPProgress](../../shiori-event/other-communication/OnExecuteHTTPProgress.md) 事件（ical-get/ical-post 时为 [OnExecuteICalProgress](../../shiori-event/other-communication/OnExecuteICalProgress.md) \[2.8.90\]），或者在事件 ID 以 On 开头时，通知在其后附加 Progress 的事件。<br />
  指定以 On 开头的 ID 时，会触发 SHIORI Event \[指定的ID\]Progress，而非上述事件。<br />
  例如：--async=OnExample 时为 OnExampleProgress<br />
  由于下载过程中会逐次执行事件通知处理，下载速度会降低。<br />
  此外，输出到文件时，通知事件时会暂时关闭文件，收到响应后再重新打开，因此下载速度会进一步降低，请注意。
- **--streaming 或 --streaming=类型 \[2.8.14\]**: 指定 HTTP 请求的流式处理。--streaming=sse 为 Server-Sent Events，--streaming=text 为按换行符分隔的流式处理（如 NDJSON）<br />
  不指定类型而使用 --streaming 时，根据服务器响应的 Content-Type 进行适当的流式处理。<br />
  收到数据时通知 [OnExecuteHTTPStreaming](../../shiori-event/other-communication/OnExecuteHTTPStreaming.md) 事件，或者在事件 ID 以 On 开头时，通知如 OnHogehogeStreaming 这样在其后附加 Streaming 的事件。
- **--sync=识别ID \[2.6.44\]**: 除了暂时停止执行 Sakura Script 并等待处理完成外，行为与指定 --async 相同。
- **--timeout=秒数**: 指定等待响应的时间（※不是下载所需时间）。最多 300 秒。<br />
  如果在指定秒数内没有响应，则通知 SHIORI 事件「OnExecuteHTTPFailure」，Reference4 中填入「timeout」。
- **--to=yyyymmdd \[2.8.90\]**: 仅限 ical-get/ical-post 和 rss-get/rss-post \[2.8.92\]。参见[※iCal 筛选选项](bang-execute-ical-post-URL.note.md)和[※RSS 筛选选项](bang-execute-rss-post-URL.note.md)。<br />
  返回事件的时间段结束日期（包含当天）。<br />
  \[2.8.92\] 对于 rss-get/rss-post，这是返回项目的更新时间上限（截至当天结束）。省略时无上限。
- **--websocket-protocol=Sec-Websocket-Protocol \[2.8.08\]**: 指定 WebSocket 连接时使用的 Sec-Websocket-Protocol 头。不指定时不会发送此头。
