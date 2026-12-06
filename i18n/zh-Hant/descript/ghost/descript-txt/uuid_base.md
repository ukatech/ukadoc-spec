# uuid_base,字串

**カテゴリ:** descript.txt

用於防止 UUID 衝突的基底字串。[metainfo-standard](https://github.com/ukatech/metainfo-standard) 建議，在 metainfo 資料夾的 descript.txt 中填寫 `uuid_base` 的 ghost，也應在 ghost 的 descript.txt 中填寫相同的值。<br />
此字串會直接附加在 UUID 的來源字串（如 metainfo 的 URL）之後。為了在沒有網路的情況下計算 UUID，也應將其寫在 ghost 中。

```txt
uuid_base,sample-ghost-1
```

可透過屬性系統的 [uuid_base](../../../list/propertysystem/property-system/general-property/uuid_base.md) 取得該值。

metainfo-standard 已廢止以 `metainfo.uuid_base` 為例，在開頭加上 `metainfo.` 的寫法。此處填寫的是不帶前綴的 `uuid_base`。

**既定値:** 無值

**対応:** SSP 2.9.35
