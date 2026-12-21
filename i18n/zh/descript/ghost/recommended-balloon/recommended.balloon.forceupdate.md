# recommended.balloon.forceupdate,0/1

**カテゴリ:** descript.txt - 推荐 balloon

设为1时，即使SSP的“执行更新时同时检查balloon和shell的更新”设置为OFF，也会随ghost的network update更新推荐balloon。<br />
更新对象是由[recommended.balloon](recommended.balloon.md)和[recommended.balloon.path](recommended.balloon.path.md)指定的已安装balloon。<br />
自动更新时，仅在ghost自身有更新时才更新balloon。

!!! note "注"
    此设置适用于处理逻辑与balloon紧密关联、仅更新其中一方就无法正常运行的特殊ghost。通常不应指定。

!!! note "注"
    在SSP 2.9.52及以前的版本中，当上述设置为OFF时，正在使用的balloon会被排除在更新对象之外。

**既定値:** 0

**対応:** SSP
