# OnExecuteHTTPSSLInfo

**カテゴリ:** 其他通信事件

即使获取失败（HTTP响应不是200），由于SSL/TLS层面连接成功，也会收到通知。

即使使用--async或--sync指定以On开头的ID，事件名也不会被替换，始终通过本事件通知。请通过Reference0判断对应的请求。

\[2.9.47\] 通知最后连接的对方的TLS信息。重定向后切换到非TLS连接时不通知。在此之前，由于是在获取完成并关闭连接后才准备通知，因此即使是https连接也不会通知。即使连接因证书验证失败，也会通知对方的证书信息（Reference3及之后，限于能获取到的信息）。此时Reference2为`sslverify`，随后会通知[OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)。

- **Reference0**: async ID（没有则为空）
- **Reference1**: 获取的URL
- **Reference2**: http响应代码（出错时也会通知）。因证书验证失败而未能建立TLS连接时（\[2.9.47\]），由于没有响应，填入`sslverify`。原因填入[OnExecuteHTTPInfo](OnExecuteHTTPInfo.md)的`errormsg`（附加`--info`时）
- **Reference3**: 通信版本。所用加密套件支持的最低TLS版本，填入"TLSv1.2"或"TLSv1.3"等。并非实际协商的版本（协商的版本可通过[OnExecuteHTTPInfo](OnExecuteHTTPInfo.md)的`ssl_version`获知）。
- **Reference4**: 加密方法<br />
  例：TLS_AES_256_GCM_SHA384、ECDHE-ECDSA-AES256-GCM-SHA384
- **Reference5**: 颁发对象 要确认名称时，可提取/O=后面的字符串<br />
  面向程序员：填入经OpenSSL的X509_NAME_oneline处理后的结果<br />
  例：/1.3.6.1.4.1.311.60.2.1.3=US/1.3.6.1.4.1.311.60.2.1.2=Delaware/businessCategory=Private Organization/serialNumber=4337446/C=US/postalCode=94107/ST=California/L=San Francisco/street=795 Folsom St, Suite 600/O=Twitter, Inc./OU=Twitter Operations/CN=twitter.com
- **Reference6**: 有效期开始日期时间 年,月,日,时,分,秒<br />
  例：2011,7,7,9,0,0
- **Reference7**: 有效期结束日期时间 年,月,日,时,分,秒<br />
  例：2012,7,28,8,59,59
- **Reference8**: 颁发者 要确认名称时，可提取/O=后面的字符串<br />
  面向程序员：填入经OpenSSL的X509_NAME_oneline处理后的结果<br />
  例：/C=US/O=VeriSign, Inc./OU=VeriSign Trust Network/OU=Terms of use at https://www.verisign.com/rpa (c)06/CN=VeriSign Class 3 Extended Validation SSL CA
- **Reference9 (2.4.51～)**: 按顺序列出证书链的CommonName(CN)，以逗号分隔
- **Reference10 (2.9.50～)**: 证书序列号。使用大写十六进制，无分隔符<br />
  例：FB3A17E4DCC74B6810C9B065269B22B4
- **Reference11 (2.9.50～)**: 证书(DER)的SHA-256指纹。64位大写十六进制数
- **Reference12 (2.9.50～)**: 证书(DER)的SHA-1指纹。40位大写十六进制数
- **Reference13 (2.9.50～)**: 证书的SCT（Signed Certificate Timestamp，证书已注册到CT日志的证据）列表。每条记录的格式为“日志ID\[字节值1\]时间戳\[字节值1\]来源”，记录之间以字节值2分隔。没有SCT时（如自签名证书）为空。
  - 日志ID: CT日志的标识符（32字节）经Base64编码后的值。与CT日志列表(log_list.json)中的log_id格式相同
  - 时间戳: CT日志接收时的日期时间。自UTC 1970年1月1日0时起的毫秒数
  - 来源: embedded（嵌入在证书中）、ocsp（包含在OCSP装订响应中）。将来可能增加其他值

  例：ABpdGhwtk3W2SFV4+C9xoa5u7zl9KXyK4xV7yt7hoB4=\[字节值1\]1796031425359\[字节值1\]embedded\[字节值2\]jspHC6zeavOiBrCkeoS3Rv4fxr+VPiXmm07kAkjzxug=\[字节值1\]1796031425924\[字节值1\]embedded

Reference10～13用于将证书与CT(Certificate Transparency)日志进行核对。CT日志中通常只注册了预证书(precertificate)，而不是最终证书。因此，用Reference11或Reference12的指纹查找不到时，可用Reference10的序列号和Reference8的颁发者查找。

**対応:** SSP
