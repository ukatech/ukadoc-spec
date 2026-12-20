# http/rss/ical/websocket 选项

- **--accept=Accept请求头的内容 \[2.7.34\]**: 指定用于声明可接收的Content-Type格式的Accept头。
- **--accept-language=Accept-Language请求头的内容 \[2.7.34\]**: 指定用于控制国际化相关行为的Accept-Language头。
- **--async=标识ID**: 不等待处理完成，继续执行Sakura Script，并在处理完成后通知事件。<br />
  HTTP时为[OnExecuteHTTPComplete](../../shiori-event/other-communication/OnExecuteHTTPComplete.md)或[OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md)。<br />
  RSS时为[OnExecuteRSSComplete](../../shiori-event/other-communication/OnExecuteRSSComplete.md)或[OnExecuteRSSFailure](../../shiori-event/other-communication/OnExecuteRSSFailure.md)。<br />
  iCal时为[OnExecuteICalComplete](../../shiori-event/other-communication/OnExecuteICalComplete.md)或[OnExecuteICalFailure](../../shiori-event/other-communication/OnExecuteICalFailure.md)。 \[2.8.90\]<br />
  whois-get时为[OnExecuteWhoisComplete](../../shiori-event/other-communication/OnExecuteWhoisComplete.md)或[OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)，rdap-get时为[OnExecuteRDAPComplete](../../shiori-event/other-communication/OnExecuteRDAPComplete.md)或[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)。 \[2.9.53\]<br />
  WebSocket时，在连接、接收和断开等各个时机会触发[OnExecuteWebSocketOpen](../../shiori-event/other-communication/OnExecuteWebSocketOpen.md)/[Receive](../../shiori-event/other-communication/OnExecuteWebSocketReceive.md)/[Reconnect](../../shiori-event/other-communication/OnExecuteWebSocketReconnect.md)/[Close](../../shiori-event/other-communication/OnExecuteWebSocketClose.md)/[Failure](../../shiori-event/other-communication/OnExecuteWebSocketFailure.md)（由于始终异步运行，不能使用--sync）。<br />
  指定不以On开头的ID时，触发上述名称的事件。<br />
  指定以On开头的ID时，HTTP/RSS/iCal/whois/rdap触发\[指定的ID\]（成功）/\[指定的ID\]Failure（失败）。WebSocket触发\[指定的ID\]Open/\[指定的ID\]（接收）/\[指定的ID\]Reconnect/\[指定的ID\]Close/\[指定的ID\]Failure。<br />
  例：--async=OnExample时，HTTP/RSS/iCal/whois/rdap→OnExample/OnExampleFailure，WebSocket→OnExampleOpen/OnExample/OnExampleReconnect/OnExampleClose/OnExampleFailure<br />
  但SSLInfo类事件（[OnExecuteHTTPSSLInfo](../../shiori-event/other-communication/OnExecuteHTTPSSLInfo.md)/[OnExecuteRSS_SSLInfo](../../shiori-event/other-communication/OnExecuteRSS_SSLInfo.md)/[OnExecuteICal_SSLInfo](../../shiori-event/other-communication/OnExecuteICal_SSLInfo.md)/[OnExecuteRDAP_SSLInfo](../../shiori-event/other-communication/OnExecuteRDAP_SSLInfo.md)/[OnExecuteWebSocket_SSLInfo](../../shiori-event/other-communication/OnExecuteWebSocket_SSLInfo.md)）不受此规则影响，即使指定以On开头的ID，也始终以上述事件名通知。<br />
  如需暂时中断Sakura Script的执行，请改用--sync（不适用于WebSocket）。
- **--authorization=Authorization请求头的内容 \[2.6.37\]**: 在OAuth等必须使用Authorization头的情况下预先设置。
- **--cookie=Cookie数据**: 指定Cookie数据，必要时直接指定OnExecuteHTTPComplete的Reference5的值。
- **--content-type=(multipart/form-data | application/x-www-form-urlencoded | 其他任意指定值)**: 仅限http-post。指定param参数的发送格式。<br />
  未指定时为application/x-www-form-urlencoded。<br />
  请注意，param的写法可能因指定格式而受限制。<br />
  自\[2.6.37\]起，此信息会直接反映到Content-Type请求头中。
