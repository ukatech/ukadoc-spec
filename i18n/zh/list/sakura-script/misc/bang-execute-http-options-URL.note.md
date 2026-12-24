# http/rss/ical/websocket 选项

所有选项均可省略。当`--async=`和`--sync=`都未指定时，除WebSocket外，脚本执行会暂停至处理结束，识别ID为空。

- **--accept=Accept请求头的内容 \[2.7.34\]**: 指定用于声明可接受的Content-Type格式的Accept头。
- **--accept-language=Accept-Language请求头的内容 \[2.7.34\]**: 指定用于控制国际化相关行为的Accept-Language头。
- **--async=识别ID**: 不等待处理完成，继续执行Sakura Script，并在处理完成后通知事件。<br />
  HTTP时为[OnExecuteHTTPComplete](../../shiori-event/other-communication/OnExecuteHTTPComplete.md)或[OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md)。<br />
  RSS时为[OnExecuteRSSComplete](../../shiori-event/other-communication/OnExecuteRSSComplete.md)或[OnExecuteRSSFailure](../../shiori-event/other-communication/OnExecuteRSSFailure.md)。<br />
  iCal时为[OnExecuteICalComplete](../../shiori-event/other-communication/OnExecuteICalComplete.md)或[OnExecuteICalFailure](../../shiori-event/other-communication/OnExecuteICalFailure.md)。 \[2.8.90\]<br />
  whois-get时为[OnExecuteWhoisComplete](../../shiori-event/other-communication/OnExecuteWhoisComplete.md)或[OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)，rdap-get时为[OnExecuteRDAPComplete](../../shiori-event/other-communication/OnExecuteRDAPComplete.md)或[OnExecuteRDAPFailure](../../shiori-event/other-communication/OnExecuteRDAPFailure.md)。 \[2.9.53\]<br />
  WebSocket在连接、接收、断开等时刻触发[OnExecuteWebSocketOpen](../../shiori-event/other-communication/OnExecuteWebSocketOpen.md)/[Receive](../../shiori-event/other-communication/OnExecuteWebSocketReceive.md)/[Reconnect](../../shiori-event/other-communication/OnExecuteWebSocketReconnect.md)/[Close](../../shiori-event/other-communication/OnExecuteWebSocketClose.md)/[Failure](../../shiori-event/other-communication/OnExecuteWebSocketFailure.md)（始终异步运行，因此不能使用--sync）。<br />
  指定不以On开头的ID时，将按上述事件名触发事件。<br />
  指定以On开头的ID时，HTTP/RSS/iCal/whois/rdap会触发\[指定的ID\]（成功）/\[指定的ID\]Failure（失败）。WebSocket会触发\[指定的ID\]Open/\[指定的ID\]（接收）/\[指定的ID\]Reconnect/\[指定的ID\]Close/\[指定的ID\]Failure。<br />
  例：--async=OnExample时，HTTP/RSS/iCal/whois/rdap→OnExample/OnExampleFailure，WebSocket→OnExampleOpen/OnExample/OnExampleReconnect/OnExampleClose/OnExampleFailure<br />
  但SSLInfo类事件（[OnExecuteHTTPSSLInfo](../../shiori-event/other-communication/OnExecuteHTTPSSLInfo.md)/[OnExecuteRSS_SSLInfo](../../shiori-event/other-communication/OnExecuteRSS_SSLInfo.md)/[OnExecuteICal_SSLInfo](../../shiori-event/other-communication/OnExecuteICal_SSLInfo.md)/[OnExecuteRDAP_SSLInfo](../../shiori-event/other-communication/OnExecuteRDAP_SSLInfo.md)/[OnExecuteWebSocket_SSLInfo](../../shiori-event/other-communication/OnExecuteWebSocket_SSLInfo.md)）不在此范围内，即使指定以On开头的ID，也始终使用上述事件名通知。<br />
  如需暂时中断Sakura Script的执行，可改用--sync（不适用于WebSocket）。
