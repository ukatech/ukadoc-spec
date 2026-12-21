# Balloon information

**カテゴリ:** Property system \> type

Information about a single balloon.

## Specifying the target

| Syntax | Example | Target |
|---|---|---|
| [currentghost.balloon](../currentghost.balloon.md) | `currentghost.balloon.name` | The balloon used by the current ghost |
| [balloonlist(balloon name/path)](../balloonlist.md) | `balloonlist(バルーン名).name` | An installed balloon matching the name or other criteria |
| [balloonlist.index(ID)](../balloonlist.index-ID.md) | `balloonlist.index(0).name` | The installed balloon at the specified ID |
| [history.balloon(balloon name/path)](../history.balloon.md) | `history.balloon(バルーン名).name` | A recently used balloon matching the name or other criteria |
| [history.balloon.index(ID)](../history.balloon.index-ID.md) | `history.balloon.index(0).name` | The recently used balloon at the specified ID |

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
| [recommended.ghost.name](../general-property/recommended.ghost.name.md) | recommended.ghost in descript.txt |
| [recommended.ghost.path](../general-property/recommended.ghost.path.md) | recommended.ghost.path in descript.txt |

To retrieve the size or position of a displayed balloon, specify a scope after `currentghost.balloon`, as in `currentghost.balloon.scope(0).validwidth`. This information cannot be retrieved through `balloonlist` or `history.balloon`.