- **--expand 或 --expand=天数 \[2.8.90\]**: 仅限ical-get/ical-post。参见[※iCal筛选选项](bang-execute-ical-post-URL.note.md)。<br />
  展开RRULE定义的重复规则，每次“发生”返回一条记录。指定天数时，该值将作为省略--to时的期间长度（默认为30天）。
- **--file=文件名**: 指定获取的数据的保存文件名。保存到\[执行该操作的ghost的文件夹\]/ghost/master/var/文件名。
- **--from=yyyymmdd \[2.8.90\]**: 仅限ical-get/ical-post及rss-get/rss-post \[2.8.92\]。参见[※iCal筛选选项](bang-execute-ical-post-URL.note.md)和[※RSS筛选选项](bang-execute-rss-post-URL.note.md)。<br />
  返回事件的期间起始日。省略时为当天。<br />
  \[2.8.92\] 在rss-get/rss-post中，为返回项目的更新时间下限（从当天0时起）。省略时无下限。
- **--header=SomeHeader: 请求头的内容 \[2.6.40\]**: 设置任意名称的请求头。名称与内容之间的冒号不可省略。<br />
  由于会覆盖SSP提供的头信息，使用时请注意避免指定内容相互矛盾。
- **--http3 \[2.9.47\]**: 使用HTTP/3(QUIC)连接。无参数值，默认不使用HTTP/3（使用HTTP/1.1，或在服务器选择时使用HTTP/2）。这是为了兼容性而提供的显式指定，适合ghost更新等不太频繁的通信。仅当主机的DNS HTTPS记录(RFC 9460)的alpn中包含h3时才使用QUIC连接（Windows 11及以上）。没有记录、未声明h3、查询失败、使用IP地址指定或系统为Windows 10及更早版本时，不尝试QUIC，而是使用HTTP/2或HTTP/1.1通信。QUIC连接失败时，只要尚未发送请求，也会继续使用HTTP/2或HTTP/1.1。<br />
- **--http3-only \[2.9.47\]**: 不检查DNS的HTTPS记录，仅使用HTTP/3(QUIC)连接。无参数值。没有HTTPS记录的服务器、以IP地址指定的服务器以及Windows 10也可以使用HTTP/3。QUIC连接失败时，不会切换到HTTP/2或HTTP/1.1，而是直接失败。使用代理的设置、`http://`、WebSocket等无法使用QUIC的连接也会失败。与`--http3`同时指定时，此选项优先。<br />
  因UDP不通、QUIC握手未成功等原因无法建立QUIC连接时，仅在请求尚未发送的情况下，继续通过TCP(HTTP/2或HTTP/1.1)获取。对于该服务器（主机和端口），此后在SSP退出前不再尝试HTTP/3。发送请求后发生的失败不会触发切换，而是进行常规重试。<br />
  在配置SOCKS或代理时，以及使用WebSocket、http（无TLS）时，此选项会被忽略，不使用HTTP/3。由于QUIC使用UDP，如果防火墙阻止UDP，首次连接将等待数秒后才切换到TCP。
- **--info \[2.9.47\]**: 每次获取时通知传输信息（状态码、重定向、耗时、接收大小等；名称与cURL的`-w`变量相同）。无参数值，HTTP通过[OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md)、RSS通过[OnExecuteRSS_Info](../../shiori-event/other-communication/OnExecuteRSS_Info.md)、iCal通过[OnExecuteICal_Info](../../shiori-event/other-communication/OnExecuteICal_Info.md)、rdap-get通过[OnExecuteRDAP_Info](../../shiori-event/other-communication/OnExecuteRDAP_Info.md) \[2.9.53\]、WebSocket通过[OnExecuteWebSocket_Info](../../shiori-event/other-communication/OnExecuteWebSocket_Info.md)通知。不指定时不通知。<br />
  无论成功或失败都会通知，在SSLInfo类事件之后、Complete或Failure之前触发。即使通过--async或--sync指定以On开头的ID，事件名也不会改变。
