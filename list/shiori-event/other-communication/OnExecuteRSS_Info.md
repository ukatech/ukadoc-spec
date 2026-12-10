# OnExecuteRSS_Info

**カテゴリ:** その他通信イベント

`--info`オプションを付けた`rss-get`・`rss-post`の取得ごとに、結果の成否にかかわらず1回発生する。[OnExecuteRSS_SSLInfo](OnExecuteRSS_SSLInfo.md)が発生するときはその直後、RSSの解析と[OnExecuteRSSComplete](OnExecuteRSSComplete.md)または[OnExecuteRSSFailure](OnExecuteRSSFailure.md)の前に通知される。

--async・--syncでOnから始まるIDを指定した場合でも、イベント名は置き換わらず常に本イベントで通知される。

- **Reference0～**: [OnExecuteHTTPInfoと同じ](OnExecuteHTTPInfo.md)

**対応:** SSP 2.9.47
