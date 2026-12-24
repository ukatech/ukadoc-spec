# shiori.logo.file,檔案名稱

**カテゴリ:** descript.txt

用於AI圖表背景的圖片檔案名稱。<br />
顯示多個圖表時，會讀取在副檔名前加上數字的檔案。<br />
例如：指定aigraph.png時，會讀取aigraph0.png、aigraph1.png…<br />
圖片大小為288x288px時，會填滿圖表繪製區域。<br />
深色模式時會使用名稱後面加上\_dark的檔案。以上述範例而言，就是aigraph0_dark.png。若沒有該檔案，則固定以淺色模式顯示。

[也可以寫在ghost的descript.txt中](caption_override.md)。兩邊都寫入時，以shell側為優先。

**既定値:** ai.png（數字與\_dark的加法同上）。若沒有，則使用baseware標準圖片

**対応:** Materia廢止規格 / SSP 多個圖表指定自2.4.26起 深色模式自2.8.56起
