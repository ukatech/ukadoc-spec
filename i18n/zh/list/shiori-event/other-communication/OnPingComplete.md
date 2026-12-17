# OnPingComplete

**カテゴリ:** 其他通信事件

`\![execute,ping]`完成指定次数的ping时触发。

- **Reference0**: --event指定的原始字符串
- **Reference1**: 源地址 \[`\1`\] 总发送次数 \[`\1`\] 成功次数 \[`\1`\] 失败次数；\[`\1`\]为字节值1
- **Reference2**: “OK”或错误信息 \[`\1`\] 响应源地址 \[`\1`\] RTT（往返所需时间，单位ms）；\[`\1`\]为字节值1<br />
  从Reference2开始，记录每次已发送的Ping的信息。Progress事件中的信息不完整。<br />
  错误信息请参阅[ICMP_ECHO_REPLY Structure的Status字段](https://learn.microsoft.com/ja-jp/windows/win32/api/ipexport/ns-ipexport-icmp_echo_reply)。

**対応:** SSP
