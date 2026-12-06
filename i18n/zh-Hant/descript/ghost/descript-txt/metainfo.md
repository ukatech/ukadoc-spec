# metainfo,URL

**カテゴリ:** descript.txt

存放 ghost 資訊的 metainfo 資料夾 URL。[metainfo-standard](https://github.com/ukatech/metainfo-standard) 建議也將此項目寫在 ghost 的 descript.txt 中。<br />
具有 metainfo 資料夾的 ghost 應在此填寫 URL，讓應用程式能從 ghost 找到 metainfo 資料夾，並[在沒有網路的情況下計算 UUID](../../../list/propertysystem/property-system/general-property/uuid.md)。<br />
UUID 由 URL 字串本身產生。改寫 URL 時，包括變更結尾是否有 `/`，都會使 UUID 改變。

```txt
metainfo,https://raw.githubusercontent.com/Taromati2/Taromati2/master/.ukagaka/
```

也可以與 [githubrepo](githubrepo.md) 同時填寫。兩者皆有時，優先使用 `metainfo`。<br />
SSP 不會存取 metainfo 資料夾，只會保留所填的值。可透過屬性系統的 [metainfo](../../../list/propertysystem/property-system/general-property/metainfo.md) 取得該值。

metainfo-standard 建議除了將 metainfo 資料夾（`.ukagaka`）放在網路上，也應將其納入 ghost 的 NAR 和 network update。在 ghost 的[檔案結構](../../../manual/directory.md)中，`.ukagaka` 應直接放在 ghost 資料夾下。即使 ghost 中包含 `.ukagaka`，此處填寫的 URL 仍指向網路上的資料夾。<br />
先前 metainfo-standard 中以 `metainfo.tags` 為例，在 metainfo 項目前加上 `metainfo.` 的寫法已廢止。不帶前綴的 `metainfo` 仍然是 metainfo 資料夾的 URL。

**既定値:** 無值

**対応:** SSP 2.9.35
