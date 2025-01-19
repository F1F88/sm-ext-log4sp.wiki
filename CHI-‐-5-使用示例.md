开始前，请确保您已经参考 [**《安装拓展》**](https://github.com/F1F88/sm-ext-log4sp/wiki/CHI-%E2%80%90-3-%E5%AE%89%E8%A3%85%E6%8B%93%E5%B1%95) 章节正确安装了 log4sp 拓展，否则代码可能不生效。


## 一、快速入门

首先通过一个简单的 **Hello Log4sp** 案例来快速入门。

案例代码的目标是注册一个指令，触发指令时，记录 **"Hello Log4sp!"** 日志消息。

第一步，从导入头文件开始，log4sp 的 **`methodmap`** 分散在不同的 [头文件](https://github.com/F1F88/sm-ext-log4sp/tree/main/sourcemod/scripting/include) 里，这么做的目的是为了提高代码的可维护性，但也增加了导入头文件的复杂度。而 **`<log4sp.inc>`** 已经处理了所有头文件，所以只需下面这一行代码即可：

```sourcepawn
#include <log4sp>
```

第二步，在插件加载时注册一个控制台指令 **"sm_hello"** ：

```sourcepawn
public void OnPluginStart()
{
    RegConsoleCmd("sm_hello", CommandHello);    // 注册控制台指令
}
```

第三步，在指令回调里创建 **记录器（logger）** 和 **输出源（sink）**，并使用记录器记录一条 "Hello Log4sp!" 日志消息：

```sourcepawn
Action CommandHello(int client, int args)
{
    // 创建一个输出到 hello.log 日志文件的记录器
    char path[PLATFORM_MAX_PATH];
    BuildPath(Path_SM, path, sizeof(path), "logs/hello.log");

    Logger logger = BaseFileSink.CreateLogger("hello", path);

    // 添加一个控制台输出源以便更好的观察
    Sink sink = new ServerConsoleSink();
    logger.AddSink(sink);

    logger.Info("Hello Log4sp!");   // 输出日志消息

    delete sink;                    // 结束，清理 Handle
    delete logger;                  // 结束，清理 Handle
    return Plugin_Handled;
}
```

如果不需要直接使用或修改 sink 的属性，可以使用 `Logger.AddSinkEx` 静态方法来简化添加 `Sink` 的代码：

```sourcepawn
Action CommandHello(int client, int args)
{
    // 创建一个输出到 hello.log 日志文件的记录器
    char path[PLATFORM_MAX_PATH];
    BuildPath(Path_SM, path, sizeof(path), "logs/hello.log");

    Logger logger = BaseFileSink.CreateLogger("hello", path);

    // 添加一个控制台输出源以便更好的观察
    Sink sink = new ServerConsoleSink();
    logger.AddSinkEx(sink);         // 在添加完成后会自动释放 sink Handle

    logger.Info("Hello Log4sp!");   // 输出日志消息

    delete logger;                  // 结束，清理 Handle
    return Plugin_Handled;
}
```

完整代码如下：

```sourcepawn
#include <sourcemod>
#include <log4sp>

public void OnPluginStart()
{
    RegConsoleCmd("sm_hello", CommandHello); // 注册控制台指令
}

Action CommandHello(int client, int args)
{
    // 创建一个输出到 hello.log 日志文件的记录器
    char path[PLATFORM_MAX_PATH];
    BuildPath(Path_SM, path, sizeof(path), "logs/hello.log");

    Logger logger = BaseFileSink.CreateLogger("hello", path);

    // 添加一个控制台输出源以便更好的观察
    Sink sink = new ServerConsoleSink();
    logger.AddSinkEx(sink);         // 在添加完成后会自动释放 sink Handle

    logger.Info("Hello Log4sp!");   // 输出日志消息

    delete logger;                  // 结束，清理 Handle
    return Plugin_Handled;
}
```




## 二、实战代码

- sm-ext-log4sp

  - example1：https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/log4sp-example1.sp

  - example2：https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/log4sp-example2.sp

  - test case1：https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/log4sp-test.sp

  - test case2：https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/log4sp-test2.sp

  - benchmark：https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/benchmark-log4sp-ext.sp

- Library NMRiH Player
  - nmrih_player：https://github.com/F1F88/sm-nmrih-player

- Library NMRiH Game Rules
  - nmrih_gamerules: https://github.com/F1F88/sm-nmrih-gamerules