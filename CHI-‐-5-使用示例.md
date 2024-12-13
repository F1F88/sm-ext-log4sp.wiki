# 快速入门

开始前，请确保您已经正确安装 Log4sp 拓展，否则代码可能不生效。（参考[《3 - 安装拓展》](https://github.com/F1F88/sm-ext-log4sp/wiki/CHI-%E2%80%90-3-%E5%AE%89%E8%A3%85%E6%8B%93%E5%B1%95)）

## 一、Hello Log4sp

`log4sp.inc` 贴心的处理了 Log4sp 库全部 API，所以不必手动一个头文件一个头文件的导入，只需一行代码即可导入 Log4sp 全部头文件：

```sourcepawn
#include <log4sp>
```

接下来演示如何注册一个服务器控制台指令，并在指令被触发时，使用 Log4sp 的记录器记录一条 "Hello Log4sp!" 日志消息。

```sourcepawn
public void OnPluginStart()
{
    // 注册控制台指令，每次触发这个指令时，调用 CommandHello 函数
    RegConsoleCmd("sm_hello", CommandHello);
}

Action CommandHello(int client, int args)
{
    // 创建输出源，指定记录器将日志消息输出到服务器控制台
    Sink sinks[1];
    sinks[0] = new ServerConsoleSink();

    // 创建一个名为 "hello" 的记录器
    Logger log = new Logger("hello", sinks, 1);

    // 输出日志消息
    log.Info("hello Log4sp!");

    // 结束，释放创建的 handle
    delete log;
    delete sinks[0];

    return Plugin_Handled;
}

```

如果你不需要修改 Sink 的配置或直接使用 Sink，也可以使用 Logger methodmap 中的静态工厂方法来简化代码

```sourcepawn
Action CommandHello(int client, int args)
{
    // 创建一个名为 "hello" 的，输出到服务器控制台的记录器
    Logger log = Logger.CreateServerConsoleLogger("hello");

    // 输出日志消息
    log.Info("hello Log4sp!");

    // 结束，释放创建的 handle
    delete log;

    return Plugin_Handled;
}
```

完整代码
```sourcepawn
#include <sourcemod>
#include <log4sp>

public void OnPluginStart()
{
    // 注册控制台指令，每次触发这个指令时，调用 CommandHello 函数
    RegConsoleCmd("sm_hello", CommandHello);
}

Action CommandHello(int client, int args)
{
    // 创建一个名为 "hello" 的，输出到服务器控制台的记录器
    Logger log = Logger.CreateServerConsoleLogger("hello");

    // 输出日志消息
    log.Info("hello Log4sp!");

    // 结束，释放创建的 handle
    delete log;

    return Plugin_Handled;
}
```

## 二、日志过滤

Log4sp 定义了 7 个不同的日志级别，从低往高的日志级别依次为：trace、debug、info、warn、error、fatal、off

Logger 默认的日志级别为 LogLevel_Info，这意味着默认情况下，所有 trace 和 debug 级别的日志消息不会被输出。

你可以使用 Logger.SetLevel 或 Sink.SetLevel 修改日志级别。

例如 `Logger.SetLevel(LogLevel_Off)`，将禁用所有的日志输出。

## 三、日志模板

不仅限于根据格式字符串对参数进行格式化，Log4sp 还能够在格式化后的日志消息基础上附加额外的信息，例如记录日志的时间、负责记录日志的记录器的名称、日志消息的级别等。

Logger 默认的日志模板为: "[%Y-%m-%d %H:%M:%S.%e] [%n] [%l] [%s:%#] %v"

这意味着默认情况下，所有日志消息输出前都会附加以下信息：时间、记录器名称、日志级别、源代码文件名和行号（如果有）。

你可以使用 Logger.SetPattern 或者 Sink.SetPattern 修改日志模板。

完整的模板文档参考： [spdlog wiki](https://github.com/gabime/spdlog/wiki/3.-Custom-formatting#pattern-flags)

## 四、刷新级别

通常，日志消息通常不会立即写入输出源，而是在底层代码[认为合适时](https://github.com/gabime/spdlog/wiki/7.-Flush-policy)才将日志消息刷新到输出源，从而保证良好的性能。所以你可能会遇到使用 Logger.Log 记录一条日志到某个文件后，再打开文件可能什么都日志消息都没有。

Logger.FlushOn 允许你指定一个日志级别，当日志消息的级别大于等于指定的级别时，将直接刷新到输出源。

例如 `Logger.FlushOn(LogLevel_Trace)` 将使所有日志消息立即刷新到输出源。

## 五、日志回溯

日志回溯功能能够将 trace 和 debug 级别的日志消息存储在一个环形缓冲区中，以在需要的时候输出这些日志消息。

回溯缓冲区可存储的日志条数需要在启用日志回溯时指定，例如 `Logger.EnableBacktrace(32)` 将启用回溯功能，并且存储 32 条 trace 和 debug 级别的日志消息。你可以使用 `Logger.DumpBacktrace()` 来输出已缓存的日志消息。

## 六、异步记录器

异步记录器（Logger）能够将记录日志操作交给后台线程处理，以避免阻塞主线程。

后台线程通过一个任务队列存储待处理日志消息，当队列已满时，有三种不同的处理策略：

1. block（默认）：阻塞主线程，直到队列空出新的位置

2. OverrunOldest：丢弃队列中加入时间最早的消息

3. DiscardNew：丢弃队列中加入时间最晚的消息

但这比同步 Logger 要慢，因为需要保证多线程并发安全（加锁）。推荐使用同步 Logger 因为没有并发安全问题可以直接组合单线程版 Sink 使用，代码更简洁可靠，当然性能也是最快的。在基准测试中，每秒能够写入两百多万条日志消息，即使按 100 tick 计算，每 tick 能写入两万多条的日志消息。我相信在 SourceMod 99.99% 的场景中不会出现这么大的日志写入量，如果有，你也许应该先考虑是不是架构设计有问题。

## 七、参数格式化

`Logger.Log()` 不支持格式化参数，对于参数格式化，需要使用 `Logger.LogAmxTpl()` 或 `Logger.LogEx()` 替代

二者的区别是：

- `Logger.LogAmxTpl()`：在内部调用了 SourceMod 的 Format 接口，最大格式化字符串的长度限制为 2048 字符，还有一个[缓冲区可能溢满的 BUG](https://github.com/alliedmodders/sourcemod/issues/2221)

- `Logger.LogEx()`：在内部重写了 SourceMod 的 Format 接口，最大格式化字符串长度不受限制，并且修复了缓冲区可能溢满的 BUG

相同之处是：

- 使用方法相同：你可以参照 [Format 文档](https://wiki.alliedmods.net/Format_Class_Functions_(SourceMod_Scripting)) 来使用 `Logger.LogEx()`

- 性能几乎相同：`Logger.LogEx()` 重写 Format 接口时也进行了大量的优化，所以在性能上不仅不逊色于 `Logger.LogAmxTpl()`，甚至有时还能还有极小幅度的领先

## 八、多输出源

推荐的做法

```sourcepawn
Logger log;

void CreateMultiSinkLogger()
{
    Sink sinks[2];
    sinks[0] = new ServerConsoleSink();
    sinks[1] = new BaseFileSink("log_file.log");

    log = new Logger("multi-sink-logger", sinks, 2);

    // 当你不再需要对 Sink 操作或修改配置时，可以直接释放它
    // 这是为了释放 handle，不会影响已经引用它的 logger
    delete sinks[0];
    delete sinks[1];
}
```

## 九、控制台指令



## 示例 1

```sourcepawn
#include <sourcemod>
#include <sdktools>
#include <log4sp>

Logger myLogger;

public void OnPluginStart()
{
    // 默认日志级别: LogLevel_Info
    // 默认日志模板: [%Y-%m-%d %H:%M%S.e] [%n] [%l] %v
    myLogger = Logger.CreateServerConsoleLogger("logger-example-1");

    RegConsoleCmd("sm_log4sp_example1", CommandCallback);

    // Debug 小于默认日志级别 Info, 所以这行代码不会输出日志消息
    myLogger.Debug("===== 示例 1 代码初始化成功! =====");
}

/**
 * 获取玩家瞄准的实体信息
 */
Action CommandCallback(int client, int args)
{
    if (client <= 0 || client > MaxClients || !IsClientInGame(client))
    {
        // [2024-08-01 12:34:56.789] [logger-example-1] [info] 指令只能在游戏中使用
        myLogger.Info("指令只能在游戏中使用");
        return Plugin_Handled;
    }

    int entity = GetClientAimTarget(client, false);
    if (entity == -2)
    {
        // [2024-08-01 12:34:56.789] [logger-example-1] [fatal] 当前游戏不支持 GetClientAimTarget() 函数
        myLogger.Fatal("当前游戏不支持 GetClientAimTarget() 函数");
        return Plugin_Handled;
    }

    if (entity == -1)
    {
        // [2024-08-01 12:34:56.789] [logger-example-1] [warn] 玩家 (1) 没有瞄准实体
        myLogger.Warn("玩家 (%d) 没有瞄准实体", client);
        return Plugin_Handled;
    }

    if (!IsValidEntity(entity))
    {
        // [2024-08-01 12:34:56.789] [logger-example-1] [error] 实体 (444) 是无效的
        myLogger.ErrorAmxTpl("实体 (%d) 是无效的", entity);
        return Plugin_Handled;
    }

    char classname[64];
    GetEntityClassname(entity, classname, sizeof(classname));

    // [2024-08-01 12:34:56.789] [logger-example-1] [info] 玩家 (1) 瞄准了一个 (403 - prop_door_breakable) 实体
    myLogger.InfoAmxTpl("玩家 (%d) 瞄准了 1 个 (%d - %s) 实体", client, entity, classname);

    return Plugin_Handled;
}
```

## 示例 2

```sourcepawn
#include <sourcemod>
#include <log4sp>

Logger myLogger;

public void OnPluginStart()
{
    // 创建一个 单线程的, 名为 "myLogger" 的 Logger 对象
    myLogger = Logger.CreateServerConsoleLogger("logger-example-2");

    // 配置 myLogger 的输出级别. 默认级别: LogLevel_Info
    myLogger.SetLevel(LogLevel_Debug);

    // 配置日志格式. 默认格式: [2014-10-31 23:46:59.678] [my_loggername] [info] Some message
    myLogger.SetPattern("[Date: %Y/%m/%d %H:%M:%S] [Name: %n] [LogLevel: %l] [message: %v]");

    /**
     * 每个手动创建的 sink 都会注册到拓展内部的 sink register, 即引用数至少为 1
     */
    // 创建一个 Sink 对象, 用于输出到玩家控制台
    ClientConsoleSinkST mySink = new ClientConsoleSinkST();

    // 修改 mySink 的级别. 默认为 LogLevel_Trace
    mySink.SetLevel(LogLevel_Info);

    // 修改 mySink 过滤器. 默认输出给所有在游戏内的玩家
    mySink.SetFilter(FilterAlivePlater);

    // 添加 mySink 到 myLogger 的 Sink 列表里
    myLogger.AddSink(mySink);

    /**
     * 现在 myLogger 有 2 个 Sink
     * 1 个是 "Logger.CreateServerConsoleLogger()" 时, 添加的 ServerConsoleSink
     * 1 个是 "myLogger.AddSink()" 时, 添加的 ClientConsoleSink
     *
     * 现在 mySink 的引用数为 2
     * 1 个是 "new ClientConsoleSinkST()" 时, 注册到 SinkRegister 的引用
     * 1 个是 "myLogger.AddSink()" 时, myLogger 对 mySink 的引用
     */

    // 如果后续不需要 mySink 修改, 可以直接 '删除' 它
    delete mySink;

    /**
     * 这不会导致 INVALID_HANDLE, 因为 myLogger 还引用着 ClientConsoleSink
     *
     * "delete mySink;" 实际上做的只是从拓展内部的 SinkRegister 里删除对 mySink 的引用
     * 所以 mySink 对象的引用数将 -1
     * 但只有引用数减少至 0 时，mySink 对象才会真正的被 '删除'
     *
     * 在本示例中即为   "delete mySink;"    +   "myLogger.DropSink(mySink);"
     * 也可以是         "delete mySink;"    +   "delete myLogger;"
     */

    RegConsoleCmd("sm_log4sp_example2", CommandCallback);

    myLogger.Info("===== 示例 2 代码初始化成功! =====");
}

/**
 * ClientConsoleSink 的过滤器
 * 用于过滤掉死亡的玩家, 我们只输出日志信息给活着的玩家
 *
 * 只有 (IsClientInGame(client) && !IsFakeClient(client)) == true 时, 拓展才会调用 filter
 * 所以不必在 filter 内重复 IsClientInGame(client) 或 IsFakeClient(client)
 */
Action FilterAlivePlater(int client)
{
    return IsPlayerAlive(client) ? Plugin_Continue : Plugin_Handled;
}

Action CommandCallback(int client, int args)
{
    static int count = 0;
    ++count;

    /**
     * 由于 "mySink.SetLevel(LogLevel_Info);" 修改了级别
     * 所以这条消息只会输出到 server console, 不会输出到 client console
     */
    myLogger.DebugAmxTpl("指令 'sm_log4sp_example2' 调用了 (%d) 次", count);

    /**
     * 由于 "myLogger.SetLevel(LogLevel_Debug);" 修改后的日志级别大于 LogLevel_Trace
     * 所以这条消息不会输出到任何地方
     */
    myLogger.TraceAmxTpl("CommandCallback 参数： client (%d), args (%d)", client, args);

    if (args >= 2)
    {
        LogLevel lvl = view_as<LogLevel>(GetCmdArgInt(1));
        char buffer[256];
        GetCmdArg(2, buffer, sizeof(buffer));

        switch (lvl)
        {
            case LogLevel_Trace: myLogger.TraceAmxTpl("[%d] %s", count, buffer);
            case LogLevel_Debug: myLogger.DebugAmxTpl("[%d] %s", count, buffer);
            case LogLevel_Info:  myLogger.InfoAmxTpl("[%d] %s", count, buffer);
            case LogLevel_Warn:  myLogger.WarnAmxTpl("[%d] %s", count, buffer);
            case LogLevel_Error: myLogger.ErrorAmxTpl("[%d] %s", count, buffer);
            case LogLevel_Fatal: myLogger.FatalAmxTpl("[%d] %s", count, buffer);
            case LogLevel_Off:   myLogger.LogAmxTpl(LogLevel_Off, "[%d] %s", count, buffer);
            default:             myLogger.WarnAmxTpl("[%d] The level (%d) cannot be resolved.", count, lvl);
        }
    }
    return Plugin_Handled;
}
```

## 更多示例

https://github.com/F1F88/sm-ext-log4sp/tree/main/sourcemod/scripting
