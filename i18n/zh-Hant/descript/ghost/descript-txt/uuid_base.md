# uuid_base,字串

**カテゴリ:** descript.txt

用於避免 UUID 衝突的基礎字串。[metainfo-standard](https://ukatech.shillest.net/metainfo-standard/) 建議在 metainfo 資料夾的 descript.txt 中記述了 `uuid_base` 的 ghost，也在 ghost 本身的 descript.txt 中記述相同的值。<br />
此字串會原樣附加在用來產生 UUID 的字串（例如 metainfo 的 URL）之後。為了不透過網路即可計算 UUID，也應將其記述在 ghost 本身的 descript.txt 中。

```txt
uuid_base,sample-ghost-1
```

可透過屬性系統的 [uuid_base](../../../list/propertysystem/property-system/general-property/uuid_base.md) 取得此值。

metainfo-standard 已廢止如 `metainfo.uuid_base` 一般在開頭加上 `metainfo.` 的寫法。此處記述的是沒有前綴的 `uuid_base`。

**既定値:** 無值

**対応:** SSP 2.9.35
