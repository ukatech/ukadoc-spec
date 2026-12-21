# activeghostlist(ghost 名稱/本體側名稱/路徑).通用屬性名稱

**カテゴリ:** 屬性系統

**型別:** [Ghost 資訊](type/ghost-info.md)

依據執行中的 ghost 名稱（name）、本體側名稱（sakuraname）或路徑取得資訊。<br />
\[SSP 2.9.35\] 也可使用 ghost 的 [UUID](general-property/uuid.md) 指定。當 ID、路徑及名稱皆不相符時，會比對 UUID。若有多個相同 UUID 的 ghost 正在執行，則使用列表中的第一個。

**対応:** SSP

## 記述例

```
activeghostlist(Emily/Phase4.5).name
activeghostlist(Emily/Phase4.5).username
```
