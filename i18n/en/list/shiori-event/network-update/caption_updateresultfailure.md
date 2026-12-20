# Network failure reasons

- **timeout**: The operation timed out.
- **too slow**: *Not returned by SSP, which returns timeout instead.* The connection is extremely slow.
- **md5 miss**: The MD5 values did not match.
- **artificial**: The update was interrupted by a user action.
- **404 etc.**: Failure with the given status code.
- **fileio**: SSP only. Writing to an update target failed due to insufficient space.
- **readonly**: SSP only. Writing to an update target failed due to a read-only flag. This occurs when a file or folder has the read-only flag set.
- **virusdetect**: SSP only. A virus may have been detected in the data. \[2.5.15\]
- **toomanyredirect**: SSP only. Processing was stopped because too many redirects occurred. \[2.5.15\]
- **executing**: SSP only. A duplicate update was prevented because an update was already running. \[2.5.26\]
- **parse**: SSP only. Retrieval succeeded, but parsing the content failed. This occurs with rss-get/rss-post and ical-get/ical-post. With rdap-get, it occurs when the bootstrap used to select a query destination could not be read. \[2.9.53\]
- **downloading**: SSP only. A duplicate retrieval was prevented because retrieval of the same URL was already in progress. This occurs with execute-http/rss/ical. \[2.8.90\] With whois-get/rdap-get, it occurs when a query for the same value is already in progress. \[2.9.53\]
- **paramerror**: SSP only. The update could not run because of an error in the update execution tag settings. \[2.5.26\] With whois-get/rdap-get, it occurs when the query or `--server=` specification is invalid (no query was sent). \[2.9.53\]
- **noserver**: SSP only. For rdap-get, the IANA bootstrap does not list an RDAP server that accepts the query. \[2.9.53\]
