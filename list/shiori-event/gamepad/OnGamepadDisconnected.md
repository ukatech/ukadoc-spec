# OnGamepadDisconnected

**カテゴリ:** ゲームパッドイベント

ゲームパッドが切断された際に発生。<br />
実機のゲームパッドのイベントは、起動中の全ゴーストに同時にブロードキャストされる。<br />
\[2.9.45\] [キーアサイン](../../sakura-script/gamepad/notes_gamepad_keyassign.md)の仮想ゲームパッド（パッドインデックス4）では、そのゴーストの最後の割り当てを外したときに、そのゴーストにだけ発生する。

- **Reference0**: [パッドインデックス](caption_gamepad_padindex.md)。
- **Reference1**: \[2.9.45\] 入力元。実機のゲームパッドは `xinput`、キーアサインの仮想ゲームパッドは `keyboard`。

**対応:** SSP 2.7.54
