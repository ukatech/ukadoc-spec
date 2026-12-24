# OnOtherSurfaceChange

**カテゴリ:** surface 事件

其他 ghost（自己以外）的 surface（表情）變更時會收到通知。<br />
為了降低負載，此事件預設為停用。若要使用此事件，必須事先以 `\![set,othersurfacechange,true]` 啟用。

- **Reference0**: ghost 名稱
- **Reference1**: ghost 的 sakura 名稱
- **Reference2**: surface 切換的視窗 ID（Sakura=0）
- **Reference3**: 新的 surface ID
- **Reference4**: 舊的 surface ID
- **Reference5**: 新 surface 的大小（寬度,高度）

**対応:** SSP / Ninix
