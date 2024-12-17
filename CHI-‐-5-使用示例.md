开始前，请确保您已经参考[安装拓展](https://github.com/F1F88/sm-ext-log4sp/wiki/CHI-%E2%80%90-3-%E5%AE%89%E8%A3%85%E6%8B%93%E5%B1%95)正确安装了 log4sp 拓展，否则代码可能不生效。

## 一、快速入门

首先通过一个简单的 `Hello Log4sp` 示例来快速入门。示例的目标是注册一个控制台指令，每当指令触发时，记录 "Hello Log4sp!" 日志消息。

接下来从导入头文件开始。为了提高代码的可维护性，log4sp methodmap 分散在不同的[头文件](https://github.com/F1F88/sm-ext-log4sp/tree/main/sourcemod/scripting/include)里，这本需要一个一个手动导入，步骤繁琐且重复，所以 [log4sp.inc](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp.inc) 贴心的处理了 log4sp 全部头文件，只需下面这一行代码导入即可：

```sourcepawn
#include <log4sp>
```

```sourcepawn
public void OnPluginStart()
{
    RegConsoleCmd("sm_hello", CommandHello);    // 注册控制台指令
}

Action CommandHello(int client, int args)
{
    Sink sinks[1];
    sinks[0] = new ServerConsoleSink();         // 创建输出源，指定记录器将日志消息输出到服务器控制台
    
    Logger log = new Logger("hello", sinks, 1); // 创建一个名为 "hello" 的记录器

    log.Info("Hello Log4sp!");                  // 输出日志消息
    
    delete sinks[0];    // 结束，清理 Handle
    delete log;         // 结束，清理 Handle
    return Plugin_Handled;
}

```

如果不需要直接使用 Sink 或者修改 Sink 的属性，更简单的方法是使用 Logger methodmap 的静态工厂方法来创建 Logger

```sourcepawn
Action CommandHello(int client, int args)
{
    Logger log = Logger.CreateServerConsoleLogger("hello"); // 创建一个名为 "hello" 的，输出到服务器控制台的记录器

    log.Info("hello Log4sp!");  // 输出日志消息

    delete log;                 // 结束，清理 Handle
    return Plugin_Handled;
}
```

完整代码如下

```sourcepawn
#include <sourcemod>
#include <log4sp>

public void OnPluginStart()
{
    RegConsoleCmd("sm_hello", CommandHello); // 注册控制台指令
}

Action CommandHello(int client, int args)
{
    Logger log = Logger.CreateServerConsoleLogger("hello"); // 创建一个名为 "hello" 的，输出到服务器控制台的记录器

    log.Info("hello Log4sp!");  // 输出日志消息

    delete log;                 // 结束，释放创建的 handle
    return Plugin_Handled;
}
```

## 二、日志过滤

Log4sp 定义了 7 个不同的日志级别，从低往高的日志级别依次为：trace、debug、info、warn、error、fatal、off

记录日志消息时，先比较目标日志的级别与 Logger 设定的级别，如果目标级别低于设定级别，这条日志消息就不会传递给 Sink；

日志消息传递到 Sink 后，再比较目标日志的级别与 Sink 设定的级别，如果目标级别低于设定级别，该 Sink 就不会输出这条日志。

Logger 可以通过 [Logger.SetLevel](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L142) 修改日志级别，默认为 `LogLevel_Info`；即默认情况下，Logger 不会输出 trace 和 debug 级别的日志消息；

Sink 可以通过 [Sink.SetLevel](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/sinks/sink.inc#L29) 修改日志级别，默认为 `LogLevel_Trace`；即默认情况下，Sink 会输出所有日志消息。

## 三、日志模板

日志模板是用来定义日志格式的一种机制，允许自定义日志的输出样式，附加其他信息（如记录日志的时间、记录器的名称、日志的级别等）。

Logger 可以通过 [Logger.SetPattern](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L153) 修改日志模板；

Sink 可以通过 [Sink.SetPattern](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L39) 修改日志模板。

默认日志模板：

> [%Y-%m-%d %H:%M:%S.%e] [%n] [%l] [%s:%#] %v

> [2024-08-01 12:34:56:789] [log4sp] [info] [example.sp:123] message

其中源代码位置 _"[%s:%#]"_ 只有在使用 [Logger.LogSrc](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L179) 和 [Logger.LogLoc](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L192) 时才有效。前者输出调用 Logger.LogSrc 的位置，后者根据传入参数输出自定义位置。

日志模板占位符详解： [spdlog wiki](https://github.com/gabime/spdlog/wiki/3.-Custom-formatting#pattern-flags)

## 四、刷新级别

通常，日志消息通常不会立即写入输出源，而是在底层代码[认为合适时](https://github.com/gabime/spdlog/wiki/7.-Flush-policy)才将日志消息刷新到输出源，从而保证良好的性能。

可以通过 [Logger.Flush](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L248) 手动刷新，也可以使用[Logger.FlushOn](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L262) 修改触发自动刷新的最低日志级别，默认为 `LogLevel_Off`。

## 五、日志回溯

此功能使用一个环形缓冲区存储 trace 和 debug 级别的日志消息，以在需要的时候使用 [Logger.DumpBacktrace](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L286) 输出储存的日志消息。

## 六、异步记录器

异步记录器（Async Logger）将记录日志操作移交给后台线程处理，目的是避免阻塞主线程。移交的数据存储在一个任务队列中，由后台线程负责逐个处理。

当任务队列被填满，无法继续添加新的任务数据时，根据溢出策略（创建异步记录器时指定）有以下三种不同的处理方案：

1. block（默认）：阻塞主线程，直到任务队列有新的位置

2. OverrunOldest：丢弃队列中加入时间最早的消息

3. DiscardNew：丢弃队列中加入时间最晚的消息

> 主线程和后台线程是不同的线程，而多线程需要处理并发安全问题，线程池和任务队列等模块都增加了额外的步骤，所以在[基准测试](https://github.com/F1F88/sm-ext-log4sp/blob/main/readme-chi.md#%E6%80%A7%E8%83%BD%E6%B5%8B%E8%AF%95)的结果里，异步记录器大部分情况下比同步记录器慢一点。
>
> 推荐直接使用同步 Logger 即可，代码简洁可靠，性能高效稳定（根据基准测试，每秒能够写入 200 万条日志），足以满足绝大部分的需求。

## 七、参数格式化

以 `Logger.Log` 为例，同一种记录日志函数共有三个重载方法（SourcePawn 不支持重载，实际上是不同的函数名）。

- [Logger.Log](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L169)

    - 不支持格式化参数
    - 日志消息长度不受限制
    - 速度非常快（因为不需要格式化参数）

- [Logger.LogEx](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L170)

    - 支持格式化参数
    - 日志消息长度不受限制
    - 速度较快，但比 `Logger.Log` 慢一点
    - 使用方法与 [Format](https://wiki.alliedmods.net/Format_Class_Functions_(SourceMod_Scripting)) 一致
    - 在内部[重新实现](https://github.com/F1F88/sm-ext-log4sp/blob/main/src/log4sp/utils.h#L55) SourceMod 的 Format 接口
    - 修复了[溢出宽度的 BUG](https://github.com/alliedmodders/sourcemod/issues/2221)

- [Logger.LogAmxTpl](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L171)

    - 支持格式化参数
    - 日志消息最大长度为 2048 字符
    - 速度较快，但比 `Logger.LogEx` 慢一点（基本可以算作误差）
    - 使用方法与 [Format](https://wiki.alliedmods.net/Format_Class_Functions_(SourceMod_Scripting)) 一致
    - 在内部直接调用 SourceMod 的 Format 接口
    - 存在[溢出宽度的 BUG](https://github.com/alliedmodders/sourcemod/issues/2221)

## 八、多输出源

Logger 和 Sink 是一对多的关系，每个 Logger 可以关联多个 Sink，记录日志时 Logger 将遍历关联的所有 Sink 进行输出。

下面的代码将演示如何创建一个有 [ClientChatSink](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/sinks/client_chat_sink.inc)、[ServerConsoleSink](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/sinks/server_console_sink.inc)、[DailyFileSink](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/sinks/daily_file_sink.inc) 三个输出源的记录器：

1. 通过 [Logger 构造器](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L33)

    ```sourcepawn
    Logger CreateMultiSinkLogger()
    {
        char file[PLATFORM_MAX_PATH];
        BuildPath(Path_SM, file, sizeof(file), "logs/test/multi-sink.log");

        Sink sinks[3];
        sinks[0] = new DailyFileSink(file);
        sinks[1] = new ServerConsoleSink();
        sinks[2] = new ClientChatSink();

        Logger log = new Logger("multi-sink", sinks, 3);

        // 不再使用 Sink handle，要记得释放
        delete sinks[0];
        delete sinks[1];
        delete sinks[2];

        return log;
    }
    ```

2. 通过 [Logger.AddSink](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L294)

    ```sourcepawn
    Logger CreateMultiSinkLogger()
    {
        char file[PLATFORM_MAX_PATH];
        BuildPath(Path_SM, file, sizeof(file), "logs/test/multi-sink.log");

        Logger log = Logger.CreateDailyFileLogger("multi-sink", file);

        ServerConsoleSink serverConsole = new ServerConsoleSink();
        log.AddSink(serverConsole);
        delete serverConsole;

        ClientChatSink clientChat = new ClientChatSink();
        log.AddSink(clientChat);
        delete clientChat;

        return log;
    }
    ```

> 代码示例中，"delete sink" 不会造成空指针或者内存泄漏，这个操作只是释放了 sink handle，真正的 sink 对象会在没有任何对象使用它时自动释放，此处虽然 handle 不再使用 sink 对象，但还有 logger 在使用这些 sink。当此 logger 也被释放时，真正的 sink 对象才会被彻底释放。
>
> 如果没有 "delete sink"，即使 logger 被释放，这些 sink 也依然存在，因为 handle 仍在使用它们。虽然卸载插件时，handle 系统会发现并清理这些 sink，但仍建议自己管理好 handle 生命周期。

## 九、复用 Sink

多个 Logger 可以关联同一个 Sink，但需要注意线程安全问题。例如多个异步 Logger 使用同一个 Sink，则此 Sink 需要是多线程的，否则可能出现预料之外的问题。Sink 构造器默认创建的是单线程的 Sink，你可以在 Sink 的构造函数里指定 `multiThread = true` 改为创建多线程 Sink。

## 十、控制台指令

log4sp 提供了一个控制台指令 **`"sm log4sp"`**，对于不同的环境，无需修改插件的代码，可以在运行时动态的修改记录器属性。

例如在测试环境中，可以在 cfg 配置文件里添加如下指令，以修改 "test" 的记录器的日志级别为 trace：

```shell 
sm log4sp set_lvl test trace
```

完整 log4sp 指令菜单：

```shell
Logging for SourcePawn Menu:
Usage: sm log4sp <function_name> <logger_name> [arguments]
    get_lvl          - Gets a logger log level. [trace < debug < info < warn < error < fatal < off]
    set_lvl          - Sets a logger log level. [trace < debug < info < warn < error < fatal < off]
    set_pattern      - Sets a logger log pattern.
    should_log       - Gets a logger whether logging is enabled for the given log level.
    log              - Use a logger to log a message.
    flush            - Manual flush a logger contents.
    get_flush_lvl    - Gets the minimum log level that will trigger automatic flush.
    set_flush_lvl    - Sets the minimum log level that will trigger automatic flush.
    should_bt        - Gets a logger whether backtrace logging is enabled.
    enable_bt        - Enable a logger backtrace logging.
    disable_bt       - Disaable a logger backtrace logging.
    dump_bt          - Dump a logger backtrace logging messages.
```

## 十一、Handle 权限

在 log4sp 默认权限下，Logger Handle 和 Sink Handle 可以被任意插件释放。同时每个 Logger handle 和 Sink handle 都有一个所有者，也就是 Handle 的创建者（插件）。卸载插件时，Handle 系统会尝试释放所有此插件创建的 Handle，从而避免内存泄漏。

以上两种情况存在一个问题，即多个插件共用同一个 Handle 时，如果无意间释放了这个 Handle，可能导致其他使用者出现 INVALID_HANDLE 错误。对于这个问题，可以使用 [Handle.Clone](https://sm.alliedmods.net/new-api/handles/Handle/Clone) 来解决。

## 十二、示例插件

更多示例插件源码：https://github.com/F1F88/sm-ext-log4sp/tree/main/sourcemod/scripting
