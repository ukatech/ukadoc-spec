# OnExecuteHTTPInfo

**カテゴリ:** 其他通信事件

每次使用`--info`选项获取时，无论结果成功或失败，都会触发一次。使用与cURL的`-w`可用变量（如`%{time_total}`）相同的名称通知传输信息。

当[OnExecuteHTTPSSLInfo](OnExecuteHTTPSSLInfo.md)触发时，本事件紧随其后，在[OnExecuteHTTPComplete](OnExecuteHTTPComplete.md)或[OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)之前通知。如果未尝试获取，则不会触发，例如同一URL的获取已在进行中、导致Reference4为`downloading`的失败。

即使通过--async或--sync指定以On开头的ID，事件名也不会替换，始终通过本事件通知。应通过Reference0和Reference1的组合判断对应的是哪次获取。

- **Reference0**: async ID（没有则为空）
- **Reference1**: 获取的URL
- **Reference2～**: 将`键`、字节值1和`值`依次排列成字符串，每条放入一个Reference。

Reference2及之后遵循以下规则。

- 键始终唯一，同一个键不会出现多次。对于有多个值的项，使用`名前_N`（N从1开始），数量通过另一个键通知。
- 不保证排列顺序。ghost应通过键查找值。应忽略未知的键。
- 无法取得值的键和不适用于该次获取的键不会包含在内。
- 值中不包含字节值1和换行符。

## 键

名称与cURL的`-w`变量一致。cURL中没有的`ssl_version`、`content_encoding`、`redirect_url_N`是采用近似名称的自定义键。

- **response_code**: 最终响应的状态码（十进制）。没有响应时不包含。
- **http_version**: `1.1`、`2`、`3`中的一个。通过HTTP/2通信时为`2`，通过[--http3 / --http3-only](../../sakura-script/misc/bang-execute-http-options-URL.note.md)指定并通过HTTP/3通信时为`3`。
- **url_effective**: 最后尝试获取的URL。跟随重定向时为目标URL。不包含用户名和密码，也不包含通过`--param`附加的参数。
- **num_redirects**: 跟随重定向的次数。为0时也会包含。连接失败的重定向目标也计入次数。
- **redirect_url_N**: 第N个重定向目标URL（绝对URL）。N从1到`num_redirects`。不包含用户名和密码。
- **content_type**: 响应的`Content-Type`头的完整值（含参数）。
- **content_encoding**: 实际解码的content-coding（如`gzip`、`br`）。未压缩时不包含。
- **size_download**: 接收的正文的字节数。压缩时为解码前的传输量。未读取正文的响应（HEAD、204、304）不包含此键。
- **speed_download**: `size_download`除以`time_total`所得的每秒字节数（整数）。
- **remote_ip**: 连接目标的IP地址。通过HTTP代理或HTTPS代理时，为代理的地址。
- **remote_port**: 连接目标的端口号。与`remote_ip`一样，通过代理时为代理的端口。
- **ssl_version**: 协商出的TLS版本（如`TLSv1.3`）。未使用TLS时不包含。
- **time_namelookup**: 从开始获取到名称解析完成的时间。
- **time_connect**: 从开始获取到TCP连接完成的时间。
- **time_appconnect**: 从开始获取到TLS握手完成的时间。未使用TLS时不包含。
- **time_starttransfer**: 从开始获取到接收最终响应的第1个字节的时间。
- **time_total**: 从开始获取到结束的时间。
- **errormsg**: 失败的补充信息（如`connect() Failed.`）。证书验证失败时，末尾会附带原因（如`TLS handshake failed. Retry limit reached. (certificate verify failed: self-signed certificate)`，原因使用OpenSSL的原文）。没有补充信息时不包含。它不同于Failure事件的`Reference4`中的错误名，内容将来可能发生变化。

## 时间表示法

以`time_`开头的值以秒为单位，保留小数点后3位（例如：`0.164`）。其含义与cURL的`%{time_total}`等变量相同。不通知比毫秒更精细的值。

各值是从开始获取起的累计时间，而非互不重叠的阶段长度。相加的结果不一定等于`time_total`。

- “开始获取的时点”是开始连接之前。
- 跟随重定向时，`time_namelookup`、`time_connect`、`time_appconnect`、`time_starttransfer`对应最后一次连接并发送的请求。`time_total`是整体时间。
- 如复用连接等情况下，在开始获取之前已完成的阶段，其值为0。

**対応:** SSP 2.9.47
