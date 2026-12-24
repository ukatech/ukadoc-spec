# OnOtherSurfaceChange

**カテゴリ:** Surface event

Notifies the ghost when another ghost's surface (expression) changes.<br />
This event is disabled by default to reduce load. To use it, first enable it with `\![set,othersurfacechange,true]`.

- **Reference0**: Ghost name
- **Reference1**: Ghost's sakura name
- **Reference2**: Window ID where the surface changed (Sakura=0)
- **Reference3**: New surface ID
- **Reference4**: Previous surface ID
- **Reference5**: Size of the new surface (width, height)

**対応:** SSP / Ninix