- **--insecure \[2.7.34\]**: 跳过TLS证书验证。
- **--ipv4 \[2.9.51\]**: 仅使用名称解析得到的IPv4地址连接（与cURL的`-4`相同）。无参数值。没有IPv4地址时，不切换到IPv6，而是直接失败。优先于SSP的设置（IPv4/IPv6优先级）。与`--ipv6`同时指定时，后写的选项生效。<br />
  对HTTP/3（`--http3`和`--http3-only`）连接也有效。使用代理的设置下，此选项作用于到代理的连接（对于HTTP代理，目标名称由代理解析）。可通过[OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md)的`remote_ip`判断使用了哪种连接（指定`--info`时）。
- **--ipv6 \[2.9.51\]**: 仅使用名称解析得到的IPv6地址连接（与cURL的`-6`相同）。无参数值。没有IPv6地址时，不切换到IPv4，而是直接失败。其他方面与`--ipv4`相同。
- **--keep-error-body \[2.9.47\]**: 错误响应（4xx、5xx等状态码不是200、202、203的响应）的正文也通过与成功时相同的途径获取。指定--file时存入该文件，指定--nofile时存入内存（Reference3）。--sync和--async的行为相同。<br />
  不指定时，错误响应的正文会被读取并丢弃，不予保存。自\[2.9.47\]起，--async也不再保存（此前的--async始终保存错误响应的正文）。使用错误响应正文的ghost应指定此选项。<br />
  与--file一起指定时，错误响应的正文会替换该文件原有的内容。如果只想查看正文，可以使用--nofile。<br />
  对重定向（3xx）、认证（401）以及无正文的响应（HEAD、204、304）的处理不变。无论是否指定此选项，[OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md)的Reference4（状态码）和Reference6（响应头）都会填入。此选项不适用于WebSocket。
- **--limit=条数 \[2.8.90\]**: 仅限ical-get/ical-post及rss-get/rss-post \[2.8.92\]。参见[※iCal筛选选项](bang-execute-ical-post-URL.note.md)和[※RSS筛选选项](bang-execute-rss-post-URL.note.md)。<br />
  返回事件的最大条数。省略时为200条，指定0时不限制。<br />
  仅指定--limit时，进入以当天为起始日的期间模式。如果--from、--to、--expand、--limit均未指定，则条数也没有上限（返回全部）。<br />
  \[2.8.92\] 在rss-get/rss-post中，仅在指定时按从新到旧的顺序截取指定条数。省略或指定0时不限制，且仅指定--limit不会筛选期间。
- **--log=文件名**: 将与服务器的全部通信内容记录到日志中。主要用于开发时调试。
- **--nodescript**: 不显示在线状态和下载进度。
- **--nofile=参数(字符编码) \[2.5.77\]**: 不创建临时文件，在内存中展开获取的数据，并存入事件的Reference3。<br />
  参数指定用于解释所获取数据的字符编码。不指定时视为UTF-8。<br />
  由于Reference不能包含换行，换行符会转换为字节值1。<br />
  可获取的大小上限为128KB。<br />
  \[2.8.90\] rss-get/rss-post和ical-get/ical-post需要文件进行解析，因此会忽略此指定。
- **--no-cache \[2.7.34\]**: 指定Cache-Control: no-cache，抑制缓存使用。
- **--param=参数**: 指定get/post/put的参数。可以多次指定。<br />
  multipart/form-data时：<br />
  　按需重复使用--param=字段名=数据的格式。<br />
  　例： --param=message_body=数据<br />
  application/x-www-form-urlencoded时：<br />
  　重复使用--param=字段名=数据的格式时，将所有参数以&连接后发送给服务器。<br />
  　其他情况下，将所有参数以换行符(CRLF)连接后发送给服务器（为兼容旧版的处理）。<br />
  指定其他content-type时：<br />
  　定义多个参数时，将所有参数以换行符(CRLF)连接后发送给服务器。
