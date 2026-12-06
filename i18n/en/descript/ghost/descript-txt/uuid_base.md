# uuid_base,string

**カテゴリ:** descript.txt

A base string for preventing UUID collisions. [metainfo-standard](https://ukatech.shillest.net/metainfo-standard/) recommends that ghosts with `uuid_base` in the metainfo folder's descript.txt also specify the same value in the ghost's descript.txt.<br />
This string is appended as-is to the string used to generate the UUID, such as the metainfo URL. Specify it in the ghost as well so that the UUID can be calculated without network access.

```txt
uuid_base,sample-ghost-1
```

The value can be obtained through the property system's [uuid_base](../../../list/propertysystem/property-system/general-property/uuid_base.md) property.

In metainfo-standard, the notation that prefixes entries with `metainfo.`, as in `metainfo.uuid_base`, has been deprecated. Specify the unprefixed `uuid_base` here.

**既定値:** No value

**対応:** SSP 2.9.35
