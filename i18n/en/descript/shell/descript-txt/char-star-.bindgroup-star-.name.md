# char\*.bindgroup\*.name,category name,part name,thumbnail name

**カテゴリ:** descript.txt

Defines the category name and part name for the part with animation ID \*. (Third and subsequent characters)<br />
The animation ID is the number corresponding to \* in "animation\*.interval,bind" in an animation definition in surfaces.txt.<br />
This is required to display the dressup in the owner draw menu.<br />
It is also required to control the dressup using Sakura Script's [`\![bind,カテゴリ名,パーツ名,数値]`](../../../list/sakura-script/surface/bang-bind.md). (SSP only)

**既定値:** None (unnamed dressups cannot be used)

**対応:** SSP
