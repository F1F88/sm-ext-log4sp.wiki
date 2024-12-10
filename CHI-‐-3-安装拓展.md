## 下载发行版

1. 从 [Releases](https://github.com/F1F88/sm-ext-log4sp/releases) 中下载安装包

    注意选择操作系统以及 SourceMod 与使用环境匹配的版本

2. 将压缩包中的 `"addons/sourcemod/extensions/log4sp.ext.so"` 上传到 `"game/addons/sourcemod/extensions"` 文件夹内

3. 在 SourcePawn 代码里通过 `#include <log4sp>` 引入头文件，即可使用 log4sp.ext 提供的 API（natives 函数）

## 自行编译

1. 参照 [<编译构建>](https://github.com/F1F88/sm-ext-log4sp/wiki/CHI-%E2%80%90-2-%E7%BC%96%E8%AF%91%E6%9E%84%E5%BB%BA) 章节编译此项目

2. 上传 `"alliedmodders/sm-ext-log4sp/build/package/addons/sourcemod/extensions/log4sp.ext.so"` 文件到 `"game/addons/sourcemod/extensions"` 文件夹内

3. 在 SourcePawn 代码里通过 `#include <log4sp>` 引入头文件，即可使用 log4sp.ext 提供的 API（natives 函数）