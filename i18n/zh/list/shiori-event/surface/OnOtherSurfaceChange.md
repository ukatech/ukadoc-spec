# OnOtherSurfaceChange

**カテゴリ:** surface 事件

其他 ghost（自身除外）的 surface（表情）发生变化时通知。<br />
为了降低负载，该事件默认禁用。要使用此事件，必须事先通过 `\![set,othersurfacechange,true]` 启用。

- **Reference0**: ghost 名称
- **Reference1**: ghost 的 Sakura 名称
- **Reference2**: surface 发生切换的窗口 ID（Sakura=0）
- **Reference3**: 新 surface ID
- **Reference4**: 旧 surface ID
- **Reference5**: 新 surface 的大小（宽度,高度）

**対応:** SSP / Ninix
