# AMBuild 

## 安装失败

**问题一**

> error: externally-managed-environment

**方案**

> 参考： <解决运行pip install时错误> [链接（CSDN）](https://blog.csdn.net/2202_75762088/article/details/134625775)

```shell
# Ubantu 默认没有安装 pip
sudo apt install python3-pip
# 下行代码需要将 python3.x 修改为你的版本
sudo mv /usr/lib/python3.x/EXTERNALLY-MANAGED /usr/lib/python3.x/EXTERNALLY-MANAGED.bk
# 再次尝试安装 AMBuild
pip install ./ambuild
```

# Log4sp 拓展

## 编译失败

**问题一**

> Unable to find a suitable CXX compiler

**方案**

> 参考: <解决 Cannot find appropriate C++ compiler on this system> [链接（CSDN）](https://blog.csdn.net/weixin_38939826/article/details/105174347)

```shell
sudo yum install gcc-c++ libstdc++-devel
```

**问题二**

> gnu/stubs-32.h: No such file or directory

**方案**

> 参考：<编译GCC-4.8出现错误>[链接（CSDN）](https://blog.csdn.net/wang_xijue/article/details/47128423)

```shell
sudo yum install glibc-devel.i686
```

**问题三**

> "/usr/include/c++/13/bits/atomic_base.h:35:10: fatal error: bits/c++config.h: No such file or directory"

**方案**

> 参考：<fatal error: bits/c++config.h>[链接（CSDN）](https://blog.csdn.net/Edidaughter/article/details/122627186)

```shell
sudo apt-get install gcc-multilib g++-multilib
```

**问题四**

> /usr/bin/ld: cannot find -lstdc++

**方案**

> 可以简单的注释 `AMBuildScript` 文件中 `configure_linux` 函数的 `cxx.linkflags += ['-static-libstdc++']`

## 加载失败

**问题一**

> [SM] Unable to load extension "log4sp.ext": Could not find interface: **

**方案**

1. 检查 `log4sp.ext.so` 与操作系统是否匹配

2. 检查 `log4sp.ext.so` 的版本与 sourcemod 版本是否匹配

**问题二**

> bin/libstdc++.so.6: version 'GLIBCXX_3.4.20' not found

**方案**

> 参考 [#6](https://github.com/F1F88/sm-ext-log4sp/issues/6)

# Log4sp 插件

## 编译失败

**问题一**

> error 139: could not find type "Logger"

**方案**

- 检查是否在代码里使用 `#include <log4sp>` 引入了头文件

- 检查编译环境中是否存在 Log4sp 库提供的头文件

- 检查头文件版本是否已经过时

## 加载失败

**问题一**

> [SM] Unable to load plugin "**.smx": Required extension "Logging for SourcePawn" file("log4sp.ext") not running

**方案**

1. 检查是否已将 `log4sp.ext` 拓展文件上传到 `"game/addons/sourcemod/extensions"`

2. 检查日志信息, 查看 `log4sp.ext` 加载失败的原因并解决

## 运行时异常

**异常表现**

> 已经执行了 logger.Log(...) ，但日志文件是空的

**方案**

> 参考：spdlog wiki [<0. FAQ - the-log-file-remains-empty>](https://github.com/gabime/spdlog/wiki/0.-FAQ#the-log-file-remains-empty)