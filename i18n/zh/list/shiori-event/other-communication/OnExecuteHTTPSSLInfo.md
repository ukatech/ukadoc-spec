# OnExecuteHTTPSSLInfo

**カテゴリ:** 其他通信事件

即使获取失败（HTTP响应不是200），由于SSL/TLS层面的连接已成功，仍会通知。

即使在--async或--sync中指定以On开头的ID，事件名也不会被替换，始终通过本事件通知。应通过Reference0判断属于哪个请求。

\[2.9.47\] 通知最后连接的对端的TLS信息。重定向后改为非TLS连接时不会通知。在此之前，由于在获取结束并关闭连接后才准备通知，即使是https连接也不会通知。即使连接的证书验证失败，也会通知对端证书的信息（Reference3及之后的内容；仅限取得的信息）。此时Reference2为`sslverify`，随后会通知[OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)。

- **Reference0**: async ID（没有则为空）
- **Reference1**: 获取的URL
- **Reference2**: http响应码（出错时也会通知）。证书验证失败导致TLS连接未建立时（\[2.9.47\]），由于没有响应，填入`sslverify`。原因填入[OnExecuteHTTPInfo](OnExecuteHTTPInfo.md)的`errormsg`（使用`--info`时）
- **Reference3**: 通信版本。所用密码套件支持的最低TLS版本，填入"TLSv1.2"或"TLSv1.3"等。不是实际协商的版本（协商的版本可通过[OnExecuteHTTPInfo](OnExecuteHTTPInfo.md)的`ssl_version`获知）。
- **Reference4**: 加密方式<br />
  例：TLS_AES_256_GCM_SHA384、ECDHE-ECDSA-AES256-GCM-SHA384
- **Reference5**: 颁发对象 如需确认名称，可提取/O=后面的字符串<br />
  面向程序员：填入经OpenSSL的X509_NAME_oneline处理后的结果<br />
  例：/1.3.6.1.4.1.311.60.2.1.3=US/1.3.6.1.4.1.311.60.2.1.2=Delaware/businessCategory=Private Organization/serialNumber=4337446/C=US/postalCode=94107/ST=California/L=San Francisco/street=795 Folsom St, Suite 600/O=Twitter, Inc./OU=Twitter Operations/CN=twitter.com
- **Reference6**: 有效期开始日期时间 年,月,日,时,分,秒<br />
  例：2011,7,7,9,0,0
- **Reference7**: 有效期结束日期时间 年,月,日,时,分,秒<br />
  例：2012,7,28,8,59,59
- **Reference8**: 颁发者 如需确认名称，可提取/O=后面的字符串<br />
  面向程序员：填入经OpenSSL的X509_NAME_oneline处理后的结果<br />
  例：/C=US/O=VeriSign, Inc./OU=VeriSign Trust Network/OU=Terms of use at https://www.verisign.com/rpa (c)06/CN=VeriSign Class 3 Extended Validation SSL CA
- **Reference9 (2.4.51～)**: 证书链 按顺序列出CommonName(CN)，以逗号分隔

**対応:** SSP
