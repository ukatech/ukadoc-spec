# OnExecuteHTTPSSLInfo

**カテゴリ:** 其他通信事件

即使获取失败（HTTP 响应不是 200），由于 SSL/TLS 层面的连接成功，仍会发送通知。

即使通过 --async 或 --sync 指定以 On 开头的 ID，事件名也不会替换，始终通过本事件通知。请通过 Reference0 判断对应的是哪个请求。

\[2.9.47\] 通知最后连接的对象的 TLS 信息。如果重定向后变为非 TLS 连接，则不会通知。在此之前，由于获取完成并关闭连接后才准备通知，即使是 https 连接也不会通知。

- **Reference0**: async ID（没有则为空）
- **Reference1**: 获取的 URL
- **Reference2**: http 响应代码（出错时也会通知）
- **Reference3**: 通信版本。所用密码套件支持的最低 TLS 版本，例如 "TLSv1.2" 或 "TLSv1.3"。这不是实际协商的版本（协商的版本可通过 [OnExecuteHTTPInfo](OnExecuteHTTPInfo.md) 的 `ssl_version` 获取）。
- **Reference4**: 加密方式<br />
  例：TLS_AES_256_GCM_SHA384、ECDHE-ECDSA-AES256-GCM-SHA384
- **Reference5**: 证书主体。要确认名称，可提取 /O= 后面的字符串<br />
  给程序员：此处为 OpenSSL 的 X509_NAME_oneline 的输出结果<br />
  例：/1.3.6.1.4.1.311.60.2.1.3=US/1.3.6.1.4.1.311.60.2.1.2=Delaware/businessCategory=Private Organization/serialNumber=4337446/C=US/postalCode=94107/ST=California/L=San Francisco/street=795 Folsom St, Suite 600/O=Twitter, Inc./OU=Twitter Operations/CN=twitter.com
- **Reference6**: 有效期开始日期和时间，年,月,日,时,分,秒<br />
  例：2011,7,7,9,0,0
- **Reference7**: 有效期结束日期和时间，年,月,日,时,分,秒<br />
  例：2012,7,28,8,59,59
- **Reference8**: 证书颁发者。要确认名称，可提取 /O= 后面的字符串<br />
  给程序员：此处为 OpenSSL 的 X509_NAME_oneline 的输出结果<br />
  例：/C=US/O=VeriSign, Inc./OU=VeriSign Trust Network/OU=Terms of use at https://www.verisign.com/rpa (c)06/CN=VeriSign Class 3 Extended Validation SSL CA
- **Reference9 (2.4.51～)**: 按顺序列出证书链中的 CommonName(CN)，以逗号分隔

**対応:** SSP
