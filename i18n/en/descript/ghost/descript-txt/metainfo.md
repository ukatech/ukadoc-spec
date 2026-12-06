# metainfo,URL

**カテゴリ:** descript.txt

The URL of the metainfo folder containing information about the ghost. This is one of the entries that [metainfo-standard](https://ukatech.shillest.net/metainfo-standard/) recommends writing in the ghost's descript.txt as well.<br />
Ghosts with a metainfo folder should specify its URL here so that applications can locate it from the ghost and [calculate the UUID without network access](../../../list/propertysystem/property-system/general-property/uuid.md).<br />
The UUID is generated from the URL string itself. Changing the URL, including adding or removing the trailing `/`, changes the UUID.

```txt
metainfo,https://raw.githubusercontent.com/Taromati2/Taromati2/master/.ukagaka/
```

This may be specified alongside [githubrepo](githubrepo.md). If both are present, `metainfo` takes precedence.<br />
SSP does not access the metainfo folder; it only retains the specified value. The value can be obtained through the property system's [metainfo](../../../list/propertysystem/property-system/general-property/metainfo.md) property.

metainfo-standard recommends including the metainfo folder (`.ukagaka`) in the ghost's NAR and network updates, in addition to hosting it online. In the ghost's [file structure](../../../manual/directory.md), place `.ukagaka` directly under the ghost's folder. The URL specified here points to the online folder, even if `.ukagaka` is included in the ghost.<br />
The method used in earlier versions of metainfo-standard, in which metainfo entries were prefixed with `metainfo.`, as in `metainfo.tags`, has been deprecated. The unprefixed `metainfo` remains the URL of the metainfo folder.

**既定値:** No value

**対応:** SSP 2.9.35
