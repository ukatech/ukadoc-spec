# 整體結構

## ghost 與 shell

ghost 的組態檔案放置在 baseware（SSP、materia 等）的 ghost 儲存資料夾中。

每個 ghost 都必須擁有一個 master ghost 和一個 master shell。

從 shell 的角度來看，每個 shell 都必定隸屬於某個 ghost。

因此，兩者的檔案結構如下，shell 包含在 ghost 之中。

```filetree
+-(myghost)
　　+-ghost
　　　　+-master
　　　　　　+-descript.txt
　　　　　　+-shiori.dll
　　　　　　+-makoto.dll
　　　　　　+-updates2.dau
　　　　　　+-*.ico
　　　　　　+-*.cur
　　+-shell
　　　　+-master
　　　　　　+-descript.txt
　　　　　　+-surface*.png
　　　　　　+-surface*.pna
　　　　　　+-(element).png
　　　　　　+-(element).pna
　　　　　　+-surfaces.txt
　　　　　　+-makoto.dll (必要な時のみ)
　　　　　　+-menu_background.png
　　　　　　+-menu_foreground.png
　　　　　　+-menu_sidebar.png
　　　　　　+-readme.txt (必要な時のみ)
　　　　　　+-thumbnail.png
　　　　　　+-surfaces**.txt (SSPのみ）
　　　　　　+-surfacetable.txt (必要な時のみ)(SSPのみ)
　　　　　　+-alias.txt (必要な時のみ)(旧仕様）
　　　　+-(additional_shell)
　　+-delete.txt (必要な時のみ)
　　+-delete1.txt (delete[数字].txtも追加で認識できる)
　　+-developer_options.txt (必要な時のみ)(SSPのみ)
　　+-.narignore (必要な時のみ)(SSPのみ)
　　+-.updateignore (必要な時のみ)(SSPのみ)
　　+-.narinclude (必要な時のみ)(SSPのみ)
　　+-.updateinclude (必要な時のみ)(SSPのみ)
　　+-.ukagaka (必要な時のみ)
　　+-readme.txt または readme.md (必要な時のみ)
　　+-terms.txt または terms.md (必要な時のみ)
　　+-thumbnail.png
```

## balloon

balloon 不屬於個別 ghost，而是由單一 baseware 集中管理，供所有 ghost 共用。

各 balloon 的組態檔案放置在 baseware 的 balloon 儲存資料夾下，結構如下。

```filetree
+-(myballoon)
　　+-descript.txt
　　+-balloons*s.txt
　　+-balloonk*s.txt
　　+-readme.txt または readme.md (必要な時のみ)
　　+-terms.txt または terms.md (必要な時のみ)
　　+-balloons*.png
　　+-balloonk*.png
　　+-balloons*.pna （MATERIA不可）
　　+-balloonk*.pna （MATERIA不可）
　　+-balloonc*.png
　　+-online*.png
　　+-sstp.png
　　+-arrow*.png
　　+-thumbnail.png
　　+-ok_down.png/ok_up.png （SSPのみ）
　　+-cancel_down.png/cancel_up.png （SSPのみ）
　　+-mode_down.png/mode_up.png （SSPのみ）
　　+-sstp_new.png （SSPのみ）
　　+-marker.png （SSPのみ）
　　+-delete.txt (SSPのみ・必要な時のみ)
　　+-delete1.txt (delete[数字].txtも追加で認識できる)
```

- **(myghost)\\**: 各 ghost 的主目錄（根資料夾）。

  建議資料夾名稱使用英數字元。

- **(myghost)\\ghost\\**: 存放 ghost 內部運作用檔案的資料夾。

- **(myghost)\\ghost\\master\\**: ghost 預設使用的資料夾。

  目前只使用 master（過去設計的遺留）。

ghost 資料夾內檔案結構的詳細資訊，請參閱「[ghost](ghost.md)」頁面。

關於 makoto.dll，請參閱「[轉譯器](translator.md)」頁面。

- **(myghost)\\shell\\**: 存放 ghost 的 shell（圖形顯示用檔案群）資料夾的資料夾。