- **--authorization=Authorization请求头的内容 \[2.6.37\]**: 在OAuth等必须使用Authorization头的情况下预先设置。
- **--cookie=Cookie数据**: 指定Cookie数据，必要时可直接指定OnExecuteHTTPComplete的Reference5的值。
- **--content-type=(multipart/form-data | application/x-www-form-urlencoded | 其他任意值)**: 仅限http-post。指定以何种格式发送param指定的参数。<br />
  未指定时为application/x-www-form-urlencoded。<br />
  注意，某些指定格式对param的写法有限制。<br />
  从\[2.6.37\]起，此信息会直接反映到Content-Type请求头中。
- **--expand 或 --expand=天数 \[2.8.90\]**: 仅限ical-get/ical-post。参见[※iCal筛选选项](bang-execute-ical-post-URL.note.md)。<br />
  展开RRULE定义的重复事件，每次“发生”返回一条记录。指定天数时，该值作为省略--to时的时间段长度（默认30天）。
- **--file=文件名**: 指定获取的数据的保存名称。保存到\[执行该操作的ghost文件夹\]/ghost/master/var/文件名。<br />
  省略时，将URL最后一个`/`之后的部分（不包括`?`或`#`及其后面的内容）作为保存名称。如果该部分为空，则使用`index.html`。rss/ical使用临时文件，不会保留在var文件夹中。
- **--from=yyyymmdd \[2.8.90\]**: 仅限ical-get/ical-post、rss-get/rss-post \[2.8.92\]。参见[※iCal筛选选项](bang-execute-ical-post-URL.note.md)和[※RSS筛选选项](bang-execute-rss-post-URL.note.md)。<br />
  返回事件的时间段的开始日期。省略时为当天。<br />
  \[2.8.92\] 对于rss-get/rss-post，为返回条目更新时间的下限（从当天0时起）。省略时无下限。
- **--header=SomeHeader: 请求头的内容 \[2.6.40\]**: 设置任意名称的请求头。分隔名称和内容的冒号不可省略。<br />
  由于会覆盖SSP提供的头信息，使用时应注意避免指定内容互相矛盾。
- **--http3 \[2.9.47\]**: 使用HTTP/3(QUIC)连接。不带值，默认不使用HTTP/3（使用HTTP/1.1，或在服务器选择时使用HTTP/2）。这是为了兼容性而提供的显式指定，适合ghost更新等不太频繁的通信。仅对DNS的HTTPS记录(RFC 9460)的alpn中包含h3的主机使用QUIC连接（Windows 11及更高版本）。没有记录、未声明h3、查询失败、使用IP地址指定或使用Windows 10及更早版本时，不尝试QUIC，而使用HTTP/2或HTTP/1.1通信。QUIC连接失败时，只要尚未发送请求，也会继续使用HTTP/2或HTTP/1.1。<br />
- **--http3-only \[2.9.47\]**: 不检查DNS的HTTPS记录，仅使用HTTP/3(QUIC)连接。不带值。对于没有HTTPS记录的服务器、使用IP地址指定的服务器，以及在Windows 10上，也可以使用HTTP/3。QUIC连接失败时，不会切换到HTTP/2或HTTP/1.1，而是直接失败。使用代理的配置、`http://`、WebSocket等无法使用QUIC的连接也会失败。与`--http3`同时指定时，此选项优先。<br />
  因UDP不通或QUIC握手失败等原因无法建立QUIC连接时，仅在尚未发送请求的情况下，继续通过TCP(HTTP/2或HTTP/1.1)获取数据。此后对于该服务器（主机和端口），在退出SSP之前不再尝试HTTP/3。发送请求后发生的失败不会触发切换，而是进行常规重试。<br />
  配置了SOCKS或代理时，以及WebSocket、http（无TLS）连接中，此选项会被忽略，不使用HTTP/3。由于QUIC使用UDP，如果防火墙阻断UDP，首次连接会等待数秒后再切换到TCP。
- **--info \[2.9.47\]**: 每次获取时通知传输信息（状态码、重定向、耗时、接收大小等，名称与cURL的`-w`变量相同）。不带值，HTTP通过[OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md)、RSS通过[OnExecuteRSS_Info](../../shiori-event/other-communication/OnExecuteRSS_Info.md)、iCal通过[OnExecuteICal_Info](../../shiori-event/other-communication/OnExecuteICal_Info.md)、rdap-get通过[OnExecuteRDAP_Info](../../shiori-event/other-communication/OnExecuteRDAP_Info.md) \[2.9.53\]、WebSocket通过[OnExecuteWebSocket_Info](../../shiori-event/other-communication/OnExecuteWebSocket_Info.md)通知。未指定时不通知。<br />
  无论成功或失败都会通知，在SSLInfo类事件之后、Complete或Failure之前触发。即使通过--async或--sync指定以On开头的ID，事件名也不会改变。
