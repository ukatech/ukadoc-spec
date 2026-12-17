# OnNotifyInternationalInfo

**カテゴリ:** Notifyイベント

タイムゾーン、ロケール(言語)名など、国際化関連の情報を通知する。*\[NOTIFY\]*

- **Reference0**: UTCからの時刻のずれ。単位は分。負の値＝早い　正の値＝遅い<br />
  たとえば、日本標準時の場合、9時間早いので、-540になる。
- **Reference1**: 夏時間が有効か否か。有効=1 無効=0<br />
  SSPの「現在時刻の仮想的変更」(タイムマシン)でずらしている場合は、ずらした先の日時で夏時間かどうかを返す（SSP 2.9.51 以降。それより前は実際の現在時刻で決まる）。
- **Reference2**: [ISO3166準拠の2文字国名](https://ja.wikipedia.org/wiki/ISO_3166-1)。
- **Reference3**: [ISO639準拠の2文字言語](https://ja.wikipedia.org/wiki/ISO_639-1%E3%82%B3%E3%83%BC%E3%83%89%E4%B8%80%E8%A6%A7)名。

これらの現在値は、プロパティシステムの[system.os.(キー)](../../propertysystem/property-system/system.os.md)の`timezone.offset`(Reference0)・`dst`(Reference1)・`locale.country`(Reference2)・`locale.language`(Reference3)でも読める。

**対応:** SSP
