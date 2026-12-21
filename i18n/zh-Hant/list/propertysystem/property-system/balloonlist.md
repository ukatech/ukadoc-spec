# balloonlist(balloon 名稱/路徑).通用屬性名稱

**カテゴリ:** 屬性系統

**型別:** [Balloon 資訊](type/balloon-info.md)

依據 balloon 的名稱或路徑取得資訊。<br />
\[SSP 2.9.35\] 也可使用 balloon 的 [UUID](general-property/uuid.md) 指定。當 ID、路徑及名稱皆不相符時，會比對 UUID。若有多個相同 UUID 的 balloon，則使用列表中的第一個。

**対応:** SSP

## 記述例

```
balloonlist(バルーン名).path
```
