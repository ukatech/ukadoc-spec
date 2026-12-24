# CompressArchive

**カテゴリ:** internal_file

將資料夾壓縮成 ZIP 檔案（或 7z 檔案）。可從 SAORI over DirectSSTP 呼叫與 [SSTP 的 EXECUTE](../../sstp/method_execute.md) 的`CompressArchive`相同的處理。<br />
封存檔格式由壓縮目的地的副檔名決定。`.7z`為 7z（使用 LZMA 進行固實壓縮），其他一律為 ZIP（即使指定`.lzh`或`.cab`，內容仍是 ZIP）。<br />
封存處理可能需要數秒，因此強烈建議使用[`--async`](../async.md)。若同步呼叫，處理期間 ghost 會停止運作。

- **Argument1**：壓縮目的地封存檔的路徑。相對路徑以 ghost 的資料夾（ghost/master）為基準。分隔符號可使用`/`或`\`。在沒有 ghost 的情況下呼叫並傳入相對路徑時，回傳 400（`ghost required`）。
- **Argument2**：要壓縮的資料夾路徑（遞迴包含其中的檔案，但不包含隱藏檔案與隱藏資料夾，包含其內容）。寫法與 Argument1 相同。若不存在，回傳 400（`file not found`）。此路徑不限於 SSP 管理的資料夾，也可壓縮管理範圍外的資料夾（只有壓縮目的地受到限制）。\[SSP 2.9.33\] 若傳入的不是資料夾（例如檔案路徑），回傳 400（`invalid parameter`）。在此之前，傳入檔案路徑時會以 500（`file not found`）回報失敗。

選項如下（同名選項指定兩次時，以後者為準）。

- --password=密碼……使用指定的密碼加密（ZIP 使用 AES 加密 ZIP）。
- --option=選項……將下列值以逗號分隔，**合併成一個選項**指定（例如`--option=overwrite,lzma`。若分成兩個`--option=`指定，只有後者有效）。<br />
  overwrite……如果壓縮目的地的封存檔已存在，則取代它。<br />
  append……如果壓縮目的地的封存檔已存在，則加入其中。如果其中已有同名檔案，則以新檔案取代（不區分大小寫）。在 \[SSP 2.9.52\] 以前的版本中，加入 ZIP 會導致原有內容無法取出，因此只能用於 7z。<br />
  lzma……使用 LZMA 壓縮（適用於 ZIP；7z 一律使用 LZMA，因此指定與否沒有差異）。<br />
  headerencrypt……也加密標頭（檔案名稱清單）（需要`--password=`）。**僅對 7z 有效，對 ZIP 不會產生任何作用**（ZIP 的檔案名稱會保持未加密）。<br />
  如果壓縮目的地的封存檔已存在，且未指定`overwrite`或`append`，則回傳 400（`file exists`）。

成功時回傳 200，`Result`包含壓縮的檔案數、`Value0`包含壓縮後的位元組數、`Value1`包含壓縮前（展開後）的位元組數（十進位整數）。這些值與 SSTP EXECUTE 的 [OnCompressArchiveComplete](../../../list/shiori-event/other/OnCompressArchiveComplete.md) 的`Reference1`至`Reference3`相同；使用[`--async`](../async.md)時，則分別放入`Reference1`（`Result`）以及`Reference4`、`Reference5`（`Value0`、`Value1`）。<br />
ZIP 的`Value0`是封存檔增加的位元組數（包含標頭和中央目錄；使用`append`時僅計算新增部分），比僅計算壓縮資料的大小略大。<br />
\[SSP 2.9.26\] ZIP 也會正確填入檔案數和位元組數（在 \[SSP 2.9.25\] 中，壓縮為 ZIP 時這些值為 0）。

失敗情況如下。400 包含`file not found`（壓縮來源不存在）/ `invalid parameter`（引數不足、路徑為空、選項無效、\[SSP 2.9.33\] 壓縮來源不是資料夾）/ `ghost required` / `file exists` / `path not allowed`（壓縮目的地位於 SSP 管理的資料夾之外）。500 則表示`open failed`等壓縮失敗的原因。

基於安全性考量，壓縮目的地限制在 SSP 管理的資料夾（ghost 資料夾、balloon 資料夾等，在「資料夾」設定中指定的位置）之下。路徑會在解析`..`等項目後進行檢查。此外，由於此限制可能視需要加強，建議限定在存放 ghost 自身資料的資料夾之下。

## 記述例

```
Argument0: CompressArchive
Argument1: save/backup.zip
Argument2: save/data
Argument3: --option=overwrite
Argument4: --async=OnBackupDone

→ 204（結果はOnBackupDoneイベントで届く）
```

**対応:** SSP 2.9.25
