# OnExecuteHTTPSSLInfo

**カテゴリ:** Other communication events

This event is sent even if the fetch fails (the HTTP response is not 200), because the connection succeeded at the SSL/TLS level.

Even if an ID starting with On is specified with --async or --sync, the event name is not replaced; this event is always sent. Use Reference0 to identify the request.

\[2.9.47\] Reports TLS information for the last peer connected to. It is not sent if a redirect switches to a non-TLS connection. Previously, the notification was prepared after the fetch had finished and the connection had closed, so it was not sent even for https connections. Even if certificate verification fails, available information about the peer's certificate (Reference3 onward) is reported. In this case, Reference2 is `sslverify`, followed by [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md).

- **Reference0**: async ID (empty if absent)
- **Reference1**: Fetch URL
- **Reference2**: HTTP response code (reported even on error). If certificate verification fails and the TLS connection is not established (\[2.9.47\]), this contains `sslverify` because there is no response. The reason is included in `errormsg` of [OnExecuteHTTPInfo](OnExecuteHTTPInfo.md) (when `--info` is specified).
- **Reference3**: Communication version. The minimum TLS version supported by the cipher suite used, such as "TLSv1.2" or "TLSv1.3". This is not the actual negotiated version (the negotiated version is available in `ssl_version` of [OnExecuteHTTPInfo](OnExecuteHTTPInfo.md)).
- **Reference4**: Encryption method<br />
  Examples: TLS_AES_256_GCM_SHA384, ECDHE-ECDSA-AES256-GCM-SHA384
- **Reference5**: Subject. To check the name, extract the string following /O=.<br />
  For programmers: This contains the result of passing the name through OpenSSL's X509_NAME_oneline.<br />
  Example: /1.3.6.1.4.1.311.60.2.1.3=US/1.3.6.1.4.1.311.60.2.1.2=Delaware/businessCategory=Private Organization/serialNumber=4337446/C=US/postalCode=94107/ST=California/L=San Francisco/street=795 Folsom St, Suite 600/O=Twitter, Inc./OU=Twitter Operations/CN=twitter.com
- **Reference6**: Validity start date and time: year, month, day, hour, minute, second<br />
  Example: 2011,7,7,9,0,0
- **Reference7**: Validity end date and time: year, month, day, hour, minute, second<br />
  Example: 2012,7,28,8,59,59
- **Reference8**: Issuer. To check the name, extract the string following /O=.<br />
  For programmers: This contains the result of passing the name through OpenSSL's X509_NAME_oneline.<br />
  Example: /C=US/O=VeriSign, Inc./OU=VeriSign Trust Network/OU=Terms of use at https://www.verisign.com/rpa (c)06/CN=VeriSign Class 3 Extended Validation SSL CA
- **Reference9 (2.4.51～)**: Certificate chain CommonNames (CN), listed in order and separated by commas

**対応:** SSP
