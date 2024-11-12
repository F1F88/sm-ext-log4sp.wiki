## Install the AMBuild failed

**Error:** `"error: externally-managed-environment"`

reference: CSDN Blog [<解决运行pip install时提示错误：error: externally-managed-environment>](https://blog.csdn.net/2202_75762088/article/details/134625775)

```shell
# Ubantu does not have pip installed by default
sudo apt install python3-pip
# The downlink code needs to change python3.x to your version
sudo mv /usr/lib/python3.x/EXTERNALLY-MANAGED /usr/lib/python3.x/EXTERNALLY-MANAGED.bk
# Try installing AMBuild again
pip install ./ambuild
```

## Build the extension failed

**Error:** `"Unable to find a suitable CXX compiler"`

reference: CSDN Blog [<安装Cmake时如何解决 Cannot find appropriate C++ compiler on this system>](https://blog.csdn.net/weixin_38939826/article/details/105174347)

```shell
sudo yum install gcc-c++ libstdc++-devel
```

**Error:** `"gnu/stubs-32.h: No such file or directory"`

reference: CSDN Blog [<编译GCC-4.8出现的错误 —— Linux gnu/stubs-32.h: No such file or directory>](https://blog.csdn.net/wang_xijue/article/details/47128423)

```shell
sudo yum install glibc-devel.i686
```

**Error:** `"/usr/include/c++/13/bits/atomic_base.h:35:10: fatal error: bits/c++config.h: No such file or directory"`

reference: CSDN Blog [</usr/include/c++/7/cstdlib:41:10: fatal error: bits/c++config.h: 没有那个文件或目录>](https://blog.csdn.net/Edidaughter/article/details/122627186)

```shell
sudo apt-get install gcc-multilib g++-multilib
```

## Loading the extension failed

**Error:** `"[SM] Unable to load extension "log4sp.ext": Could not find interface: XXX"`

- Check if the `log4sp.ext.so` matches the operating system
- Check if the version of `log4sp.ext.so` matches the version of the sourcemod version

## Loading the plugin failed

**Error:** `"[SM] Unable to load plugin "XXX.smx": Required extension "Logging for SourcePawn" file("log4sp.ext") not running"`

- Check if the `log4sp.ext.so` file has been uploaded to `"game/addons/sourcemod/extensions"`

- Check the log message, investigate the reason for the failed loading of `log4sp.ext.so`

- If you don't want the plugin to depend on this extension, you can define the macro `#define LOG4SP_NO_EXT` before `include <log4sp>`

    This will replace most natives with empty statement, and a few natives that print logs will be replaced through the sourcemod API (natives with log levels above INFO)

## Run-time exception

**exception symptom:** `The log file remains empty.`

reference: spdlog wiki [<0. FAQ - The log file remains empty>](https://github.com/gabime/spdlog/wiki/0.-FAQ#the-log-file-remains-empty)