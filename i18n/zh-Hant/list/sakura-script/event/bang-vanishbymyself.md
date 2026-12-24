# `\![vanishbymyself]`

**カテゴリ:** 事件指令

不透過消滅指示，直接解除安裝自身的 ghost。<br />
請注意，執行時不會顯示確認對話方塊，而是立即執行。<br />
是否會執行刪除取決於使用者端的 SSP 設定。

在 SSP 中可指定以下選項。省略時，會不經確認直接刪除，並由 SSP 選擇切換對象。<br />
`\![vanishbymyself,ゴースト名]` 指定刪除後要切換至的 ghost（若找不到則由 SSP 自動選擇適當的對象）<br />
`\![vanishbymyself,--option=query]` 2.5.82 : 顯示刪除確認對話方塊。與從選單執行時相同。

**対応:** Materia / SSP / Ninix

## 記述例

```
自分自身を削除。Send Boxからのサンプル入力での実行時は要注意。\![vanishbymyself]
```
