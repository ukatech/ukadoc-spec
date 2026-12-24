# `\![execute,install,url,URL,種別]`

**カテゴリ:** Uncategorized command

Downloads the file at the specified URL and installs or registers it according to its type.<br />
The file is automatically downloaded to a temporary file folder and installed as appropriate.<br />
OnURLQuery is not raised for downloads performed by this tag.

The type is optional. If omitted, it is automatically determined from Content-Type and the file contents.

- **nar**: Install as a nar file
- **feed**: Register as a [headline sensor](../../../descript/install/install-txt/type.md) (RSSFeed)
- **homeurl**: Treat the URL as homeurl and perform a network update
- **ical**: Register as a [schedule sensor](../../../descript/install/install-txt/type.md) that subscribes to iCal (.ics). A descript.txt file is automatically created in the calendar folder, making it available for calendar display and [OnScheduleTodayNotify](../../shiori-event/calendar/OnScheduleTodayNotify.md)
- **ssf**: Retrieve as an SSF file and play the talk

**対応:** SSP

## 記述例

```sakurascript
\![execute,install,url,http://ssp.shillest.net/ghost/emily4.nar,nar]Emily/Phase4.5のnarをダウンロードしてきてインストールする。
```