- **(myghost)\\shell\\master\\**: 預設 shell 的資料夾。必須存在。

- **(myghost)\\shell\\(additional_shell)\\**: 額外 shell 的資料夾。名稱可任意指定（建議使用英數字元）。檔案結構與 master 相同。

  數量不限。存在時可從 owner draw 選單等處切換選擇。

shell 資料夾內檔案結構的詳細資訊，請參閱「[shell](shell.md)」頁面。

關於 menu_background.png、menu_foreground.png、menu_sidebar.png，請參閱「[owner draw 選單](owner-draw-menu.md)」頁面。

關於 makoto.dll，請參閱「[轉譯器](translator.md)」頁面。

- **(myghost)\\[delete.txt](../descript/install/delete.txt/index.md)**: 檔案刪除設定檔。

  詳細資訊請參閱[連結頁面](../descript/install/delete.txt/index.md)。

  可省略。

- **(myghost)\\[developer_options.txt](../descript/install/developer_options.txt/index.md)**: SSP 專用。nar 及更新檔案建立功能的設定檔。

  詳細資訊請參閱[連結頁面](../descript/install/developer_options.txt/index.md)。

  可省略。

- **(myghost)\\readme.txt 或 readme.md**: 整個 ghost 的 readme。

  通常會明確記載散布者、散布來源等資訊。

  若在第 1 行寫入 charset,UTF-8，或包含 BOM，也可使用 Shift JIS 以外的編碼。

  除了在安裝時開啟，也可從 owner draw 選單等處開啟。

  可省略，但建議提供。

  可以使用 readme.md 代替 readme.txt，此時會解析 Markdown 格式，並以字體大小、表格等格式呈現。<br />
  也可解析嵌入圖片 `\![画像説明]`(圖片路徑)，但僅在圖片路徑為相對路徑、ghost 中實際存在該檔案，且格式為 PNG 或 JPEG 時可用。

- **(myghost)\\terms.txt 或 terms.md**: 顯示使用條件。在安裝 NAR/ZIP 檔案之前，會出現顯示此內容的對話方塊。

  由於會中斷安裝並顯示對話方塊，請僅在確實需要時提供。

  與 readme 相同，若在第 1 行寫入 charset,UTF-8，或包含 BOM，也可使用 Shift JIS 以外的編碼。

  可省略，且*不需要時建議省略*。

  terms.md 也可在與 readme.md 相同的條件下使用。

- **(myghost)\\thumbnail.png**: 在選單樹中選擇 ghost 時顯示的縮圖。

  可使用的圖片格式為 png 或 jpg。

  將 png 重新命名為 pnr 後，與圖片左上角 1 個像素（座標 0,0）相同的顏色會變為透明。

  可省略。

- **(myghost)\\.ukagaka\\**: metainfo 資料夾。以介紹 ghost 的網站或管理工具可讀取的格式，存放 ghost 的名稱、作者、預覽圖片、標籤等資訊。格式由 [metainfo-standard](https://ukatech.shillest.net/metainfo-standard/) 定義。

  與 baseware 的運作無關（SSP 不會存取 metainfo 資料夾）。<br />
  除了放在網路上（例如 GitHub），也建議將其包含在 ghost 的 NAR 和 network update 中。網路上 metainfo 資料夾的 URL 寫在 `ghost\master\descript.txt` 的 [metainfo](../descript/ghost/descript-txt/metainfo.md) 中。

  包含在 NAR 和更新檔案中時，請確認未在 [.narignore / .updateignore / .narinclude / .updateinclude](../descript/install/narignore-updateignore-narinclude-updateinclude.md) 或 [developer_options.txt](../descript/install/developer_options.txt/index.md) 中排除 `.ukagaka`。隱藏檔案會在[產生更新檔案](../spec/update-file/generation.md)時被排除。

  可省略。

- **(myballoon)\\**: 各 balloon 的主目錄（根資料夾）。

  建議資料夾名稱使用英數字元。

balloon 資料夾內檔案結構的詳細資訊，請參閱「[balloon](balloon.md)」頁面。
