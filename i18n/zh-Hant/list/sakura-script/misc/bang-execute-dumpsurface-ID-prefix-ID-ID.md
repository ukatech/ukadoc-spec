# `\![execute,dumpsurface,ディレクトリ,スコープID,サーフェスリスト,prefix,イベントID,ゼロ位置切り出し,アニメーションID]`

**カテゴリ:** 未分類指令

將合成後的 surface 圖像輸出至指定目錄。<br />
未指定事件 ID 時，腳本會停止執行，直到處理完成。<br />
scope ID：指定與 `\s` 標籤相同的 ID。此設定會影響 dressup 狀態等依 scope 而異的處理。<br />
surface 清單：指定與 [surface ID 指定](../../../descript/shell-surfaces/surface-brace/caption_surfacebraceid.md)相同的格式，或指定以下值。<br />
\_\_system_surface_all\_\_：輸出所有作為 shell 有效的 surface<br />
\_\_system_surface_defined\_\_：僅輸出 surfaces.txt 中定義的所有 surface<br />
參考：若要在 Sakura Script 的方括號參數中指定逗號，可用 " " 括住。<br />
prefix：（可省略）加在輸出檔案名稱開頭的字串。省略時為 surface。<br />
事件 ID：（可省略）指定後，會在繼續執行 Sakura Script 後續內容的同時輸出，並在完成後觸發指定事件。Reference0 包含成功輸出的檔案數。<br />
從零位置擷取：（可省略）省略時為 0。指定 1 時，無論動畫定義為何，一律從 0,0 開始輸出，忽略負座標部分。<br />
動畫 ID：（可省略）指定後，會在輸出各 surface 的一般圖像（prefix+surface 編號.png）後，以與 `\i[ID]` 相同的方式播放該動畫，並在每次圖樣推進時輸出圖像，從 prefix+surface 編號\_0000.png 開始，以從 0 起算的 4 位數連號命名。只能指定一個 ID。詳細行為與啟動選項 --dump-animation 相同。事件的 Reference0 包含連號圖像在內的檔案數。\[2.9.05\]<br />
基於安全考量，輸出目的地僅限 SSP 管理的資料夾（ghost 資料夾、balloon 資料夾等在「資料夾」設定中指定的位置）及其下層。<br />
此外，此限制可能視需要加強，因此建議僅使用存放 ghost 自身資料的資料夾及其下層。<br />
若輸出目的地超出限制範圍，不會輸出任何內容，並會記錄至錯誤日誌。

\[2.9.08\] 也可使用以下格式指定。以 -- 開頭的引數順序不限，也可與上述各引數混用（不以 -- 開頭的引數會依出現順序視為目錄、scope ID、surface 清單、prefix、事件 ID、從零位置擷取、動畫 ID）。<br />
除了目錄和 surface 清單外皆可省略，省略 scope ID 時為 0。省略 surface 清單時，不會輸出任何內容。

- **--dir=目錄**：輸出目的地目錄。
- **--scope=scope ID**：scope ID。省略時為 0。
- **--surface=surface 清單**：surface 清單。不可省略。若包含逗號，請如 "--surface=0,10" 一樣以雙引號括住整個引數。
- **--prefix=prefix**：加在輸出檔案名稱開頭的字串。省略時為 surface。
- **--event=事件 ID**：事件 ID。--async= 也相同。省略時，腳本會停止執行，直到處理完成。
- **--fromzero=布林值**：從零位置擷取。省略時為 0。
- **--animation=動畫 ID**：動畫 ID。省略時不指定。

**対応:** SSP \[2.5.98\]

## 記述例

```sakurascript
\0のサーフェス0～9をdumpフォルダに出力する。\![execute,dumpsurface,--dir=dump,--scope=0,"--surface=0-9"]
```
