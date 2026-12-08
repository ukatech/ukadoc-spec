# OnGamepadButtonDown

**カテゴリ:** ゲームパッドイベント

ゲームパッドのボタンが押された瞬間に発生。<br />
ボタンを押し続けている間は発生しない（押した瞬間のみ）。<br />
複数のボタンが同時に変化した場合、ボタンごとに個別のイベントが発生する。<br />
実機のゲームパッドのイベントは起動中の全ゴーストに同時にブロードキャストされる。<br />
\[2.9.45\] [キーアサイン](../../sakura-script/gamepad/notes_gamepad_keyassign.md)で割り当てたキーを押したときは、仮想ゲームパッド（パッドインデックス4）のボタンが押されたものとして、キーを割り当てたゴーストにだけ発生する。

- **Reference0**: [パッドインデックス](caption_gamepad_padindex.md)。
- **Reference1**: [ボタン名](caption_gamepad_button.md)。
- **Reference2**: \[2.9.45\] 入力元。実機のゲームパッドは `xinput`、キーアサインの仮想ゲームパッドは `keyboard`。

**対応:** SSP 2.7.54