- **--insecure \[2.7.34\]**: 跳过TLS证书验证。
- **--ipv4 \[2.9.51\]**: 仅使用名称解析得到的IPv4地址连接（与cURL的`-4`相同）。不带值。没有IPv4地址时，不切换到IPv6，而是直接失败。优先于SSP的设置（IPv4/IPv6优先级）。与`--ipv6`同时指定时，后写的选项生效。<br />
  也适用于HTTP/3（`--http3`、`--http3-only`）连接。使用代理的配置中，此选项适用于连接代理（使用HTTP代理时，目标名称由代理解析）。可通过[OnExecuteHTTPInfo](../../shiori-event/other-communication/OnExecuteHTTPInfo.md)的`remote_ip`判断使用了哪种连接（指定`--info`时）。
- **--ipv6 \[2.9.51\]**: 仅使用名称解析得到的IPv6地址连接（与cURL的`-6`相同）。不带值。没有IPv6地址时，不切换到IPv4，而是直接失败。其他行为与`--ipv4`相同。
- **--keep-error-body \[2.9.47\]**: 将错误响应（4xx、5xx等状态码不是200、202、203的响应）的正文也通过与正常响应相同的路径读取。指定--file时写入该文件，指定--nofile时写入内存（Reference3）。--sync和--async的行为相同。<br />
  未指定时，读取错误响应的正文后直接丢弃，不予保存。从\[2.9.47\]起，--async也不再保存（此前--async始终保存错误响应的正文）。使用错误响应正文的ghost应指定此选项。<br />
  与--file同时指定时，错误响应的正文会替换该文件原有的内容。如果只想查看正文，建议使用--nofile。<br />
  对重定向（3xx）、认证（401）及无正文的响应（HEAD、204、304）的处理不变。无论是否指定此选项，[OnExecuteHTTPFailure](../../shiori-event/other-communication/OnExecuteHTTPFailure.md)的Reference4（状态码）和Reference6（响应头）都会填入。不适用于WebSocket。
- **--limit=条数 \[2.8.90\]**: 仅限ical-get/ical-post、rss-get/rss-post \[2.8.92\]。参见[※iCal筛选选项](bang-execute-ical-post-URL.note.md)和[※RSS筛选选项](bang-execute-rss-post-URL.note.md)。<br />
  返回事件的最大条数。省略时为200条，指定0时不限制。<br />
  只指定--limit时，进入以当天为开始日期的时间段模式。--from、--to、--expand、--limit均未指定时，条数也无上限（返回全部）。<br />
  \[2.8.92\] 对于rss-get/rss-post，仅在指定时按从新到旧的顺序截取指定条数。省略或指定0时不限制，且仅指定--limit不会筛选时间段。
- **--log=文件名**: 将与服务器的所有通信内容记录到日志中。主要用于开发时调试。
- **--nodescript**: 不显示在线状态和下载进度。
- **--nofile=参数（字符编码） \[2.5.77\]**: 不创建临时文件，在内存中展开获取的数据，并存入事件的Reference3。<br />
  参数指定解释所获取数据时使用的字符编码。未指定时视为UTF-8。<br />
  由于Reference不能包含换行，换行符会转换为字节值1。<br />
  可获取的数据大小最大为128KB。<br />
  \[2.8.90\] rss-get/rss-post、ical-get/ical-post需要用于解析的文件，因此会忽略此选项。
- **--no-cache \[2.7.34\]**: 指定Cache-Control: no-cache，抑制缓存使用。
- **--param=参数**: 指定get/post/put的参数。可以多次指定。<br />
  使用multipart/form-data时：<br />
  　根据需要重复指定--param=字段名=数据 格式。<br />
  　例： --param=message_body=数据<br />
  使用application/x-www-form-urlencoded时：<br />
  　重复指定--param=字段名=数据 格式时，将全部内容用&连接后发送到服务器。<br />
  　其他情况下，将全部内容用换行符(CRLF)连接后发送到服务器（向后兼容处理）。<br />
  指定其他content-type时：<br />
  　定义多个参数时，将全部内容用换行符(CRLF)连接后发送到服务器。
