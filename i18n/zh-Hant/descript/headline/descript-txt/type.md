# type,類型

**カテゴリ:** descript.txt

headline 的處理方式。

- **rss**: 由 baseware 自行讀取 RSS・Atom feed。無須指定[dllname](dllname.md)，並在[feed](feed.md)填入 feed 的 URL。
- **headline**: 由[dllname](dllname.md)指定的 DLL 解析讀取的頁面。

**既定値:** headline

**対応:** SSP

## 記述例

```
charset,UTF-8
type,rss
name,ダミーニュース
url,https://example.com/
feed,https://example.com/feed.xml
```
