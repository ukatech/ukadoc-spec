# response

## 示例

```
SHIORI/3.0 200 OK
Charset: UTF-8
Sender: AYA
Value: \1\s[10]\0\s[0]\e
```

※换行符为 CR+LF。<br />
※末尾必须以空行结束（与前一行的终止符合计为 (CR+LF)x2）。

- **状态码**: 与 HTTP 一样，200 段表示成功，其他状态码表示某种失败（错误）。<br />
  目前主要使用的状态码如下。

  - **200**: 200 OK<br />
    成功，有返回值（Value）。
  - **204**: 204 No Content<br />
    成功，无返回值。
  - **311**: 311 Not Enough<br />
    在 ID: OnTeach（SHIORI/2 系列的 TEACH 方法）中，表示需要进一步的附加信息。<br />
    重新打开输入框询问用户，输入完成后添加包含输入字符串的 Reference。
  - **312**: 312 Advice<br />
    在 ID: OnTeach（SHIORI/2 系列的 TEACH 方法）中，表示最近输入的字符串无法解析，应予以丢弃。<br />
    丢弃最后一个 Reference，重新打开输入框询问用户，输入完成后添加包含输入字符串的 Reference。
  - **400**: 400 Bad Request<br />
    请求字符串无法解析。
  - **500**: 500 Internal Server Error<br />
    SHIORI 内部发生了某种错误，无法返回响应。

- **Charset**: 字符编码。建议放在第一行，或至少放在包含 ASCII 范围外字符的行之前。

- **Sender**: 发送方。通常是 SHIORI 的名称。

- **Value**: 要说出的脚本。

- **ValueNotify \[SSP 扩展 2.5.35\]**: *\[实验性功能\]*<br />
  即使请求方法为 NOTIFY，也能执行 Sakura Script 的扩展功能。<br />
  通过此头字段返回 Sakura Script 时，脚本会立即执行。GET 的情况下，会在执行 Value 头字段中的脚本之前执行。<br />
  可执行的标签极为有限，其他标签和所有其他字符串都会被忽略。<br />
  <del>方法不是 NOTIFY 或已存在 Value 头字段时会被忽略。</del> 2.6.76 中取消了限制<br />
  目前可执行的标签如下：

  - `\![sound]`
  - `\![set,trayicon]`
  - `\![set,trayballoon]`
  - `\![raise]`
  - `\![raiseother]`
  - `\![raiseplugin]`
  - `\![timerraiseother]`
  - `\![timerraiseplugin]`
  - `\![notify]`
  - `\![notifyother]`
  - `\![notifyplugin]`
  - `\![get,property]` ＋2.6.82
  - `\![set,property]` ＋2.6.82
  - `\![gamepad,keyassign]` ＋2.9.45
  - `\![gamepad,keyunassign]` ＋2.9.45
  - `\![gamepad,keyclear]` ＋2.9.45

- **SecurityLevel \[SSP 扩展\]**: 以下之一。

  - **local**: 相当于来自运行所在终端内部的脚本的安全级别。
  - **external**: 相当于来自运行所在终端外部的脚本的安全级别。

  要说出的脚本的 SecurityLevel。为 external 时，部分脚本因安全功能而无法执行。

- **Marker \[SSP 扩展\]**: 要显示在 balloon 标记（balloon 下方的附加信息）中的字符串。

- **ErrorLevel \[SSP 扩展\]**: SHIORI 内部发生的错误的级别。为以下之一。要表示多个错误时，用字节值 1 分隔。

  - **info**: 信息。不是错误。
  - **notice**: 通知。虽难称为错误，但需要修正的描述等。
  - **warning**: 警告。存在描述错误等问题，处理虽未停止，但最好加以解决。
  - **error**: 普通错误。因描述错误等导致某些处理停止且无法继续。
  - **critical**: 严重错误。比 error 更严重，最好立即采取措施。

  存在此头字段时，会通知用户发生了某种错误。<br />
  用户可以更改触发通知的级别设置。通常为 error 及以上。<br />
  在 SSP 中，错误会记录到错误日志，错误图标会出现在通知区域。

- **ErrorDescription \[SSP 扩展\]**: SHIORI 内部发生的错误的详细信息。仅在存在 ErrorLevel 时有效。<br />
  要表示多个错误时，用字节值 1 分隔。<br />
  ErrorLevel 和 ErrorDescription 的元素数量必须相同。

- **BalloonOffset \[SSP 扩展\]**: balloon 的偏移值 (X,Y)。

- **Reference0**: 要发送 Communicate 时，接收方 ghost 的 `\0` 侧的名称。

- **Reference1～**: Communicate 的附加信息。<br />
  响应的 Reference1＝SSTP Communicate 的 Reference0＝接收方的 OnCommunicate 的 Reference2<br />
  注意，由于兼容性问题，编号会如上所示发生偏移。

- **Age \[SSP 扩展\]**: Communicate 的代数。首次为零。每次往返交互时 +1。<br />
  虽是 SSP 扩展，但实际上是 SHIORI/2.x 兼容处理。

- **MarkerSend \[SSP 扩展\]**: Communicate 期间要显示在“对方”侧的 balloon 标记字符串。<br />
  作为 SSTP 的 Marker 头字段发送。

- **X-SSTP-PassThru-(任意字符串) \[SSP 2.5.03～扩展\]**: 仅当响应由 SSTP 发来的事件通知时，此头字段会原样添加到 SSTP 响应中。<br />
  非 SSTP 时会被忽略。<br />
  可以指定多个头字段，但要返回多个头字段时，应使用不同的头字段名。<br />
  （旧头字段名：X-SSTP-Return- 计划废止）
