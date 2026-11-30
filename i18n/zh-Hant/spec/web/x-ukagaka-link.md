# x-ukagaka-link 配置

\[目前僅限 SSP\] 為了從網站上一鍵執行各種操作，提供了名為 x-ukagaka-link 的 URL 配置。<br />
字元編碼必須為 UTF-8，且字串必須經過 URL 編碼。<br />
寫法如下。

- **x-ukagaka-link:type=event&ghost=(ghost 名稱)&info=(附加資訊)**: 開啟 URL 時會觸發 [OnXUkagakaLinkOpen](../../list/shiori-event/url-drop/OnXUkagakaLinkOpen.md) 事件。<br />
  (ghost 名稱)須與 descript.txt 的 name 或 sakura.name 相同，(附加資訊)內可填入任意字串。<br />
  \[2.9.41\] SSP 未啟動時，若透過此連結啟動，會啟動 (ghost 名稱) 指定的 ghost，並在啟動後將事件通知該 ghost。若同時指定了 `--ghost` 選項，則優先使用該選項。若沒有符合的 ghost，會啟動一般的啟動 ghost，且不會通知事件。<br />
  若 SSP 已經啟動，則只通知執行中的 ghost。即使指定的 ghost 尚未啟動，也不會額外啟動。<br />
  範例：[x-ukagaka-link:type=event&ghost=Emily&info=sweet-potato-feeding](x-ukagaka-link:type=event&ghost=Emily&info=sweet-potato-feeding)
- **x-ukagaka-link:type=install&url=(已編碼的 URL)**: 開啟 URL 時，會安裝指定 URL 上的 NAR 檔案。<br />
  (已編碼的 URL)是經過 URL 編碼的 NAR 位置。<br />
  範例：[x-ukagaka-link:type=install&url=http%3A%2F%2Fssp.shillest.net%2Fghost%2Fbonsyou.nar](x-ukagaka-link:type=install&url=http%3A%2F%2Fssp.shillest.net%2Fghost%2Fbonsyou.nar)
- **x-ukagaka-link:type=homeurl&url=(已編碼的 URL)**: \[2.5.76\] 開啟 URL 時，會將指定的 URL 識別為更新來源 URL，以與 network update 相同的方式取得檔案後進行安裝。<br />
  (已編碼的 URL)是經過 URL 編碼的 NAR 位置。<br />
  範例：[x-ukagaka-link:type=homeurl&url=http%3A%2F%2Fms.shillest.net%2Fghost%2Fghost%2Fmobilemaster%2F](x-ukagaka-link:type=homeurl&url=http%3A%2F%2Fms.shillest.net%2Fghost%2Fmobilemaster%2F)
