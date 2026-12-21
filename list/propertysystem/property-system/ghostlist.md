# ghostlist(ゴースト名/本体側名/パス).汎用プロパティ名

**カテゴリ:** プロパティシステム

**型:** [ゴースト情報](type/ghost-info.md)

そのゴーストのゴースト名（name）、本体側名（sakuraname）、パスのいずれかから情報を取得。<br />
\[SSP 2.9.35\] ゴーストの[UUID](general-property/uuid.md)でも指定できる(`ghostlist(R5dVNluBvKjtQqjP0dAuoA==).name`)。ID・パス・名前のどれにも一致しなかったときに照合する。同じUUIDのゴーストが複数あれば、並びの先頭のものになる。

**対応:** SSP / CROW

## 記述例

```
ghostlist(Emily/Phase4.5).sakuraname
ghostlist(Emily/Phase4.5).craftmanw
```