- **--param-charset=字符编码**: 指定字符编码，如Shift_JIS、EUC-JP、UTF-8等，默认为UTF-8。
- **--param-input-file=文件名 \[2.6.40\]**: 需要发送无法通过--param选项完整指定的大容量数据时，指定存有发送数据的文件。<br />
  如果指定的不是绝对路径，则解释为相对于\[执行该操作的ghost的文件夹\]/ghost/master/的路径。<br />
  不要同时指定--param。<br />
  基本上不会处理文件内容，因此字符编码和编码处理等由使用方自行负责。<br />
  但仅在multipart/form-data时，会读取第一行并将其解释为字段间的分隔符。<br />
  指定的文件路径仅限SSP管辖范围内（与SSP.exe相同的位置及其下级目录，或指定用于列举ghost等的文件夹及其下级目录）。
- **--progress-notify \[2.6.44\]**: 下载过程中通知[OnExecuteHTTPProgress](../../shiori-event/other-communication/OnExecuteHTTPProgress.md)事件（ical-get/ical-post时为[OnExecuteICalProgress](../../shiori-event/other-communication/OnExecuteICalProgress.md) \[2.8.90\]）；如果事件ID以On开头，则通知在其后附加Progress的事件。<br />
  指定以On开头的ID时，将触发SHIORI Event \[指定的ID\]Progress，而不是上述事件。<br />
  例：--async=OnExample时为OnExampleProgress<br />
  由于下载过程中会逐次进行事件通知处理，下载速度会降低。<br />
  此外，输出到文件时，通知事件时会暂时关闭文件，收到响应后再重新打开文件，因此请注意下载速度会进一步降低。
- **--server=服务器 \[2.9.53\]**: 仅限whois-get/rdap-get。指定查询目标。<br />
  对于[whois-get](bang-execute-whois-get-query.md)，指定whois服务器的主机名或IP地址（`whois.example.net`、`whois.example.net:4343`、`[2001:db8::1]:43`）。只查询指定的服务器，不跟随响应中的引用。省略时从IANA开始查询。<br />
  对于[rdap-get](bang-execute-rdap-get-query.md)，指定RDAP的基础URL（`https://rdap.example.net/`）或主机名（没有方案时使用https）。省略时从IANA的bootstrap中选择。
- **--streaming 或 --streaming=类型 \[2.8.14\]**: 指定HTTP请求的流式处理。--streaming=sse表示Server-Sent Events，--streaming=text表示以换行分隔的流式处理（如NDJSON）。<br />
  不指定类型而仅指定--streaming时，根据服务器响应的Content-Type进行适当的流式处理。<br />
  接收的数据通过[OnExecuteHTTPStreaming](../../shiori-event/other-communication/OnExecuteHTTPStreaming.md)事件通知；如果事件ID以On开头，则通过OnHogehogeStreaming等在其后附加Streaming的事件通知。
- **--sync=标识ID \[2.6.44\]**: 除了会暂时停止Sakura Script的执行并等待处理完成外，行为与指定--async相同。
- **--timeout=秒数**: 指定等待响应的时间（※不是下载所需的时间）。最长300秒。<br />
  在指定秒数内未收到响应时，通知SHIORI事件“OnExecuteHTTPFailure”，Reference4中填入“timeout”。<br />
  对于whois-get \[2.9.53\]，此值用于连接和每次接收的等待时间（省略时为15秒）。
- **--to=yyyymmdd \[2.8.90\]**: 仅限ical-get/ical-post及rss-get/rss-post \[2.8.92\]。参见[※iCal筛选选项](bang-execute-ical-post-URL.note.md)和[※RSS筛选选项](bang-execute-rss-post-URL.note.md)。<br />
  返回事件的期间结束日（包含当天）。<br />
  \[2.8.92\] 在rss-get/rss-post中，为返回项目的更新时间上限（到当天结束为止）。省略时无上限。
- **--websocket-protocol=Sec-Websocket-Protocol \[2.8.08\]**: 指定WebSocket连接时使用的Sec-Websocket-Protocol头。不指定时不会发送此头。
