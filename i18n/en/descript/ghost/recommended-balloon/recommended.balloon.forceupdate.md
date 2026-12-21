# recommended.balloon.forceupdate,0/1

**カテゴリ:** descript.txt - Recommended balloons

When set to 1, the recommended balloon is updated along with the ghost's network update, even if SSP's "Check for balloon and shell updates when performing an update" setting is OFF.<br />
This applies to installed balloons specified by [recommended.balloon](recommended.balloon.md) and [recommended.balloon.path](recommended.balloon.path.md).<br />
During automatic updates, the balloon is updated only if the ghost itself has an update.

!!! note "Note"
    This setting is intended for special ghosts whose processing is closely tied to the balloon, such that updating only one of them would prevent correct operation. Do not normally specify it.

!!! note "Note"
    In SSP 2.9.52 and earlier, the balloon currently in use is excluded from updates when the above setting is OFF.

**既定値:** 0

**対応:** SSP
