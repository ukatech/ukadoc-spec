# metainfo,URL

**カテゴリ:** descript.txt

The URL of the metainfo folder containing information about the ghost. This is one of the entries that [metainfo-standard](https://github.com/ukatech/metainfo-standard) recommends writing in the ghost's descript.txt as well.<br />
Ghosts with a metainfo folder should specify its URL here so that applications can find the metainfo folder from the ghost and [calculate the UUID without network access](../../../list/propertysystem/property-system/general-property/uuid.md).<br />
The UUID is generated from the URL string itself. Changing the URL, including adding or removing a trailing `/`, changes the UUID.

```txt
metainfo,https://raw.githubusercontent.com/Taromati2/Taromati2/master/.ukagaka/
```

This can be specified alongside [githubrepo](githubrepo.md). If both are present, `metainfo` takes precedence.<br />
SSP does not access the metainfo folder; it only retains the specified value. The value can be retrieved using [metainfo](../../../list/propertysystem/property-system/general-property/metainfo.md) in the property system.

metainfo-standard recommends including the metainfo folder (`.ukagaka`) in the ghost's NAR and network update as well as placing it online. In the ghost, place `.ukagaka` directly under the ghost folder in the [file structure](../../../manual/directory.md). The URL specified here points to the online folder, even if `.ukagaka` is included in the ghost.<br />
The older metainfo-standard syntax of prefixing metainfo entries with `metainfo.`, as in `metainfo.tags`, has been deprecated. The unprefixed `metainfo` remains the URL of the metainfo folder.

**既定値:** No value

**対応:** SSP 2.9.35
