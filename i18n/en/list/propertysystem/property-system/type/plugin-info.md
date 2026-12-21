# Plugin information

**カテゴリ:** Property system \> Type

Information about one plugin.

## Specifying the target

| Syntax | Example | Target |
|---|---|---|
| [pluginlist(plugin name/path/ID)](../pluginlist-ID.md) | `pluginlist(プラグイン名).name` | An installed plugin matching the name or other value |
| [pluginlist.index(ID)](../pluginlist.index-ID.md) | `pluginlist.index(0).name` | The installed plugin at index ID |
| [history.plugin(plugin name/path/ID)](../history.plugin-ID.md) | `history.plugin(プラグイン名).name` | A recently used plugin matching the name or other value |
| [history.plugin.index(ID)](../history.plugin.index-ID.md) | `history.plugin.index(0).name` | The recently used plugin at index ID |

The ID in `index(ID)` is the position in the list, starting at 0. The ID in `pluginlist(プラグイン名/パス/ID)` is the `id` in the plugin's descript.txt.

## Available properties

| Property name | Description |
|---|---|
| [name](../general-property/name.md) | Name |
| [craftmanw](../general-property/craftmanw.md) | Author's name |
| [craftmanurl](../general-property/craftmanurl.md) | Distribution URL |
| [path](../general-property/path.md) | Path |
| [thumbnail](../general-property/thumbnail.md) | Thumbnail |
| [update_result](../general-property/update_result.md) | Update result |
| [update_time](../general-property/update_time.md) | Update time |
| [install_time](../general-property/install_time.md) | Installation date and time |
| [homeurl](../general-property/homeurl.md) | homeurl |
| [metainfo](../general-property/metainfo.md) | metainfo in descript.txt |
| [githubrepo](../general-property/githubrepo.md) | githubrepo in descript.txt |
| [uuid_base](../general-property/uuid_base.md) | uuid_base in descript.txt |
| [uuid](../general-property/uuid.md) | UUID |
| [index](../general-property/index-item.md) | Position in the list |
| [id](../general-property/id.md) | id in descript.txt |
| [ext.extension property name](../pluginlist-ID-.ext.md) | Extension property specific to the plugin |
