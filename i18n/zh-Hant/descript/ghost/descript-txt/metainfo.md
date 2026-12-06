# metainfo,URL

**カテゴリ:** descript.txt

存放 ghost 資訊的 metainfo 資料夾 URL。這是 [metainfo-standard](https://ukatech.shillest.net/metainfo-standard/) 建議也寫入 ghost 本身的 descript.txt 的項目之一。<br />
具有 metainfo 資料夾的 ghost 應在此記述 URL，讓應用程式能從該 ghost 找到 metainfo 資料夾，並且[不透過網路即可計算 UUID](../../../list/propertysystem/property-system/general-property/uuid.md)。<br />
UUID 是根據 URL 字串本身產生的。若改寫 URL，包括變更結尾是否有 `/`，UUID 也會改變。

```txt
metainfo,https://raw.githubusercontent.com/Taromati2/Taromati2/master/.ukagaka/
```

也可以與 [githubrepo](githubrepo.md) 同時記述。兩者皆存在時，以 `metainfo` 為優先。<br />
SSP 不會存取 metainfo 資料夾，只會保留記述的值。可透過屬性系統的 [metainfo](../../../list/propertysystem/property-system/general-property/metainfo.md) 取得此值。

metainfo-standard 建議除了將 metainfo 資料夾（`.ukagaka`）放在網路上，也將其納入 ghost 的 NAR 和 network update。依照[檔案結構](../../../manual/directory.md)，ghost 中的 `.ukagaka` 應放在 ghost 資料夾的直屬目錄下。即使 ghost 中包含 `.ukagaka`，此處記述的 URL 仍指向網路上的資料夾。<br />
先前 metainfo-standard 中使用的記述方式，即如 `metainfo.tags` 一般在 metainfo 項目前加上 `metainfo.`，已經廢止。沒有前綴的 `metainfo` 仍與以往一樣，表示 metainfo 資料夾的 URL。

**既定値:** 無值

**対応:** SSP 2.9.35
