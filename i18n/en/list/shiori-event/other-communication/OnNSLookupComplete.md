# OnNSLookupComplete

**カテゴリ:** Other communication events

Occurs when `\![execute,nslookup]` succeeds.

- **Reference0**: The exact string specified by --event
- **Reference1**: The exact string specified by --host
- **Reference2**: lookup for a forward lookup, reverse for a reverse lookup
- **Reference3**: The result. An IP address for a forward lookup, or a host name for a reverse lookup. When DNS is queried directly by specifying --type or similar options (\[2.9.48\]), the contents of the first record of the specified type (e.g., `10 mx.example.com` for MX).
- **Reference4 onward** \[2.9.48\]: Only when DNS is queried directly by specifying --type or similar options. One entry per record found, containing the name, TTL (seconds), type, contents, and section separated by byte value 1 (`\1`). The section is one of `answer`, `authority`, or `additional`. Related records such as CNAME may also be included alongside records of the specified type. Related records whose contents cannot be converted to a string are not included.

**対応:** SSP
