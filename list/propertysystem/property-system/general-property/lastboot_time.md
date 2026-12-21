# lastboot_time

**カテゴリ:** プロパティシステム \> 汎用プロパティ名

**型:** [ゴースト情報](../type/ghost-info.md)

対象のゴーストを最後に起動した日時。年,月,日,時,分,秒の形式（ローカル時刻）。記録がなければ0,0,0,0,0,0。<br />
ゴーストの起動時に記録するので、起動中のゴーストでは前回ではなく今回の起動の日時になる。一度取得した値は、SSPを終了するまで更新されないことがある。

**対応:** SSP

## 使えるパス

- **ゴースト情報**: `currentghost.lastboot_time` / `ghostlist.current.lastboot_time` / `ghostlist(Emily/Phase4.5).lastboot_time` / `ghostlist.index(0).lastboot_time` / `activeghostlist.current.lastboot_time` / `activeghostlist(Emily/Phase4.5).lastboot_time` / `activeghostlist.index(0).lastboot_time` / `history.ghost(Emily/Phase4.5).lastboot_time` / `history.ghost.index(0).lastboot_time`
