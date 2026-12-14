# OnNSLookupFailure

**カテゴリ:** Other communication events

Occurs when `\![execute,nslookup]` fails.

- **Reference0**: The exact string specified by --event
- **Reference1**: The exact string specified by --host
- **Reference2**: lookup for a forward lookup, reverse for a reverse lookup
- **Reference3** \[2.9.48\]: Only when DNS is queried directly by specifying --type or similar options. The reason for failure, one of the following.
  - `nxdomain`: The name does not exist
  - `nodata`: The name exists, but has no records of that type
  - `servfail`: The server returned a failure
  - `refused`: The server refused the query
  - `timeout`: The server did not respond
  - `empty`: The query succeeded but returned an empty result (e.g., when querying HTTPS on Windows 10)
  - `invalid`: The name is invalid, or a type other than PTR was specified for an IP address
  - `unsupported`: An unsupported record type was specified
  - `unreadable`: The contents of a record of the specified type could not be converted to a string
  - `badserver`: The server specified by --server does not resolve to an IPv4 address
  - `failed`: Other failure

**対応:** SSP
