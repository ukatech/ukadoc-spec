# activeghostlist(ゴースト名/本体側名/パス).汎用プロパティ名

**カテゴリ:** プロパティシステム

**型:** [ゴースト情報](type/ghost-info.md)

起動中ゴーストのゴースト名（name）、本体側名（sakuraname）、パスのいずれかから情報を取得。<br />
\[SSP 2.9.35\] ゴーストの[UUID](general-property/uuid.md)でも指定できる。ID・パス・名前のどれにも一致しなかったときに照合する。同じUUIDのゴーストが複数起動していれば、並びの先頭のものになる。

**対応:** SSP

## 記述例

```
activeghostlist(Emily/Phase4.5).name
activeghostlist(Emily/Phase4.5).username
```
