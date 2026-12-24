# char\*.bindgroup\*.name,类别名,部件名,缩略图名

**カテゴリ:** descript.txt

为动画ID为\*的部件定义类别名和部件名。（第3个及之后的角色）<br />
动画ID是在surfaces.txt的动画定义“animation\*.interval,bind”中与\*对应的数字。<br />
要在 owner draw 菜单中显示 dressup，必须指定此项。<br />
通过 Sakura Script 的[`\![bind,カテゴリ名,パーツ名,数値]`](../../../list/sakura-script/surface/bang-bind.md)操作时也必须指定此项。（仅SSP）

**既定値:** 无（没有名称的 dressup 无法使用）

**対応:** SSP
