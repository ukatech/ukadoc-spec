# balloon,balloon name

**カテゴリ:** descript.txt

The name of this shell's default balloon. This is a candidate for the balloon to use when switching to this shell.<br />
The balloon to switch to is determined in the following order, with items higher in the list taking precedence.

1. The balloon the user last switched to while using this shell, if such a history exists
2. The ghost's [recommended.balloon](../../ghost/recommended-balloon/recommended.balloon.md) (recommended balloon)
3. This shell's default balloon (this item)
4. The ghost's [balloon](../../ghost/recommended-balloon/balloon.md) (default balloon)

If none is specified, the balloon does not change when switching shells.<br />
If the balloon determined by 2–4 differs from the current balloon, it is selected.<br />
The history in 1 is retained separately for each shell. Switching with `\![change,balloon,...]` is recorded in the history, as well as switching through menus and similar controls. Automatic switches based on default or recommended settings are not recorded, and reloading balloons or resetting settings does not add to the history (resetting settings clears it).<br />
If multiple balloons are specified, the first one found is used (the [default.balloon.path](default.balloon.path.md) setting is checked first).

**既定値:** None (the ghost's default balloon, the next candidate in the order above, is used)

**対応:** SSP