- **--param-charset=字符编码**: 指定字符编码，如Shift_JIS、EUC-JP、UTF-8等，默认为UTF-8。
- **--param-input-file=文件名 \[2.6.40\]**: 需要发送无法通过--param选项完整指定的大量数据时，指定存放发送数据的文件。<br />
  如果指定的不是绝对路径，则视为相对于\[执行该操作的ghost文件夹\]/ghost/master/的路径。<br />
  不要同时指定--param。<br />
  文件内容基本不作处理，因此字符编码和编码转换等由使用者负责。<br />
  但仅在使用multipart/form-data时，读取第一行并将其解释为字段间的分隔符。<br />
  指定的文件路径仅限SSP管辖范围内（SSP.exe所在位置及其下级目录，或指定用于枚举ghost等的文件夹及其下级目录）。
- **--progress-notify \[2.6.44\]**: 下载过程中通知[OnExecuteHTTPProgress](../../shiori-event/other-communication/OnExecuteHTTPProgress.md)事件（ical-get/ical-post时为[OnExecuteICalProgress](../../shiori-event/other-communication/OnExecuteICalProgress.md) \[2.8.90\]）；如果事件ID以On开头，则通知在其后附加Progress的事件。<br />
  指定以On开头的ID时，将触发SHIORI Event \[指定的ID\]Progress，代替上述事件。<br />
  例：--async=OnExample时为OnExampleProgress<br />
  由于下载过程中会不断进行事件通知处理，下载速度会降低。<br />
  此外，输出到文件时，通知事件时会暂时关闭文件，收到响应后再重新打开，因此请注意下载速度会进一步降低。
- **--server=服务器 \[2.9.53\]**: 仅限whois-get/rdap-get。指定查询目标。<br />
  [whois-get](bang-execute-whois-get-query.md)中指定whois服务器的主机名或IP地址（`whois.example.net`、`whois.example.net:4343`、`[2001:db8::1]:43`）。只查询指定的服务器，不跟随响应中的引用目标。省略时从IANA开始查询。<br />
  [rdap-get](bang-execute-rdap-get-query.md)中指定RDAP的基础URL（`https://rdap.example.net/`）或主机名（未指定协议方案时使用https）。省略时从IANA的bootstrap中选择。
- **--streaming 或 --streaming=类型 \[2.8.14\]**: 指定HTTP请求的流式处理方式。--streaming=sse 使用Server-Sent Events，--streaming=text 使用换行分隔的流式处理（如NDJSON）<br />
  未指定类型而使用--streaming时，根据服务器响应的Content-Type进行相应的流式处理。<br />
  收到数据时通知[OnExecuteHTTPStreaming](../../shiori-event/other-communication/OnExecuteHTTPStreaming.md)事件；如果事件ID以On开头，则通知如OnHogehogeStreaming这样在其后附加Streaming的事件。
- **--sync=识别ID \[2.6.44\]**: 除了暂时停止Sakura Script的执行并等待处理完成外，行为与指定--async相同。
- **--timeout=秒数**: 指定等待响应的时间（※不是下载所需时间）。最大300秒。省略时为10秒（WebSocket为30秒）。<br />
  如果在指定秒数内没有响应，将通知SHIORI事件“OnExecuteHTTPFailure”，Reference4中填入“timeout”。<br />
  whois-get \[2.9.53\] 中，此值用于连接以及每次接收时的等待时间（省略时为15秒）。
- **--to=yyyymmdd \[2.8.90\]**: 仅限ical-get/ical-post、rss-get/rss-post \[2.8.92\]。参见[※iCal筛选选项](bang-execute-ical-post-URL.note.md)和[※RSS筛选选项](bang-execute-rss-post-URL.note.md)。<br />
  返回事件的时间段的结束日期（包含当天）。<br />
  \[2.8.92\] 对于rss-get/rss-post，为返回条目更新时间的上限（直到当天结束）。省略时无上限。
- **--websocket-protocol=Sec-Websocket-Protocol \[2.8.08\]**: 指定WebSocket连接时使用的Sec-Websocket-Protocol头。未指定时不发送此头。
