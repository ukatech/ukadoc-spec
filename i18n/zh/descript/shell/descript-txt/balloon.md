# balloon,balloon名

**カテゴリ:** descript.txt

此shell的默认balloon名。它是切换到此shell时使用的balloon候选项。<br />
切换后的balloon按以下顺序决定，越靠上优先级越高。

1. 使用此shell期间，若用户有切换balloon的历史记录，则使用该balloon
2. ghost侧的[recommended.balloon](../../ghost/recommended-balloon/recommended.balloon.md)（推荐balloon）
3. 此shell的默认balloon（此项）
4. ghost侧的[balloon](../../ghost/recommended-balloon/balloon.md)（默认balloon）

如果均未指定，切换shell时balloon不会改变。<br />
如果根据2～4确定的balloon与当前使用的balloon不同，则切换到该balloon。<br />
1中的历史记录按shell分别保存。除了通过菜单等方式切换外，使用`\![change,balloon,...]`切换也会记入历史。仅根据默认或推荐设置自动切换不会记入历史，重新加载balloon或重置设置也不会增加历史记录（重置设置会清除历史记录）。<br />
指定多个时，使用最先找到的balloon（优先使用[default.balloon.path](default.balloon.path.md)指定的路径）。

**既定値:** 无（按上述顺序，使用下一候选项，即ghost侧的默认balloon）

**対応:** SSP
