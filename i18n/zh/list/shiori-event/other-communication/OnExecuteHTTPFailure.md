# OnExecuteHTTPFailure

**カテゴリ:** 其他通信事件

execute-http获取数据出错时触发。Reference与Complete相同，但以下各项有所不同。

- **Reference3**: 指定--nofile选项时为获取的数据内容，否则为保存目标文件的完整路径。只有指定`--keep-error-body`时才会包含错误响应（如4xx或5xx）的正文；未指定时，--nofile的内容为空，--file的文件内容不变。\[2.9.47\]
- **Reference4**: 失败原因或HTTP状态码（如404、500）。原因包括 timeout、fileio、readonly、artificial（中断）、parse、virusdetect、toomanyredirect、downloading、paramerror、error。另请参阅[\[失败原因\]](../network-update/caption_updateresultfailure.md)。
- **Reference6**: 收到响应时的响应头。无论是否指定--keep-error-body都会包含。

\[2.8.90\] 如果同一URL的获取已在进行中，后发出的请求不会执行，而是触发此事件（Reference4=downloading）。在此之前，标签会被静默忽略。

**対応:** SSP / Ninix
