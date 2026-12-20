# 网络失败原因

- **timeout**: 超时。
- **too slow**: *SSP中会显示为timeout，因此不会出现*。网络连接非常慢。
- **md5 miss**: MD5不匹配。
- **artificial**: 用户操作中断了更新。
- **404 等**: 因该状态码而失败。
- **fileio**: ※仅SSP。因空间不足，无法写入更新目标。
- **readonly**: ※仅SSP。因只读标志，无法写入更新目标。当文件或文件夹设置了只读标志时发生。
- **virusdetect**: ※仅SSP。数据中可能检测到病毒。 \[2.5.15\]
- **toomanyredirect**: ※仅SSP。因重定向次数过多而中止处理。 \[2.5.15\]
- **executing**: ※仅SSP。更新已在执行中，阻止了重复启动。 \[2.5.26\]
- **parse**: ※仅SSP。获取成功，但内容解析失败。发生于rss-get/rss-post、ical-get/ical-post。在rdap-get中，读取用于选择查询目标的bootstrap失败时发生。 \[2.9.53\]
- **downloading**: ※仅SSP。同一URL的获取已在进行中，阻止了重复获取。发生于execute-http/rss/ical。 \[2.8.90\] 在whois-get/rdap-get中，对同一查询的请求已在进行中时发生。 \[2.9.53\]
- **paramerror**: ※仅SSP。由于更新执行标签的设置错误，无法执行更新。 \[2.5.26\] 在whois-get/rdap-get中，查询或`--server=`的指定不正确时发生（未发出查询）。 \[2.9.53\]
- **noserver**: ※仅SSP。在rdap-get中，IANA的bootstrap未列出接受该查询的RDAP服务器。 \[2.9.53\]
