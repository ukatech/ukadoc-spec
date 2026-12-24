# `\![set,sticky-window,スコープID,スコープID,...]`

**カテゴリ:** surface 命令

使指定 scope 的窗口在拖动或执行move标签时一起移动。<br />
例如指定1,0后，使用鼠标拖动等方式移动时，`\0`（本体侧）和`\1`（搭档侧）窗口会一起移动。

多次执行 scope ID 各不相同的标签，可以创建多个组。<br />
例如：执行`\![set,sticky-window,1,0]` `\![set,sticky-window,3,2]`后，`\1`和`\0`为一组，`\p[3]`和`\p[2]`为一组。

至少需要2个 scope ID，只有1个或没有时不执行任何操作。数量没有上限，但指定大量 ID 会**非常**消耗资源，因此建议使用2～3个。<br />
执行包含已配对的 scope ID 的标签会出错。要更改组合，请先使用`\![reset]`标签再重新设置。

通过`\![set,alignmenttodesktop]`等限制窗口位置时，该限制优先，只有X、Y中可以自由移动的方向会跟随。<br />
即使用`\![move]`标签移动分组窗口中的一个，其他窗口也会跟随。<br />
不过，使用move标签的 --option=ignore-sticky-window 可以单独移动。

有效至 ghost 结束。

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
