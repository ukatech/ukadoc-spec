# uuid_base,string

**カテゴリ:** descript.txt

A base string for preventing UUID collisions. For ghosts that specify `uuid_base` in the metainfo folder's descript.txt, [metainfo-standard](https://github.com/ukatech/metainfo-standard) recommends writing the same value in the ghost's descript.txt as well.<br />
This string is appended as-is to the string used to generate the UUID, such as the metainfo URL. Specify it in the ghost as well so that the UUID can be calculated without network access.

```txt
uuid_base,sample-ghost-1
```

The value can be retrieved using [uuid_base](../../../list/propertysystem/property-system/general-property/uuid_base.md) in the property system.

In metainfo-standard, the syntax using the `metainfo.` prefix, as in `metainfo.uuid_base`, has been deprecated. Specify `uuid_base` here without the prefix.

**既定値:** No value

**対応:** SSP 2.9.35
