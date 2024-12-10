## 安装 AMBuild 失败

**错误信息**

> error: externally-managed-environment

**解决方案**

> 参考： <解决运行pip install时错误> [链接（CSDN）](https://blog.csdn.net/2202_75762088/article/details/134625775)

```shell
# Ubantu 默认没有安装 pip
sudo apt install python3-pip
# 下行代码需要将 python3.x 修改为你的版本
sudo mv /usr/lib/python3.x/EXTERNALLY-MANAGED /usr/lib/python3.x/EXTERNALLY-MANAGED.bk
# 再次尝试安装 AMBuild
pip install ./ambuild
```

## 编译拓展失败

**错误信息**

> Unable to find a suitable CXX compiler

**解决方案**

> 参考: <解决 Cannot find appropriate C++ compiler on this system> [链接（CSDN）](https://blog.csdn.net/weixin_38939826/article/details/105174347)

```shell
sudo yum install gcc-c++ libstdc++-devel
```

**错误信息**

> gnu/stubs-32.h: No such file or directory

**解决方案**

> 参考：<编译GCC-4.8出现错误>[链接（CSDN）](https://blog.csdn.net/wang_xijue/article/details/47128423)

```shell
sudo yum install glibc-devel.i686
```

**错误信息**

> "/usr/include/c++/13/bits/atomic_base.h:35:10: fatal error: bits/c++config.h: No such file or directory"

**解决方案**

> 参考：<fatal error: bits/c++config.h>[链接（CSDN）](https://blog.csdn.net/Edidaughter/article/details/122627186)

```shell
sudo apt-get install gcc-multilib g++-multilib
```

**错误信息**

> /usr/bin/ld: cannot find -lstdc++

**解决方案**

> 可以简单的注释 `AMBuildScript` 文件中 `configure_linux` 函数的 `cxx.linkflags += ['-static-libstdc++']`

## 拓展加载失败

**错误信息**

> [SM] Unable to load extension "log4sp.ext": Could not find interface: **

**解决方案**

1. 检查 `log4sp.ext.so` 与操作系统是否匹配

2. 检查 `log4sp.ext.so` 的版本与 sourcemod 版本是否匹配

**错误信息**

> bin/libstdc++.so.6: version 'GLIBCXX_3.4.20' not found

**解决方案**

> 参考 [#6](https://github.com/F1F88/sm-ext-log4sp/issues/6)

## 插件加载失败

**错误信息**

> [SM] Unable to load plugin "**.smx": Required extension "Logging for SourcePawn" file("log4sp.ext") not running

**解决方案**

1. 检查是否已将 `log4sp.ext` 拓展文件上传到 `"game/addons/sourcemod/extensions"`

2. 检查日志信息, 查看 `log4sp.ext` 加载失败的原因并解决

## 运行时异常

**异常表现**

> 已经执行了 logger.Log(...) ，但日志文件是空的

**解决方案**

> 参考：spdlog wiki [<0. FAQ - the-log-file-remains-empty>](https://github.com/gabime/spdlog/wiki/0.-FAQ#the-log-file-remains-empty)