# OnNotifyInternationalInfo

**カテゴリ:** Notify 事件

通知時區、地區設定(語言)名稱等國際化相關資訊。*\[NOTIFY\]*

- **Reference0**: 與 UTC 的時間差，單位為分鐘。負值＝較早　正值＝較晚<br />
  例如日本標準時間早 9 小時，因此為 -540。
- **Reference1**: 是否啟用日光節約時間。啟用=1 停用=0<br />
  若以 SSP 的「虛擬變更目前時間」(時光機)調整時間，則回傳調整後的日期時間是否為日光節約時間（SSP 2.9.51 以後適用；更早的版本由實際目前時間決定）。
- **Reference2**: [符合 ISO3166 的雙字母國家名稱](https://ja.wikipedia.org/wiki/ISO_3166-1)。
- **Reference3**: [符合 ISO639 的雙字母語言名稱](https://ja.wikipedia.org/wiki/ISO_639-1%E3%82%B3%E3%83%BC%E3%83%89%E4%B8%80%E8%A6%A7)。

這些目前值也可透過屬性系統中[system.os.(鍵)](../../propertysystem/property-system/system.os.md)的 `timezone.offset`(Reference0)、`dst`(Reference1)、`locale.country`(Reference2)、`locale.language`(Reference3)讀取。

**対応:** SSP
