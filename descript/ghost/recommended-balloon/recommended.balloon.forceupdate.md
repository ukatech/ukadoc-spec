# recommended.balloon.forceupdate,0/1

**カテゴリ:** descript.txt - 推奨バルーン

1にすると、SSPの設定「更新実行時にバルーンやシェルの更新も同時に確認する」がOFFでも、ゴーストのネットワーク更新に連動して推奨バルーンを更新する。<br />
対象になるのは、[recommended.balloon](recommended.balloon.md)と[recommended.balloon.path](recommended.balloon.path.md)で指定した、インストール済みのバルーン。<br />
自動更新のときは、ゴースト自身に更新があった場合だけバルーンも更新する。

!!! note "注"
    バルーンとゴーストの処理が密接に結びついていて、片方だけが新しくなると正しく動かない特殊なゴーストのための指定である。普段は指定しないこと。

!!! note "注"
    SSP 2.9.52以前では、上の設定がOFFのとき、使用中のバルーンが更新の対象から外れる。

**既定値:** 0

**対応:** SSP
