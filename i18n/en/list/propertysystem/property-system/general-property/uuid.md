# uuid

**カテゴリ:** Property system \> General property names

The UUID of the target. SSP calculates it using only locally available information, following the [metainfo-standard](https://ukatech.shillest.net/metainfo-standard/) procedure. It does not access the network.

1. Select `uuidvalue`.
   - If a metainfo folder exists, use its URL: the value of [metainfo](../../../../descript/ghost/descript-txt/metainfo.md) in descript.txt, or, if absent, a URL derived from [githubrepo](../../../../descript/ghost/descript-txt/githubrepo.md) (assuming `master` is the default branch).
   - Otherwise, use [homeurl](../../../../descript/ghost/descript-txt/homeurl.md) in descript.txt (without URL conversion). Unlike the `homeurl` property, this does not use values from var.txt or SHIORI. This avoids using the network or another process and keeps the value stable over time.
   - If that is also absent, use the name (`name`).
2. If [uuid_base](../../../../descript/ghost/descript-txt/uuid_base.md) is present in descript.txt, append its contents to `uuidvalue`.
3. Encode `uuidvalue` as UTF-8 (without adding a trailing newline), calculate its MD5 hash, and encode the resulting binary in base64.

For example, the UUID generated from `https://raw.githubusercontent.com/Taromati2/Taromati2/master/.ukagaka/` is `R5dVNluBvKjtQqjP0dAuoA==`.

The metainfo folder is not read, so relocation via `jump_to.txt` and past UUIDs are not reflected.<br />
If `uuidvalue` is empty (there is no name either), retrieval fails.

In [ghostlist](../ghostlist.md), [balloonlist](../balloonlist.md), and [activeghostlist](../activeghostlist.md), this UUID can be written inside the parentheses instead of a name. It can also be used to specify an SSTP recipient ([ReceiverGhostUUID](../../../../spec/sstp/req_res.md), [IfGhost](../../../../spec/sstp/method_send.md)).

A UUID can also be used instead of a name in Sakura Script commands that accept ghost, balloon, shell, or plugin names (`\![change,ghost,...]`, `\![call,ghost,...]`, `\![change,shell,...]`, `\![change,balloon,...]`, `\![raiseother,...]`, `\![notifyother,...]`, `\![raiseplugin,...]`, `\![notifyplugin,...]`, `\![timerraiseother,...]`, `\![timernotifyother,...]`, `\![timerraiseplugin,...]`, `\![timernotifyplugin,...]`) and in the `--ghost` startup option. If the value does not match a name or similar identifier, it is matched as a UUID only if it has the UUID form (22 base64 characters followed by `==`).

In the property system, a UUID can be written inside the parentheses of `ghostlist`, `balloonlist`, `activeghostlist`, and `pluginlist`, as well as `history.ghost`, `history.balloon`, `history.plugin`, and `rateofuselist`. History and usage statistics are recorded internally by name or path, not by UUID (the storage format does not change). When a UUID is specified, the installed ghosts and other items are searched for a matching UUID, and that item's records are retrieved.

A UUID can also be used instead of a name in `balloon` and `recommended.balloon` in a ghost's descript.txt and in `recommended.ghost` in a balloon's descript.txt.

Plugins have both an `id` in descript.txt (a GUID chosen by the plugin itself, matched as an ID as before) and this `uuid`. They are distinct, and `id` is not replaced by `uuid`.

**対応:** SSP 2.9.35
