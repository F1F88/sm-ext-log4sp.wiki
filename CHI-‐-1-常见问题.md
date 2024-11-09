## 安装 AMBuild 时报错

**错误信息：**`"error: externally-managed-environment"`

参考：CSDN Blog [<解决运行pip install时提示错误：error: externally-managed-environment>](https://blog.csdn.net/2202_75762088/article/details/134625775)

```shell
# Ubantu 默认没有安装 pip
sudo apt install python3-pip
# 下行代码需要将 python3.x 修改为你的版本
sudo mv /usr/lib/python3.x/EXTERNALLY-MANAGED /usr/lib/python3.x/EXTERNALLY-MANAGED.bk
# 再次尝试安装 AMBuild
pip install ./ambuild
```

## 编译拓展时报错

**错误信息：**`"Unable to find a suitable CXX compiler"`

参考: CSDN Blog [<安装Cmake时如何解决 Cannot find appropriate C++ compiler on this system>](https://blog.csdn.net/weixin_38939826/article/details/105174347)

```shell
sudo yum install gcc-c++ libstdc++-devel
```

**错误信息：**`"gnu/stubs-32.h: No such file or directory"`

参考：CSDN Blog [<编译GCC-4.8出现的错误 —— Linux gnu/stubs-32.h: No such file or directory>](https://blog.csdn.net/wang_xijue/article/details/47128423)

```shell
sudo yum install glibc-devel.i686
```

**错误信息：**`"/usr/include/c++/13/bits/atomic_base.h:35:10: fatal error: bits/c++config.h: No such file or directory"`

参考: CSDN Blog [</usr/include/c++/7/cstdlib:41:10: fatal error: bits/c++config.h: 没有那个文件或目录>](https://blog.csdn.net/Edidaughter/article/details/122627186)

```shell
sudo apt-get install gcc-multilib g++-multilib
```

## 加载拓展时报错

**错误信息：**`"[SM] Unable to load extension "log4sp.ext": Could not find interface: XXX"`

- 检查 `log4sp.ext.so` 与操作系统是否匹配
- 检查 `log4sp.ext.so` 的版本与 sourcemod 版本是否匹配

**错误信息：**`"bin/libstdc++.so.6: version 'GLIBCXX_3.4.20' not found"`

产生原因：Metamod:Source Documentation [<Installing_Metamod:Source>](https://wiki.alliedmods.net/Installing_Metamod:Source#Normal_Installation) 

- 方案一

    ```shell
    # 查看服务器是否有需要的 GLIBCXX 版本
    strings ./server/bin/libstdc++.so | grep GLIBCXX
    # 查看操作系统是否有需要的 GLIBCXX 版本
    strings /usr/lib/x86_64-linux-gnu/libstdc++.so.6 | grep GLIBCXX
    # 如果操作系统有所需版本，可以直接删除服务器的 "./server/bin/libstdc++.so.6" 文件，从而使用操作系统的版本
    mv ./server/bin/libstdc++.so ./server/bin/libstdc++.so.bk
    # 如果操作系统也没有所需版本，则需参考其他方案
    ```

- 方案二

    ```shell
    # 参考链接：https://stackoverflow.com/questions/44773296/libstdc-so-6-version-glibcxx%203-4-20-not-found
    sudo apt-get update
    sudo apt-get install gcc-4.9

    # 如果问题解决，则不需要下面这一步
    # sudo apt-get upgrade libstdc++6
    ```

- 方案三

    自己编译这个项目

## 加载插件时报错

**错误信息：**`"[SM] Unable to load plugin "XXX.smx": Required extension "Logging for SourcePawn" file("log4sp.ext") not running"`

- 检查是否已将 `log4sp.ext.so` 文件上传到 `"game/addons/sourcemod/extensions"`

- 检查日志信息, 查看 `log4sp.ext.so` 加载失败的原因并解决

- 如果你不希望插件依赖于此拓展，可以在 `include <log4sp>` 前定义宏 `#define LOG4SP_NO_EXT`

    这将把大部分 natives 替换为空，少部分打印日志的 natives 通过 sourcemod API 替代（日志级别在 INFO 以上的 natives）

## 运行时异常

**异常表现：**`日志文件一直是空的`

参考：spdlog wiki [<0. FAQ - the-log-file-remains-empty>](https://github.com/gabime/spdlog/wiki/0.-FAQ#the-log-file-remains-empty)