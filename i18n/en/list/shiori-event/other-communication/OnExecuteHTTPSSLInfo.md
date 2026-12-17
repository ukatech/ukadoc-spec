# OnExecuteHTTPSSLInfo

**カテゴリ:** Other communication events

This event is sent even if retrieval fails (the HTTP response is not 200), because the connection succeeded at the SSL/TLS level.

Even if an ID beginning with On is specified with --async or --sync, the event name is not replaced; this event is always sent. Use Reference0 to identify the request.

\[2.9.47\] Reports TLS information for the last peer connected to. No event is sent if a redirect switches to a non-TLS connection. Previously, the event was not sent even for https connections because the notification was prepared after retrieval had finished and the connection had been closed. Even if certificate verification fails, available information about the peer's certificate (Reference3 onward) is reported. In this case, Reference2 is `sslverify`, followed by an [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md) event.

- **Reference0**: async ID (empty if absent)
- **Reference1**: Retrieval URL
- **Reference2**: HTTP response code (reported even on error). If certificate verification fails and the TLS connection is not established (\[2.9.47\]), this contains `sslverify` because there is no response. The reason is provided in `errormsg` in [OnExecuteHTTPInfo](OnExecuteHTTPInfo.md) (when `--info` is specified).
- **Reference3**: Protocol version. This is the minimum TLS version supported by the cipher suite used, such as "TLSv1.2" or "TLSv1.3". It is not the actual negotiated version (which is available in `ssl_version` in [OnExecuteHTTPInfo](OnExecuteHTTPInfo.md)).
- **Reference4**: Encryption method<br />
  Example: TLS_AES_256_GCM_SHA384, ECDHE-ECDSA-AES256-GCM-SHA384
- **Reference5**: Subject. To obtain the name, extract the string following /O=.<br />
  For programmers: This contains the result of passing the name to OpenSSL's X509_NAME_oneline.<br />
  Example: /1.3.6.1.4.1.311.60.2.1.3=US/1.3.6.1.4.1.311.60.2.1.2=Delaware/businessCategory=Private Organization/serialNumber=4337446/C=US/postalCode=94107/ST=California/L=San Francisco/street=795 Folsom St, Suite 600/O=Twitter, Inc./OU=Twitter Operations/CN=twitter.com
- **Reference6**: Validity start date and time: year, month, day, hour, minute, second<br />
  Example: 2011,7,7,9,0,0
- **Reference7**: Validity end date and time: year, month, day, hour, minute, second<br />
  Example: 2012,7,28,8,59,59
- **Reference8**: Issuer. To obtain the name, extract the string following /O=.<br />
  For programmers: This contains the result of passing the name to OpenSSL's X509_NAME_oneline.<br />
  Example: /C=US/O=VeriSign, Inc./OU=VeriSign Trust Network/OU=Terms of use at https://www.verisign.com/rpa (c)06/CN=VeriSign Class 3 Extended Validation SSL CA
- **Reference9 (2.4.51～)**: Certificate chain: CommonName(CN) values listed in order, separated by commas
- **Reference10 (2.9.50～)**: Certificate serial number, in uppercase hexadecimal without separators<br />
  Example: FB3A17E4DCC74B6810C9B065269B22B4
- **Reference11 (2.9.50～)**: SHA-256 fingerprint of the certificate (DER), as 64 uppercase hexadecimal digits
- **Reference12 (2.9.50～)**: SHA-1 fingerprint of the certificate (DER), as 40 uppercase hexadecimal digits
- **Reference13 (2.9.50～)**: List of the certificate's SCTs (Signed Certificate Timestamps, evidence that the certificate was registered in a CT log). Each entry has the form "log ID\[byte value 1\]timestamp\[byte value 1\]origin", and entries are separated by byte value 2. Empty if there are no SCTs (such as for a self-signed certificate).
  - Log ID: The CT log identifier (32 bytes), encoded in Base64. Same format as log_id in the CT log list (log_list.json)
  - Timestamp: The date and time the CT log accepted the entry, in milliseconds since January 1, 1970, 00:00 UTC
  - Origin: embedded (embedded in the certificate), ocsp (included in the OCSP stapling response). Other values may be added.

  Example: ABpdGhwtk3W2SFV4+C9xoa5u7zl9KXyK4xV7yt7hoB4=\[byte value 1\]1796031425359\[byte value 1\]embedded\[byte value 2\]jspHC6zeavOiBrCkeoS3Rv4fxr+VPiXmm07kAkjzxug=\[byte value 1\]1796031425924\[byte value 1\]embedded

Reference10～13 are used to match the certificate against CT (Certificate Transparency) logs. CT logs often contain only the precertificate, not the final certificate. Therefore, if a search by the fingerprint in Reference11 or Reference12 does not find it, search by the serial number in Reference10 and the issuer in Reference8.

**対応:** SSP
