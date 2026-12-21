# Shell information

**カテゴリ:** Property system \> Type

Information about one shell. The target is a shell of the current ghost.

## Specifying the target

| Syntax | Example | Target |
|---|---|---|
| [currentghost.shelllist(shell name/path)](../currentghost.shelllist.md) | `currentghost.shelllist(master).name` | A shell with a matching name or other identifier |
| [currentghost.shelllist.index(ID)](../currentghost.shelllist.index-ID.md) | `currentghost.shelllist.index(0).name` | The shell at the specified ID in the list |
| [currentghost.shelllist.current](../currentghost.shelllist.current.md) | `currentghost.shelllist.current.name` | The current shell |

IDs start at 0.

## Available properties

| Property name | Description |
|---|---|
| [name](../general-property/name.md) | Name |
| [craftmanw](../general-property/craftmanw.md) | Author name |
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
| [sakuraname](../general-property/sakuraname.md) | Main character name specified in the shell's descript.txt |
| [keroname](../general-property/keroname.md) | Partner character name specified in the shell's descript.txt |
| [menu](../general-property/menu.md) | Hidden state in the shell selection menu. *\[SET supported\]* |
