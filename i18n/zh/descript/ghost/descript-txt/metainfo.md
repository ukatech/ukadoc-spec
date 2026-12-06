# metainfo,URL

**カテゴリ:** descript.txt

存放 ghost 信息的 metainfo 文件夹的 URL。[metainfo-standard](https://ukatech.shillest.net/metainfo-standard/) 建议也在 ghost 的 descript.txt 中填写的条目之一。<br />
拥有 metainfo 文件夹的 ghost 应在此填写 URL，以便应用程序从该 ghost 找到 metainfo 文件夹，并[无需网络即可计算 UUID](../../../list/propertysystem/property-system/general-property/uuid.md)。<br />
UUID 根据 URL 字符串本身生成。修改 URL 时，包括末尾是否有 `/`，UUID 都会改变。

```txt
metainfo,https://raw.githubusercontent.com/Taromati2/Taromati2/master/.ukagaka/
```

可以与 [githubrepo](githubrepo.md) 同时填写。两者都存在时优先使用 `metainfo`。<br />
SSP 不会访问 metainfo 文件夹，只会保存所填写的值。可通过属性系统的 [metainfo](../../../list/propertysystem/property-system/general-property/metainfo.md) 获取该值。

metainfo-standard 建议不仅将 metainfo 文件夹（`.ukagaka`）放在网络上，还应将其包含在 ghost 的 NAR 和 network update 中。在[文件结构](../../../manual/directory.md)中，ghost 内的 `.ukagaka` 直接放在 ghost 文件夹下。即使 ghost 中包含 `.ukagaka`，此处填写的 URL 仍指向网络上的文件夹。<br />
旧版 metainfo-standard 中以 `metainfo.tags` 为例，在 metainfo 项目前加上 `metainfo.` 的写法已废止。不带前缀的 `metainfo` 仍表示 metainfo 文件夹的 URL。

**既定値:** 无值

**対応:** SSP 2.9.35
