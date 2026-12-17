# OnExecuteHTTPSSLInfo

**カテゴリ:** 其他通信事件

即使获取失败（HTTP 响应不是 200），由于 SSL/TLS 级别的连接已成功建立，也会发送通知。

即使用 --async 或 --sync 指定以 On 开头的 ID，事件名也不会被替换，始终通过本事件通知。请通过 Reference0 判断对应的请求。

\[2.9.47\] 通知最后连接的对端的 TLS 信息。如果重定向后改为非 TLS 连接，则不会通知。在此版本之前，由于在获取结束并关闭连接后才准备通知，即使是 https 连接也不会通知。即使连接的证书验证失败，也会通知对端证书的信息（Reference3 及之后的字段，仅限能获取的信息）。此时 Reference2 为 `sslverify`，随后会通知 [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)。

- **Reference0**: async ID（没有则为空）
- **Reference1**: 获取的 URL
- **Reference2**: http 响应代码（发生错误时也会通知）。证书验证失败导致 TLS 连接未建立时（\[2.9.47\]），由于没有响应，该字段为 `sslverify`。原因存入 [OnExecuteHTTPInfo](OnExecuteHTTPInfo.md) 的 `errormsg`（指定 `--info` 时）
- **Reference3**: 通信版本。使用的密码套件所支持的最低 TLS 版本，例如 "TLSv1.2" 或 "TLSv1.3"。并非实际协商出的版本（协商出的版本可通过 [OnExecuteHTTPInfo](OnExecuteHTTPInfo.md) 的 `ssl_version` 查看）。
- **Reference4**: 加密方式<br />
  例：TLS_AES_256_GCM_SHA384、ECDHE-ECDSA-AES256-GCM-SHA384
- **Reference5**: 颁发对象。如需确认名称，可提取 /O= 后面的字符串<br />
  面向程序员：该字段是传入 OpenSSL 的 X509_NAME_oneline 后得到的结果<br />
  例：/1.3.6.1.4.1.311.60.2.1.3=US/1.3.6.1.4.1.311.60.2.1.2=Delaware/businessCategory=Private Organization/serialNumber=4337446/C=US/postalCode=94107/ST=California/L=San Francisco/street=795 Folsom St, Suite 600/O=Twitter, Inc./OU=Twitter Operations/CN=twitter.com
- **Reference6**: 有效期开始日期和时间，年,月,日,时,分,秒<br />
  例：2011,7,7,9,0,0
- **Reference7**: 有效期结束日期和时间，年,月,日,时,分,秒<br />
  例：2012,7,28,8,59,59
- **Reference8**: 颁发者。如需确认名称，可提取 /O= 后面的字符串<br />
  面向程序员：该字段是传入 OpenSSL 的 X509_NAME_oneline 后得到的结果<br />
  例：/C=US/O=VeriSign, Inc./OU=VeriSign Trust Network/OU=Terms of use at https://www.verisign.com/rpa (c)06/CN=VeriSign Class 3 Extended Validation SSL CA
- **Reference9 (2.4.51～)**: 证书链，按顺序列出 CommonName(CN)，以逗号分隔
- **Reference10 (2.9.50～)**: 证书的序列号。大写十六进制，无分隔符<br />
  例：FB3A17E4DCC74B6810C9B065269B22B4
- **Reference11 (2.9.50～)**: 证书（DER）的 SHA-256 指纹。64 位大写十六进制数
- **Reference12 (2.9.50～)**: 证书（DER）的 SHA-1 指纹。40 位大写十六进制数
- **Reference13 (2.9.50～)**: 证书的 SCT（Signed Certificate Timestamp，证书已登记到 CT 日志的证明）列表。每条记录的格式为“日志 ID\[字节值1\]时间戳\[字节值1\]来源”，记录之间以字节值 2 分隔。没有 SCT 时（如自签名证书）为空。
  - 日志 ID: CT 日志的标识符（32 字节）的 Base64 编码。与 CT 日志列表（log_list.json）中的 log_id 格式相同
  - 时间戳: CT 日志接受记录的日期和时间。以自 UTC 1970 年 1 月 1 日 0 时起经过的毫秒数表示
  - 来源: embedded（嵌入在证书中）、ocsp（包含在 OCSP 装订响应中）。将来可能增加其他值

  例：ABpdGhwtk3W2SFV4+C9xoa5u7zl9KXyK4xV7yt7hoB4=\[字节值1\]1796031425359\[字节值1\]embedded\[字节值2\]jspHC6zeavOiBrCkeoS3Rv4fxr+VPiXmm07kAkjzxug=\[字节值1\]1796031425924\[字节值1\]embedded

Reference10～13 用于将证书与 CT（Certificate Transparency）日志进行比对。CT 日志中通常只登记了预证书（precertificate），而不是最终证书。因此，如果使用 Reference11 或 Reference12 的指纹查找不到，可使用 Reference10 的序列号和 Reference8 的颁发者查找。

- **Reference14 (2.9.51～)**: Windows 确认的证书吊销状态。该字段包含 Windows 获取 CRL 或 OCSP 后对证书链中的证书（根证书除外）进行检查的结果。未检查时（Windows 7 及以前版本、使用 `--insecure` 首次连接时等）为空。检查结果按证书缓存 1 小时，因此即使是恢复会话的连接或指定了 `--insecure` 的连接，也会包含该期间内的检查结果。
  - good: 未吊销
  - revoked: 已吊销
  - distrusted: 明确不受信任，例如被列入 Windows 的“不受信任的证书”
  - unknown: 因离线或超时而无法确认吊销状态
- **Reference15 (2.9.51～)**: OCSP 装订（服务器在 TLS 握手时一并发送的吊销状态证明）的内容。服务器未发送时（许多服务器不会发送）以及指定了 `--insecure` 时为空。
  - good: 未吊销
  - revoked: 已吊销
  - unknown: 响应者（OCSP 响应器）不知道此证书
  - invalid: 响应不可用（无法验证签名、没有关于此证书的响应、不在有效期内等）
- **Reference16 (2.9.51～)**: Reference15 为 revoked 时的吊销日期和时间，年,月,日,时,分,秒。其他情况为空
- **Reference17 (2.9.51～)**: Reference15 为 revoked 时的吊销原因。该字段为 RFC 5280 的 CRLReason 名称，例如 keyCompromise（私钥泄露）、superseded（已替换）、cessationOfOperation（停止运营）。响应中没有原因时及其他情况为空
- **Reference18 (2.9.51～)**: OCSP 装订响应的创建日期和时间（thisUpdate），年,月,日,时,分,秒。Reference15 为空时为空
- **Reference19 (2.9.51～)**: OCSP 装订响应的有效期结束日期和时间（nextUpdate），年,月,日,时,分,秒。响应中没有此字段或 Reference15 为空时为空

使用已吊销证书的网站会因证书验证失败而无法连接。此时，Reference2 为 `sslverify`，Reference14 或 Reference15 为 revoked。如果 Reference14 和 Reference15 均为空，表示无法确认，而非未吊销。

**対応:** SSP
