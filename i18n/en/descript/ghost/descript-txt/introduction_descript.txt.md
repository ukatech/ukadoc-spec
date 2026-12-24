# descript.txt (ghost)

## Overview

The ghost's basic configuration file.<br />
It can be used to configure various information, including the ghost and author names, shiori settings, default balloon positions, and icons.

!!! note "Properties that can be overridden by the shell's descript.txt"
    Properties shared with the shell's `descript.txt` (`sakura.name` / `kero.name`, owner draw menu images and colors, balloon and character positions, surface position information, mouse cursors, `don't need ...`, `shiori.logo.*`, etc.) can also be written in the ghost's `descript.txt`.<br />
    Values written on the ghost side become defaults for the entire ghost. If the same property appears in the shell's `descript.txt`, the shell's value takes precedence and overrides it.<br />
    These properties are listed under [Shell settings](../../shell/descript-txt/index.md). Applicable properties are marked as also available in the ghost's descript.txt. See [shell override](../../shell/descript-txt/caption_override.md) for the override mechanism and exceptions.

## 記述例 and basic usage

```
charset,Shift_JIS
type,ghost
name,凡例さん
sakura.name,凡例さん
kero.name,斑糲岩
homeurl,http://ssp.shillest.net/ukadoc/manual/hogehoge/example/

craftman,ukadog
craftmanw,うか犬
craftmanurl,http://ssp.shillest.net/ukadoc/manual/index.html

shiori,satori.dll
```

type, name, sakuraname, keroname, craftman, and craftmanw are required (some can be omitted in SSP).

When using a SHIORI such as Satori whose dll name is not "shiori.dll", be sure to specify the dll name in shiori.

Besides writing homeurl in descript.txt, it can also be set by returning it in response to a [SHIORI Resource](../../../list/shiori-resource/ghost/homeurl.md) request from the baseware (the method depends on the SHIORI and is omitted here).<br />
Generally, specifying it in either place is sufficient. If specifying it in both, take care to avoid mistakes such as forgetting to update one when the site moves.

Strings beginning with \\ or % are treated as Sakura Script or environment variable tags and discarded due to security risks. To include them as literal characters, escape them as \\\\ or \\%, respectively.
