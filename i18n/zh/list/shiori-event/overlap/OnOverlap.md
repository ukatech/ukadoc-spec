# OnOverlap

**カテゴリ:** 超出屏幕与重叠事件

角色（surface）的窗口发生重叠时触发。<br />
重叠状态发生变化时会逐次通知，因此通过适当处理也可以检测到“不再重叠”。

- **Reference0**: ID-ID \[`\1`\] ID-ID \[`\1`\] ID-ID ...<br />
  \[`\1`\] 是字节值1<br />
  例如：0-1 \[`\1`\] 0-2 表示0号窗口与1号窗口、0号窗口与2号窗口分别发生重叠。
- **Reference1**: 以与 Reference0 相同的格式通知状态变化前的信息（即上一次事件触发时的 Reference0）。
- **Reference2**: 使用 `\![move]`、`\![moveasync]` 移动的角色中，出现在 Reference0 或 Reference1 中的角色的 ID（多个 ID 以 \[`\1`\] 分隔）。不涉及移动中角色（包括通过 `\![set,sticky-window]` 联动的另一角色）的变化（如拖动、`\![set,position]`、切换 surface）则为空。\[2.9.45\]
- **Reference3**: 此 ghost 自身用于移动 Reference2 中各角色的移动的 `--event=` ID（顺序与 Reference2 相同；没有 ID 的移动为空元素）。可作为决定对哪个移动执行 `\![moveasync,cancel]` 的依据。\[2.9.45\]

`\![move]`、`\![moveasync]` 执行期间，约每100毫秒判定一次（未执行时约每2秒一次）。可以在移动中检测重叠和超出屏幕，并通过响应脚本中的 `\![moveasync,cancel]` 停止移动。\[2.9.45\]<br />
被用户设置（ghost.nomikire、ghost.nokasanari）禁用时不会触发，但给 `\![move]`、`\![moveasync]` 附加 `--option=force-overlap-events` 后，仅在该移动执行期间，且仅对发起移动的 ghost 触发（`#kasanari`、`#mikire` 的自动播放和属性仍遵循设置）。\[2.9.45\]

**対応:** SSP / Ninix
