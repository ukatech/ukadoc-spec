# descript.txt（Headline 的設定）

## 概要

headline sensor 的基本設定檔。

## 記述例 與基本寫法

```
charset,Shift_JIS
name,ダミーサイト
dllname,dummy.dll
url,http://ほげほげ/hoge.html
openurl,http://ほげほげ/spec/
```

name、dllname、url、openurl 為必填項目。

在 SSP 中，也可以建立不使用 DLL 而讀取 RSS・Atom feed 的 headline。此時，在[type](type.md)填入 rss，並在[feed](feed.md)填入 feed 的 URL。無須指定 dllname。

```
charset,UTF-8
type,rss
name,ダミーニュース
url,https://example.com/
feed,https://example.com/feed.xml
```

此外，以 \\ 或 % 開頭的字串會被視為 Sakura Script 或環境變數標籤，並因安全風險而遭到捨棄。若只想將它們當作一般字元使用，則必須以 \\\\ 或 \\% 等形式跳脫。
