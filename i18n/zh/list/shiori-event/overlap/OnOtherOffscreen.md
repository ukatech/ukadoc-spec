# OnOtherOffscreen

**カテゴリ:** 越界和重叠事件

包括其他角色在内，角色（surface）窗口部分或完全移出显示器（工作区域）时触发，即越界。这是OnOffscreen的全局版本。<br />
越界状态改变时会逐次通知，因此通过适当处理也可以检测到“不再越界”。<br />
注意，通知中也包含自身的信息。

- **Reference0**: Sakura名称/ID \[`\1`\] Sakura名称/ID \[`\1`\] Sakura名称/ID ...<br />
  \[`\1`\] 是字节值1<br />
  例如：Emily/1 \[`\1`\] 所長たん/0
- **Reference1**: 格式与Reference0相同，通知状态改变前的值（即上一次事件触发时的Reference0）。
- **Reference2**: 通过`\![move]`、`\![moveasync]`移动的角色中，出现在Reference0或Reference1中的角色（Sakura名称/ID；多个以 \[`\1`\] 分隔；也包括其他 ghost 的移动）。不涉及正在移动的角色的变化则为空。\[2.9.45\]
- **Reference3**: Reference2中的各角色中，由接收事件的 ghost 自身移动的角色，其移动所指定的`--event=`的ID（顺序与Reference2相同；其他 ghost 的角色或没有ID的移动为空元素）。\[2.9.45\]

`\![move]`、`\![moveasync]`运行期间，约每100毫秒判定一次（未移动时约每2秒判定一次）。可以在移动中检测重叠和越界，并通过响应脚本中的`\![moveasync,cancel]`停止移动。\[2.9.45\]<br />
用户设置（ghost.nomikire、ghost.nokasanari）禁用时不会触发，但如果为`\![move]`、`\![moveasync]`指定`--option=force-overlap-events`，则仅在该移动进行期间，对正在移动的 ghost 触发（`#kasanari`、`#mikire`的自动播放和属性仍遵循设置）。\[2.9.45\]

**対応:** SSP / Ninix
