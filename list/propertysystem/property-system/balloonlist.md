# balloonlist(バルーン名/パス).汎用プロパティ名

**カテゴリ:** プロパティシステム

**型:** [バルーン情報](type/balloon-info.md)

バルーンの名前もしくはパスから情報を取得。<br />
\[SSP 2.9.35\] バルーンの[UUID](general-property/uuid.md)でも指定できる。ID・パス・名前のどれにも一致しなかったときに照合する。同じUUIDのバルーンが複数あれば、並びの先頭のものになる。

**対応:** SSP

## 記述例

```
balloonlist(バルーン名).path
```
