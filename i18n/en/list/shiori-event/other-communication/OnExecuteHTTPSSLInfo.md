# OnExecuteHTTPSSLInfo

**カテゴリ:** Other communication events

This event is raised even if retrieval fails (the HTTP response is not 200), because the connection succeeded at the SSL/TLS level.

Even if an ID beginning with On is specified with --async or --sync, the event name is not replaced and this event is always raised. Use Reference0 to identify the request.

\[2.9.47\] Reports TLS information for the last peer connected to. No event is raised if a redirect changes the connection to a non-TLS connection. Previously, the event was prepared after retrieval finished and the connection was closed, so it was not raised even for an https connection. Even if certificate verification fails, the available information about the peer's certificate (Reference3 onward) is reported. In this case, Reference2 is `sslverify`, followed by [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md).

- **Reference0**: async ID (empty if absent)
- **Reference1**: Retrieval URL
- **Reference2**: http response code (reported even on error). If certificate verification fails and the TLS connection is not established (\[2.9.47\]), this is `sslverify` because there is no response. The reason is in `errormsg` in [OnExecuteHTTPInfo](OnExecuteHTTPInfo.md) (when `--info` is specified).
- **Reference3**: Protocol version. This is the minimum TLS version supported by the cipher suite used, such as "TLSv1.2" or "TLSv1.3". It is not the actual negotiated version (which is available in `ssl_version` in [OnExecuteHTTPInfo](OnExecuteHTTPInfo.md)).
- **Reference4**: Encryption method<br />
  Example: TLS_AES_256_GCM_SHA384, ECDHE-ECDSA-AES256-GCM-SHA384
- **Reference5**: Subject. To check the name, extract the string following /O=<br />
  For programmers: This is the result of passing the name to OpenSSL's X509_NAME_oneline<br />
  Example: /1.3.6.1.4.1.311.60.2.1.3=US/1.3.6.1.4.1.311.60.2.1.2=Delaware/businessCategory=Private Organization/serialNumber=4337446/C=US/postalCode=94107/ST=California/L=San Francisco/street=795 Folsom St, Suite 600/O=Twitter, Inc./OU=Twitter Operations/CN=twitter.com
- **Reference6**: Validity start date and time: year,month,day,hour,minute,second<br />
  Example: 2011,7,7,9,0,0
- **Reference7**: Validity end date and time: year,month,day,hour,minute,second<br />
  Example: 2012,7,28,8,59,59
- **Reference8**: Issuer. To check the name, extract the string following /O=<br />
  For programmers: This is the result of passing the name to OpenSSL's X509_NAME_oneline<br />
  Example: /C=US/O=VeriSign, Inc./OU=VeriSign Trust Network/OU=Terms of use at https://www.verisign.com/rpa (c)06/CN=VeriSign Class 3 Extended Validation SSL CA
- **Reference9 (2.4.51～)**: Certificate chain CommonName (CN) values listed in order, separated by commas
- **Reference10 (2.9.50～)**: Certificate serial number in uppercase hexadecimal, without separators<br />
  Example: FB3A17E4DCC74B6810C9B065269B22B4
- **Reference11 (2.9.50～)**: SHA-256 fingerprint of the certificate (DER), as 64 uppercase hexadecimal digits
- **Reference12 (2.9.50～)**: SHA-1 fingerprint of the certificate (DER), as 40 uppercase hexadecimal digits
- **Reference13 (2.9.50～)**: List of the certificate's SCTs (Signed Certificate Timestamps, evidence that the certificate was registered in a CT log). Each entry is "log ID\[byte value 1\]timestamp\[byte value 1\]source", and entries are separated by byte value 2. Empty if there are no SCTs (such as for a self-signed certificate).
  - Log ID: Base64 encoding of the CT log identifier (32 bytes), in the same form as log_id in the CT log list (log_list.json)
  - Timestamp: The date and time the CT log accepted the entry, in milliseconds since January 1, 1970, 00:00 UTC
  - Source: embedded (embedded in the certificate), ocsp (included in an OCSP stapling response). Other values may be added

  Example: ABpdGhwtk3W2SFV4+C9xoa5u7zl9KXyK4xV7yt7hoB4=\[byte value 1\]1796031425359\[byte value 1\]embedded\[byte value 2\]jspHC6zeavOiBrCkeoS3Rv4fxr+VPiXmm07kAkjzxug=\[byte value 1\]1796031425924\[byte value 1\]embedded

Reference10～13 are for matching the certificate against CT (Certificate Transparency) logs. Often, only the precertificate, not the final certificate, is registered in a CT log. Therefore, if a search using the fingerprint in Reference11 or Reference12 finds nothing, search using the serial number in Reference10 and the issuer in Reference8.

- **Reference14 (2.9.51～)**: Certificate revocation status checked by Windows. This contains the result of Windows fetching CRLs or OCSP responses to check the certificates in the chain (excluding the root). Empty if no check was performed (such as on Windows 7 or earlier, or on the first connection with `--insecure`). Results are cached for one hour per certificate, so a result checked during that period may be included even for a resumed session or a connection with `--insecure`.
  - good: Not revoked
  - revoked: Revoked
  - distrusted: Explicitly distrusted, for example because it is in Windows' "Untrusted Certificates" store
  - unknown: Revocation status could not be checked because of an offline connection or timeout
- **Reference15 (2.9.51～)**: Contents of OCSP stapling (proof of revocation status sent by the server during the TLS handshake). Empty if the server did not send it (many servers do not) or if `--insecure` was specified.
  - good: Not revoked
  - revoked: Revoked
  - unknown: The responder (OCSP responder) does not know this certificate
  - invalid: The response cannot be used (the signature cannot be verified, there is no response for this certificate, it is outside the validity period, etc.)
- **Reference16 (2.9.51～)**: Revocation date and time when Reference15 is revoked: year,month,day,hour,minute,second. Otherwise empty
- **Reference17 (2.9.51～)**: Reason for revocation when Reference15 is revoked. Contains an RFC 5280 CRLReason name, such as keyCompromise (private key leak), superseded (replacement), or cessationOfOperation (end of operation). Empty if the response has no reason or in other cases
- **Reference18 (2.9.51～)**: Creation date and time of the OCSP stapling response (thisUpdate): year,month,day,hour,minute,second. Empty if Reference15 is empty
- **Reference19 (2.9.51～)**: Expiration date and time of the OCSP stapling response (nextUpdate): year,month,day,hour,minute,second. Empty if absent from the response or if Reference15 is empty

A site with a revoked certificate cannot be connected to because certificate verification fails. In this case, Reference2 is `sslverify`, and Reference14 or Reference15 contains revoked. If both Reference14 and Reference15 are empty, this means the status could not be checked, not that the certificate is not revoked.

**対応:** SSP
