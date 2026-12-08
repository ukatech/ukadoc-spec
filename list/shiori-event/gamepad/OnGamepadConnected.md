# OnGamepadConnected

**カテゴリ:** ゲームパッドイベント

ゲームパッドが接続された際に発生。SSP起動時に既に接続されていた場合も発生する。<br />
実機のゲームパッドのイベントは、起動中の全ゴーストに同時にブロードキャストされる。<br />
\[2.9.45\] [キーアサイン](../../sakura-script/gamepad/notes_gamepad_keyassign.md)の仮想ゲームパッド（パッドインデックス4）では、そのゴーストで最初のキーを割り当てたときに、そのゴーストにだけ発生する。

- **Reference0**: [パッドインデックス](caption_gamepad_padindex.md)。
- **Reference1**: \[2.9.45\] 入力元。実機のゲームパッドは `xinput`、キーアサインの仮想ゲームパッドは `keyboard`。

**対応:** SSP 2.7.54
