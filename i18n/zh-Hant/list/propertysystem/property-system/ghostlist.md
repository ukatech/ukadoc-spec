# ghostlist(ghost名稱/本體側名稱/路徑).通用屬性名稱

**カテゴリ:** 屬性系統

**型別:** [Ghost 資訊](type/ghost-info.md)

根據該 ghost 的 ghost 名稱（name）、本體側名稱（sakuraname）或路徑取得資訊。<br />
\[SSP 2.9.35\] 也可使用 ghost 的 [UUID](general-property/uuid.md) 指定（`ghostlist(R5dVNluBvKjtQqjP0dAuoA==).name`）。當 ID、路徑及名稱均不相符時才會比對。若有多個 ghost 的 UUID 相同，則使用排列在最前面的項目。

**対応:** SSP / CROW

## 記述例

```
ghostlist(Emily/Phase4.5).sakuraname
ghostlist(Emily/Phase4.5).craftmanw
```
