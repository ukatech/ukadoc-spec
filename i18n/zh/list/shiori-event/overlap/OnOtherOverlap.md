# OnOtherOverlap

**カテゴリ:** 超出屏幕与重叠事件

包括其他角色在内的所有运行中角色（surface）的窗口发生重叠时触发。是 OnOverlap 的全局版本。<br />
重叠状态发生变化时会逐次通知，因此通过适当处理也可以检测到“不再重叠”。<br />
注意，也会同时通知自身的信息。

- **Reference0**: Sakura名/ID-Sakura名/ID \[`\1`\] Sakura名/ID-Sakura名/ID \[`\1`\] Sakura名/ID-Sakura名/ID ...<br />
  \[`\1`\] 是字节值1<br />
  例如：Emily/0-マリ/1 \[`\1`\] マリ/0-所長たん/1
- **Reference1**: 以与 Reference0 相同的格式通知状态变化前的信息（即上一次事件触发时的 Reference0）。
- **Reference2**: 使用 `\![move]`、`\![moveasync]` 移动的角色中，出现在 Reference0 或 Reference1 中的角色（Sakura名/ID；多个角色以 \[`\1`\] 分隔；也包括其他 ghost 的移动）。不涉及移动中角色的变化则为空。\[2.9.45\]
- **Reference3**: Reference2 中各角色中由接收事件的 ghost 自身移动的角色，其移动的 `--event=` ID（顺序与 Reference2 相同；其他 ghost 的角色或没有 ID 的移动为空元素）。\[2.9.45\]

`\![move]`、`\![moveasync]` 执行期间，约每100毫秒判定一次（未执行时约每2秒一次）。可以在移动中检测重叠和超出屏幕，并通过响应脚本中的 `\![moveasync,cancel]` 停止移动。\[2.9.45\]<br />
被用户设置（ghost.nomikire、ghost.nokasanari）禁用时不会触发，但给 `\![move]`、`\![moveasync]` 附加 `--option=force-overlap-events` 后，仅在该移动执行期间，且仅对发起移动的 ghost 触发（`#kasanari`、`#mikire` 的自动播放和属性仍遵循设置）。\[2.9.45\]

**対応:** SSP / Ninix
