# type,種別

**カテゴリ:** descript.txt

ヘッドラインの方式。

- **rss**: RSS・Atomのフィードを、ベースウェア自身が読む。[dllname](dllname.md)は不要になり、フィードのURLを[feed](feed.md)に書く。
- **headline**: [dllname](dllname.md)で指定したDLLが、読み込んだページを解析する。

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
