# descript.txt (for headlines)

## Overview

The basic configuration file for a headline sensor.

## 記述例 and basic usage

```
charset,Shift_JIS
name,ダミーサイト
dllname,dummy.dll
url,http://ほげほげ/hoge.html
openurl,http://ほげほげ/spec/
```

name, dllname, url, and openurl are required.

In SSP, a headline sensor can also read RSS and Atom feeds without using a DLL. In that case, set [type](type.md) to rss and specify the feed URL in [feed](feed.md). dllname is not required.

```
charset,UTF-8
type,rss
name,ダミーニュース
url,https://example.com/
feed,https://example.com/feed.xml
```

Strings beginning with \\ or % are treated as Sakura Script or environment variable tags and discarded due to security risks. To include them as literal characters, escape them as \\\\ or \\%, respectively.
