# type,Type

**カテゴリ:** descript.txt

The headline method.

- **rss**: The baseware itself reads the RSS or Atom feed. [dllname](dllname.md) is not required; specify the feed URL in [feed](feed.md).
- **headline**: The DLL specified by [dllname](dllname.md) parses the loaded page.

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
