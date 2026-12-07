# OnOffscreen

**カテゴリ:** 越界和重叠事件

角色（surface）窗口部分或完全移出显示器（工作区域）时触发，即越界。<br />
越界状态改变时会逐次通知，因此通过适当处理也可以检测到“不再越界”。

- **Reference0**: ID \[`\1`\] ID \[`\1`\] ID ...<br />
  \[`\1`\] 是字节值1<br />
  例如：1 \[`\1`\] 2 表示1号窗口和2号窗口越界。
- **Reference1**: 格式与Reference0相同，通知状态改变前的值（即上一次事件触发时的Reference0）。
- **Reference2**: 通过`\![move]`、`\![moveasync]`移动的角色中，出现在Reference0或Reference1中的角色ID（多个ID以 \[`\1`\] 分隔）。不涉及正在移动的角色（包括通过`\![set,sticky-window]`联动的搭档）的变化（如拖动、`\![set,position]`、切换 surface）则为空。\[2.9.45\]
- **Reference3**: 正在移动Reference2中各角色的、本 ghost 自身的移动所指定的`--event=`的ID（顺序与Reference2相同；没有ID的移动为空元素）。可用于判断要对哪个移动执行`\![moveasync,cancel]`。\[2.9.45\]

`\![move]`、`\![moveasync]`运行期间，约每100毫秒判定一次（未移动时约每2秒判定一次）。可以在移动中检测重叠和越界，并通过响应脚本中的`\![moveasync,cancel]`停止移动。\[2.9.45\]<br />
用户设置（ghost.nomikire、ghost.nokasanari）禁用时不会触发，但如果为`\![move]`、`\![moveasync]`指定`--option=force-overlap-events`，则仅在该移动进行期间，对正在移动的 ghost 触发（`#kasanari`、`#mikire`的自动播放和属性仍遵循设置）。\[2.9.45\]

**対応:** SSP / Ninix
