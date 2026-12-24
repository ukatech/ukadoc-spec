# shiori.logo.file,文件名

**カテゴリ:** descript.txt

用作AI图表背景的图像文件名。<br />
显示多个图表时，读取扩展名前加有数字的文件。<br />
例如：指定aigraph.png时，读取aigraph0.png、aigraph1.png……<br />
图像尺寸为288x288px时会铺满图表绘制区域。<br />
深色模式下，使用文件名末尾附加\_dark的文件。以上述示例而言，即aigraph0_dark.png。如果不存在，则固定显示浅色模式的图像。

[也可写在ghost侧的descript.txt中](caption_override.md)。两侧均有设置时，优先使用shell侧的设置。

**既定値:** ai.png（数字和\_dark的添加方式同上）。如果不存在，则使用baseware的默认图像

**対応:** Materia 废止规格 / SSP 多个指定自2.4.26起 深色模式自2.8.56起
