# OnNotifyInternationalInfo

**カテゴリ:** Notify event

Notifies the ghost of internationalization information, such as the time zone and locale (language) name. *\[NOTIFY\]*

- **Reference0**: Time offset from UTC, in minutes. Negative values = ahead; positive values = behind.<br />
  For example, Japan Standard Time is 9 hours ahead, so the value is -540.
- **Reference1**: Whether daylight saving time is enabled. Enabled = 1; disabled = 0.<br />
  If SSP's "virtual current time adjustment" (time machine) is in use, this indicates whether daylight saving time applies at the adjusted date and time (SSP 2.9.51 and later; earlier versions use the actual current time).
- **Reference2**: [ISO3166-compliant two-letter country name](https://ja.wikipedia.org/wiki/ISO_3166-1).
- **Reference3**: [ISO639-compliant two-letter language name](https://ja.wikipedia.org/wiki/ISO_639-1%E3%82%B3%E3%83%BC%E3%83%89%E4%B8%80%E8%A6%A7).

The current values can also be read from `timezone.offset` (Reference0), `dst` (Reference1), `locale.country` (Reference2), and `locale.language` (Reference3) in [system.os.(key)](../../propertysystem/property-system/system.os.md) in the property system.

**対応:** SSP
