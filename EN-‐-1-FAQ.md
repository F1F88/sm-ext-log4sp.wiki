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

**Error:** `"bin/libstdc++.so.6: version 'GLIBCXX_3.4.20' not found"`

- Metamod:Source Documentation [<Installing_Metamod:Source>](https://wiki.alliedmods.net/Installing_Metamod:Source#Normal_Installation) explains why

- Option 1

    ```shell
    # Reference link: https://stackoverflow.com/questions/44773296/libstdc-so-6-version-glibcxx%203-4-20-not-found
    sudo add-apt-repository ppa:ubuntu-toolchain-r/test
    sudo apt-get update
    sudo apt-get install gcc-4.9

    # If the issue is resolved, the following step is not needed
    # sudo apt-get upgrade libstdc++6
    ```

- Option 2

    ```shell
    # First, check if the operating system has the required GLIBCXX version
    strings /usr/lib/x86_64-linux-gnu/libstdc++.so.6 | grep GLIBCXX
    # Then check if the server has the required GLIBCXX version
    strings ./server/bin/libstdc++.so | grep GLIBCXX
    # If the operating system has it but the server doesn't
    # try renaming the server's ./server/bin/libstdc++.so.6 file to use the operating system's version
    mv ./server/bin/libstdc++.so ./server/bin/libstdc++.so.bk
    ```

- Option 3

    Compile the project yourself

## Loading the plugin failed

**Error:** `"[SM] Unable to load plugin "XXX.smx": Required extension "Logging for SourcePawn" file("log4sp.ext") not running"`

- Check if the `log4sp.ext.so` file has been uploaded to `"game/addons/sourcemod/extensions"`

- Check the log message, investigate the reason for the failed loading of `log4sp.ext.so`

- If you don't want the plugin to depend on this extension, you can define the macro `#define LOG4SP_NO_EXT` before `include <log4sp>`

    This will replace most natives with empty statement, and a few natives that print logs will be replaced through the sourcemod API (natives with log levels above INFO)

## Run-time exception

**exception symptom:** `The log file remains empty.`

reference: spdlog wiki [<0. FAQ - The log file remains empty>](https://github.com/gabime/spdlog/wiki/0.-FAQ#the-log-file-remains-empty)