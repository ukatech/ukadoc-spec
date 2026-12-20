# OnExecuteRDAPFailure

**カテゴリ:** Other communication events

Occurs when retrieval with [`\![execute,rdap-get]`](../../sakura-script/misc/bang-execute-rdap-get-query.md) fails. References are the same as for Complete. However, in addition to the [same differences as in OnExecuteHTTPFailure](OnExecuteHTTPFailure.md) (Reference3, Reference4, and Reference6; the error response body is included only when `--keep-error-body` is specified), there are the following differences.

- **Reference4**: The reason for failure or the HTTP status code (such as 404). For a nonexistent domain name, for example, the RDAP server returns 404. The reasons are the same as in [OnExecuteHTTPFailure](OnExecuteHTTPFailure.md), with the following additions. See also [\[Failure reasons\]](../network-update/caption_updateresultfailure.md).
  - `paramerror`: The query format is invalid, or the `--server=` specification is invalid. No query was sent.
  - `noserver`: The IANA bootstrap does not list an RDAP server that accepts the query (only when `--server=` is absent).
  - `parse`: The bootstrap was retrieved but could not be read.
  - `downloading`: A query for the same value was already in progress.

**対応:** SSP 2.9.53
