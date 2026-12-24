# type,种类

**カテゴリ:** descript.txt

headline 的处理方式。

- **rss**: 由 baseware 自行读取 RSS・Atom feed。不再需要 [dllname](dllname.md)，在 [feed](feed.md) 中填写 feed 的 URL。
- **headline**: 由 [dllname](dllname.md) 指定的 DLL 解析读取的页面。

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
