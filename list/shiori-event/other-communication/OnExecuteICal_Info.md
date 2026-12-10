# OnExecuteICal_Info

**カテゴリ:** その他通信イベント

`--info`オプションを付けた`ical-get`・`ical-post`の取得ごとに、結果の成否にかかわらず1回発生する。[OnExecuteICal_SSLInfo](OnExecuteICal_SSLInfo.md)が発生するときはその直後、iCalendarの解析と[OnExecuteICalComplete](OnExecuteICalComplete.md)または[OnExecuteICalFailure](OnExecuteICalFailure.md)の前に通知される。

--async・--syncでOnから始まるIDを指定した場合でも、イベント名は置き換わらず常に本イベントで通知される。

- **Reference0～**: [OnExecuteHTTPInfoと同じ](OnExecuteHTTPInfo.md)

**対応:** SSP 2.9.47
