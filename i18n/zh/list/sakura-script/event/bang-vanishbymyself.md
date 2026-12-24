# `\![vanishbymyself]`

**カテゴリ:** 事件命令

不发出消失指示，卸载自身 ghost。<br />
注意，执行时不会显示确认对话框，而是立即执行。<br />
是否执行删除取决于用户的 SSP 设置。

SSP 中可以指定以下选项。省略时，不经确认直接删除，切换目标由 SSP 选择。<br />
`\![vanishbymyself,ゴースト名]` 指定删除后要切换到的 ghost（若未找到，则由 SSP 自动选择合适的 ghost）<br />
`\![vanishbymyself,--option=query]` 2.5.82 : 显示删除确认对话框。与从菜单执行时相同。

**対応:** Materia / SSP / Ninix

## 記述例

```
自分自身を削除。Send Boxからのサンプル入力での実行時は要注意。\![vanishbymyself]
```
