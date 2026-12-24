# balloon,バルーン名

**カテゴリ:** descript.txt - 推奨バルーン

標準で使用するバルーン名。<br />
シェルのdescript.txtの[balloon](../../shell/descript-txt/balloon.md)にも書け、シェル側の指定のほうが優先される。切り替え先のバルーンが決まる順序は、シェル側の[balloon](../../shell/descript-txt/balloon.md)を参照。<br />
\[SSP 2.9.35\] バルーン名の代わりに、バルーンの[UUID](../../../list/propertysystem/property-system/general-property/uuid.md)も書ける。名前を変えたり、同名のバルーンがあったりしても、指すバルーンが変わらない。

**既定値:** なし（SSPでは、最後に使ったバルーン、ゴーストのinstall.txtで[同梱したバルーン](../../install/install-txt/star-.directory.md)、SSPの設定の標準バルーンの順に、見つかったものを使う）

**対応:** Materia / SSP
