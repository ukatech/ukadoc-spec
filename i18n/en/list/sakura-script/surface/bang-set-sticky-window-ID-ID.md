# `\![set,sticky-window,スコープID,スコープID,...]`

**カテゴリ:** Surface command

Makes the windows of the specified scopes move together when dragged or when a move tag is executed.<br />
For example, specifying 1,0 makes the `\0` (main character) and `\1` (partner) windows move together when dragged with the mouse.

Multiple groups can be created by executing the tag multiple times with different scope IDs.<br />
For example, executing `\![set,sticky-window,1,0]` and `\![set,sticky-window,3,2]` groups `\1` with `\0` and `\p[3]` with `\p[2]`.

At least two scope IDs are required; the tag does nothing with one or fewer. There is no upper limit, but specifying many IDs makes it **much** slower, so around 2–3 are recommended.<br />
Executing the tag with a scope ID that is already grouped causes an error. To change the grouping, use the `\![reset]` tag first and try again.

If window positions are restricted by `\![set,alignmenttodesktop]` or similar, those restrictions take precedence, and windows follow only along the X and Y axes on which they can move freely.<br />
The other windows also follow when one window in the group is moved using the `\![move]` tag.<br />
However, the move tag's --option=ignore-sticky-window allows a window to move independently.

Effective until the ghost exits.

**対応:** SSP 2.3.77

## 記述例

```sakurascript
\![set,sticky-window,1,0]相方側が、本体側とセットで動く。
```

```sakurascript
\![set,sticky-window,0,1,2]本体側と相方側と3人目がセットで動く。
```

```sakurascript
\1\![move,--X=40,--Y=100,--base=0]相方側の左上を、本体側の左上に合わせた後、右へ40pixel下へ100pixel移動させる。\![set,sticky-window,1,0]その状態で、相方側と本体側をセットで動くようにする。
```
