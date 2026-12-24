# char\*.name,名前

**カテゴリ:** descript.txt

`\p[*]`の名前。

[ゴースト側のdescript.txtにも書ける](caption_override.md)。両方に書いたときは、シェル側が優先される。ただし、ゴースト側の[name.allowoverride](../../ghost/descript-txt/name.allowoverride.md)が0のときは、シェル側の指定は使われない。

**既定値:** なし（名前は空になり、ウインドウのタイトルは`-(2)`のように、かっこの中にスコープの番号が入る）

**対応:** SSP 2.6.66
