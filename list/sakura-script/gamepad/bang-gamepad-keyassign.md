# `\![gamepad,keyassign,キー名,割り当て先]`

**カテゴリ:** ゲームパッドコマンド

キーボードのキーを、仮想ゲームパッド（パッドインデックス4）のボタンか軸に割り当てる。割り当てたキーの押下・解放が `OnGamepadButtonDown` / `OnGamepadButtonUp` / `OnGamepadAxisMove` として、このゴーストにだけ届く。仕組みの全体は[キーアサインについて](notes_gamepad_keyassign.md)。<br />
対象になるのは、SSPで起動中のいずれかのゴーストが前面にある（フォーカスを持っている）ときに、ゴーストの窓へ届いたキー入力だけ。割り当てたキーは、そのゴーストへの `OnKeyPress` が届かなくなる。<br />
同じキーをもう一度指定すると、割り当て先を置き換える（押下中なら、古い割り当て先を解放して、新しい割り当て先の押下にする）。<br />
ゴースト（SHIORI）の起動ごとの状態で、保存されない。SHIORIのアンロードで消えるので、[OnInitialize](../../shiori-event/boot-close-change/OnInitialize.md) の応答（NOTIFY なので[ValueNotifyヘッダ](../../../spec/shiori3/response.md)）などで毎回登録する。NOTIFYでも実行できるタグ。認可されていないSSTP（外部から送られたスクリプト）では実行されない。<br />
指定が正しくないとき（未知のキー名・割り当て先、割り当てできないキー、側の指定が合わない軸）は、何もせず、エラーログに警告を記録する。

- **キー名**: キーの名前。[キー名一覧](../../shiori-event/other/caption_keyname.md)の名前（`w` `space` `return` `f5` `shift-left` など。大文字小文字は区別しない）、または `vk:` に続けた10進の仮想キーコード（`vk:96` はテンキーの `0`）。
  - 数字行とテンキーの `0`～`9`、主キーとテンキーの `-` `.` `/` のように、同じ名前のキーが2つあるときは、**両方**に割り当てる。片方だけにしたいときは `vk:` で指定する。
  - `shift` / `control` は左右どちらのキーにも反応する。`shift-left` / `shift-right` / `control-left` / `control-right` は、その側だけ。両方を割り当てたときは、左右を指定した割り当てが優先される。
  - 割り当てできないキーは[キーアサインについて](notes_gamepad_keyassign.md#割り当てできないキー)。
- **割り当て先**: 次のいずれか。大文字小文字は区別しない。
  - [ボタン名](../../shiori-event/gamepad/caption_gamepad_button.md): `A` `B` `X` `Y` `LB` `RB` `LSB` `RSB` `Start` `Back` `DPadUp` `DPadDown` `DPadLeft` `DPadRight`。押している間が押下中。
  - スティックの軸と側: `LeftStickX-` `LeftStickX+` `LeftStickY-` `LeftStickY+` `RightStickX-` `RightStickX+` `RightStickY-` `RightStickY+`。末尾の `+` / `-` はそのキーを押したときに軸が動く向き（`-` 側と `+` 側のキーを別々に割り当てる）。側を省略するとエラー。
  - トリガーの軸: `LeftTrigger` `RightTrigger`（押している間が最大値。`+` は付けても付けなくてもよく、`-` はエラー）。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,s,LeftStickY-]\![gamepad,keyassign,a,LeftStickX-]\![gamepad,keyassign,d,LeftStickX+]\![gamepad,keyassign,space,A]\![gamepad,keyassign,shift-left,B]
```

`W` `A` `S` `D` を左スティックに、`Space` を `A` ボタンに、左 `Shift` を `B` ボタンに割り当てる。矢印キーも同じ向きに割り当てたいときは、`up` `down` `left` `right` を同じ割り当て先で足す（同じ割り当て先に複数のキーを割り当てられる）。

```sakurascript
\![gamepad,keyassign,vk:96,X]
```

テンキーの `0` だけを `X` ボタンに割り当てる（数字行の `0` は割り当てない）。
