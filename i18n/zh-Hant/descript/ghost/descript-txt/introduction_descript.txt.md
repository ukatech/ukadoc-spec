# descript.txt（ghost 的）

## 概述

ghost 的基本設定檔。<br />
可設定 ghost 名稱、作者名稱、shiori 設定、balloon 的基本位置資訊及圖示等各種資訊。

!!! note "可由 shell 的 descript.txt 覆寫的項目"
    與 shell 的 `descript.txt` 共通的項目（`sakura.name` / `kero.name`、owner draw 選單的圖片與顏色、balloon 和角色的位置、surface 位置資訊、滑鼠游標、`don't need ...`、`shiori.logo.*` 等）也可以寫在 ghost 的 `descript.txt` 中。<br />
    寫在 ghost 側的項目會成為整個 ghost 的預設值，若 shell 的 `descript.txt` 中有相同項目，則以 shell 側的設定為優先（覆寫）。<br />
    這些項目列於 [Shell 設定](../../shell/descript-txt/index.md)。適用的項目都標有「也可以寫在 ghost 側的 descript.txt 中」。覆寫機制與例外請參閱 [shell 覆寫](../../shell/descript-txt/caption_override.md)。

## 記述例 與基本寫法

```
charset,Shift_JIS
type,ghost
name,凡例さん
sakura.name,凡例さん
kero.name,斑糲岩
homeurl,http://ssp.shillest.net/ukadoc/manual/hogehoge/example/

craftman,ukadog
craftmanw,うか犬
craftmanurl,http://ssp.shillest.net/ukadoc/manual/index.html

shiori,satori.dll
```

type、name、sakuraname、keroname、craftman、craftmanw 為必填（在 SSP 中有些可省略）。

SHIORI 使用 Satori 等 dll 名稱不是「shiori.dll」的程式時，請注意不要忘記在 shiori 中指定 dll 名稱。

homeurl 除了寫在 descript.txt 中，也可以透過回覆 baseware 發出的 [SHIORI Resource](../../../list/shiori-resource/ghost/homeurl.md) 要求來設定（方法因 SHIORI 而異，此處省略）。<br />
基本上指定其中一處即可；若兩處都指定，須特別注意網站搬遷時忘記修改其中一處等錯誤。

此外，以 \\ 或 % 開頭的字串會被視為 Sakura Script 或環境變數的標籤，並因安全風險而遭到捨棄。若只想將其作為一般字元，必須以 \\\\ 或 \\% 等方式跳脫。
