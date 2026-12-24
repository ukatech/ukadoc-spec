# `\![execute,install,url,URL,種別]`

**カテゴリ:** 未分類指令

下載指定 URL 的檔案，並依類型執行安裝／登錄處理。<br />
檔案會自動下載至暫存檔資料夾內，並視情況執行安裝處理。<br />
此標籤執行的下載處理不會觸發 OnURLQuery。

類型可省略。省略時會根據 Content-Type 和檔案內容自動判別。

- **nar**：作為 nar 檔案安裝
- **feed**：作為 [headline sensor](../../../descript/install/install-txt/type.md)（RSSFeed）登錄
- **homeurl**：將該 URL 視為 homeurl，執行 network update
- **ical**：登錄為訂閱 iCal（.ics）的[排程 sensor](../../../descript/install/install-txt/type.md)。會在行事曆資料夾內自動產生 descript.txt，之後便可用於行事曆顯示及 [OnScheduleTodayNotify](../../shiori-event/calendar/OnScheduleTodayNotify.md)
- **ssf**：作為 SSF 檔案取得並播放對話

**対応:** SSP

## 記述例

```sakurascript
\![execute,install,url,http://ssp.shillest.net/ghost/emily4.nar,nar]Emily/Phase4.5のnarをダウンロードしてきてインストールする。
```
