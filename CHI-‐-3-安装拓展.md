## 下载发行版

1. 从 [Releases](https://github.com/F1F88/sm-ext-log4sp/releases) 中下载安装包（注意选择合适的版本）

    **版本说明**
    - sm1.11：适用于 sourcemod 的稳定版本-[v1.11](https://www.sourcemod.net/downloads.php?branch=stable)
    - smlatest：适用于 sourcemod 的最新开发版本-[v1.12](https://www.sourcemod.net/downloads.php?branch=dev)
    - linux：适用于所有 linux 系统

      体积较小，在较老的系统上可能会出现 [bin/libstdc++.so.6: version 'GLIBCXX_3.4.20' not found](https://github.com/F1F88/sm-ext-log4sp/wiki/CHI-%E2%80%90-1-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98#%E5%8A%A0%E8%BD%BD%E6%8B%93%E5%B1%95%E6%97%B6%E6%8A%A5%E9%94%99)
    - centos9：适用于 CentOS Stream 9 系统

      体积偏大，如果 linux 版本启动报错，且操作系统没有所需要的 GLIBCXX 依赖，则可以试试这个版本
    - ubantu2404：适用于 Ubantu 24.04

      体积偏大，如果 linux 版本启动报错，且操作系统没有所需要的 GLIBCXX 依赖，则可以试试这个版本

2. 将压缩包中的 `"addons/sourcemod/extensions/log4sp.ext.so"` 上传到 `"game/addons/sourcemod/extensions"` 文件夹内

3. 在 sp 文件里使用 `#include <log4sp>` 引入头文件，即可使用 log4sp.ext 提供的 API（natives 函数）

## 自己编译

1. 参照 [<编译构建>](https://github.com/F1F88/sm-ext-log4sp/wiki/CHI-%E2%80%90-2-%E7%BC%96%E8%AF%91%E6%9E%84%E5%BB%BA) 章节编译此项目

2. 上传 `"alliedmodders/sm-ext-log4sp/build/package/addons/sourcemod/extensions/log4sp.ext.so"` 文件到 `"game/addons/sourcemod/extensions"` 文件夹内

3. 在 sp 文件里使用 `#include <log4sp>` 引入头文件，即可使用 log4sp.ext 提供的 API（natives 函数）