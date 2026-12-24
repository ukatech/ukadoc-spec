# descript.txt（Headline 的）

## 概述

headline sensor 的基本配置文件。

## 記述例 与基本写法

```
charset,Shift_JIS
name,ダミーサイト
dllname,dummy.dll
url,http://ほげほげ/hoge.html
openurl,http://ほげほげ/spec/
```

name、dllname、url、openurl 为必填项。

在 SSP 中，也可以创建不使用 DLL 而读取 RSS・Atom feed 的 headline。此时，在 [type](type.md) 中填写 rss，在 [feed](feed.md) 中填写 feed 的 URL。不再需要 dllname。

```
charset,UTF-8
type,rss
name,ダミーニュース
url,https://example.com/
feed,https://example.com/feed.xml
```

此外，以 \\ 或 % 开头的字符串会被视为 Sakura Script 或环境变量标签，并因安全风险而被丢弃。如果只想将它们作为普通字符包含在内，需要使用 \\\\ 或 \\% 等形式进行转义。
