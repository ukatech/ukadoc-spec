# metainfo,URL

**カテゴリ:** descript.txt

ゴーストの情報を置いた metainfo フォルダの URL。[metainfo-standard](https://ukatech.shillest.net/metainfo-standard/) で、ゴースト側の descript.txt にも書くことを推奨されているエントリのひとつ。<br />
metainfo フォルダを持つゴーストは、アプリケーションがこのゴーストから metainfo フォルダへたどり着けるように、また[ネットワークなしで UUID を計算できるように](../../../list/propertysystem/property-system/general-property/uuid.md)、ここに URL を書いておく。<br />
UUID は URL の文字列そのものから作られる。末尾の `/` の有無を含め、URL を書き換えると UUID が変わる。

```txt
metainfo,https://raw.githubusercontent.com/Taromati2/Taromati2/master/.ukagaka/
```

[githubrepo](githubrepo.md) と同時に書いてもよい。両方あるときは `metainfo` を優先する。<br />
SSP は metainfo フォルダへのアクセスはせず、書かれた値を保持するだけである。値はプロパティシステムの [metainfo](../../../list/propertysystem/property-system/general-property/metainfo.md) で取得できる。

metainfo-standard では、metainfo フォルダ(`.ukagaka`)をネット上に置くだけでなく、ゴーストの NAR とネットワーク更新にも含めることを推奨している。ゴーストの中の `.ukagaka` は、[ファイル構成](../../../manual/directory.md)ではゴーストのフォルダの直下に置く。ここに書く URL は、ゴーストの中に `.ukagaka` を含めた場合も、ネット上のものを指す。<br />
以前の metainfo-standard にあった、`metainfo.tags` のように `metainfo.` を頭に付けて metainfo の項目を書く方法は廃止された。接頭辞のない `metainfo` は、これまでどおり metainfo フォルダの URL である。

**既定値:** 値なし

**対応:** SSP 2.9.35
