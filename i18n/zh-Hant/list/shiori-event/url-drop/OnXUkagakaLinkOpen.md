# OnXUkagakaLinkOpen

**カテゴリ:** URL 拖放事件

開啟或拖放下列格式的 Web 關聯連結時，會通知指定的 ghost。<br />
x-ukagaka-link:type=event&ghost=(descript.txt 的 "name" 或 "sakura.name")&info=(放入 Reference0 的字串)<br />
字元編碼固定為 UTF-8，並須經過 URL 編碼。<br />
範例：[x-ukagaka-link:type=event&ghost=Emily&info=sweet-potato-feeding](x-ukagaka-link:type=event&ghost=Emily&info=sweet-potato-feeding)<br />
*SecurityLevel 一律為 external。*<br />
\[2.9.41\] SSP 未啟動時，若透過此連結啟動，會啟動指定的 ghost，並在啟動後通知該 ghost。若 SSP 已經啟動，則只通知執行中的 ghost，不會額外啟動 ghost。

- **Reference0**: 在 info= 之後指定的字串（已經過 URL 解碼）

**対応:** SSP
