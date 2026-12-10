# OnExecuteHTTPInfo

**カテゴリ:** 其他通信事件

每次使用`--info`选项获取数据时，无论成功还是失败，都会触发一次。以与cURL的`-w`可用变量（如`%{time_total}`）相同的名称通知传输信息。

如果触发[OnExecuteHTTPSSLInfo](OnExecuteHTTPSSLInfo.md)，则紧接其后、在[OnExecuteHTTPComplete](OnExecuteHTTPComplete.md)或[OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)之前通知。如果未尝试获取数据，例如同一URL的获取已在进行中，导致Reference4为`downloading`的失败，则不会触发。

即使通过--async或--sync指定以On开头的ID，也不会替换事件名，始终通过本事件通知。请通过Reference0和Reference1的组合判断对应的获取操作。

- **Reference0**: async ID（没有则为空）
- **Reference1**: 获取的URL
- **Reference2～**: 每个Reference包含一条由`键`、字节值1、`值`依次组成的字符串。

Reference2及后续项遵循以下规则。

- 键始终唯一，不会出现多个相同的键。多个值使用`名称_N`（N从1开始）表示，数量通过另一个键通知。
- 不保证排列顺序。ghost应按键查找值，并忽略未知的键。
- 不包含无法获取值的键以及不适用于该次获取的键。
- 值不包含字节值1和换行符。

## 键

名称与cURL的`-w`变量一致。cURL中不存在的`ssl_version`、`content_encoding`、`redirect_url_N`是采用相近名称的自定义键。

- **response_code**: 最终响应的状态码（十进制）。没有响应时不包含。
- **http_version**: `1.1`或`2`。仅在通过HTTP/2通信时为`2`。
- **url_effective**: 最后尝试获取的URL。跟随重定向时为重定向目标URL。不包含用户名和密码，也不包含通过`--param`添加的参数。
- **num_redirects**: 跟随重定向的次数。即使为0也包含。连接失败的重定向目标也计入。
- **redirect_url_N**: 第N个重定向目标URL（绝对URL）。N从1到`num_redirects`。不包含用户名和密码。
- **content_type**: 响应的`Content-Type`头的完整值（含参数）。
- **content_encoding**: 实际解码的content-coding（如`gzip`、`br`）。未压缩时不包含。
- **size_download**: 收到的正文的字节数。压缩时为解码前的传输量。未读取正文的响应（HEAD、204、304）不包含。
- **speed_download**: `size_download`除以`time_total`所得的每秒字节数（整数）。
- **remote_ip**: 连接目标的IP地址。通过HTTP代理或HTTPS代理连接时，为代理地址。
- **remote_port**: 连接目标的端口号。与`remote_ip`一样，通过代理连接时为代理端口。
- **ssl_version**: 协商后的TLS版本（如`TLSv1.3`）。非TLS连接时不包含。
- **time_namelookup**: 从开始获取到名称解析完成的时间。
- **time_connect**: 从开始获取到TCP连接完成的时间。
- **time_appconnect**: 从开始获取到TLS握手完成的时间。非TLS连接时不包含。
- **time_starttransfer**: 从开始获取到收到最终响应的第一个字节的时间。
- **time_total**: 从开始获取到结束的时间。
- **errormsg**: 失败的补充信息（如`connect() Failed.`）。没有补充信息时不包含。这与Failure事件的`Reference4`中的错误名称不同，内容将来可能变更。

## 时间表示

以`time_`开头的值以秒为单位，保留小数点后3位（例：`0.164`）。含义与cURL的`%{time_total}`等变量相同。不会通知比毫秒更精细的值。

各值都是从开始获取时起计算的累计时间，而非互不重叠的各阶段时长。它们相加的结果不一定等于`time_total`。

- “开始获取的时刻”是开始连接的前一刻。
- 跟随重定向时，`time_namelookup`、`time_connect`、`time_appconnect`、`time_starttransfer`对应最后一次连接并发送的请求。`time_total`是整个过程的时间。
- 在复用连接等情况下，开始获取前已完成的阶段为0。

**対応:** SSP 2.9.47
