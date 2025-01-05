
## 日志过滤

在 log4sp 拓展中定义了 7 种不同的日志级别，从低往高依次为：**`trace`**、**`debug`**、**`info`**、**`warn`**、**`error`**、**`fatal`**、**`off`**。

每当 logger 记录日志时，会使用 logger 设定的日志级别与日志消息的级别进行对比，只有设定级别低于日志级别，日志消息才会传递给 sink；

每当 sink 输出日志时，会使用 sink 设定的日志级别与日志消息的级别进行对比，只有设定级别低于日志级别，日志消息才会被输出。

**默认行为**

默认情况下 logger 的日志级别为 **`info`**，即仅记录 `info` 以及更高级别的日志消息。

可以使用 [**Logger.SetLevel**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L202) 修改 logger 的日志级别。例如，这将只记录 `warn` 及以上的日志消息：

```sourcepawn
logger.SetLevel(LogLevel_Warn);
```

默认情况下 sink 的日志级别为 **`trace`**，即任意级别的日志消息都会被输出。

可以使用 [**Sink.SetLevel**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/sinks/sink.inc#L29) 修改 sink 的日志级别。例如，这将只输出 `debug` 及以上的日志消息：

```sourcepawn
sink.SetLevel(LogLevel_Debug);
```



## 参数格式化

以 [**Logger.Log**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L229) 为例，每种记录日志方法都有三个重载函数。（SourcePawn 不支持重载，所以通过不同的函数名实现）

|                                                              | Logger.Log |                         Logger.LogEx                         |                       Logger.LogAmxTpl                       |
| :----------------------------------------------------------: | :--------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
|                         **运行效率**                         |    最高    |                             较高                             |                             较高                             |
|                        **最多字符数**                        |   无限制   |                            无限制                            |                             2048                             |
|                      **日志参数格式化**                      |   不支持   |                             支持                             |                             支持                             |
|                      **参数格式化用法**                      |     -      | 与 [Format](https://wiki.alliedmods.net/Format_Class_Functions_(SourceMod_Scripting)) 文档一致 | 与 [Format](https://wiki.alliedmods.net/Format_Class_Functions_(SourceMod_Scripting)) 文档一致 |
|                      **参数格式化原理**                      |     -      | [重新实现](https://github.com/F1F88/sm-ext-log4sp/blob/main/src/log4sp/utils.h#L57) SM 的 Format 接口 |                  直接使用 SM 的 Format 接口                  |
|                      **参数格式化错误**                      |     -      |          触发错误处理器<br>继续执行 SourcePawn 代码          |           抛出错误信息<br>中断执行 SourcePawn 代码           |
| **参数格式化[BUG](https://github.com/alliedmodders/sourcemod/issues/2221)** |     -      |                            已修复                            |                           暂未修复                           |

与日志过滤不同，日志参数的格式化操作只发生在 Logger 层，当 logger 校验日志级别通过后，会将日志参数格式化处理，并将日志消息发送到 Sink 层进行下一步处理。

注意：由于 logger 格式化日志参数时并不知道日志消息的输出目标，所以通配符 `%t` 无法精准针对每一个 client 进行格式化，而是使用全局语言目标进行格式化。虽然 sink 知道将要输出到哪一名 client，但日志参数已经格式化完毕了，无法二次修改。（可以使用 [**SetGlobalTransTarget**](https://sm.alliedmods.net/new-api/lang/SetGlobalTransTarget) 修改全局语言目标）



## 日志模板

日志模板是用来定义日志格式的一种机制，允许自定义日志的输出样式，附加其他信息。（如记录日志的时间、记录器的名称、日志的级别等）

与日志参数格式化不同，日志模板的格式化操作只发生在 Sink 层，当 sink 校验日志级别通过后，会将日志模板格式化处理，并将完整的日志消息输出。

**默认行为**

默认情况下 sink 的日志模板如下：

````
[%Y-%m-%d %H:%M:%S.%e] [%n] [%l] [%s:%#] %v
````

输出样例：

```log
[2024-08-01 12:34:56:789] [log4sp] [info] [example.sp:123] message
```

可以使用 [**Logger.SetPattern**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L153) 修改 logger 拥有的全部 sink 的日志模板。例如，相比于默认模板，这不会记录 logger 的名称：

```sourcepawn
logger.SetPattern("[%Y-%m-%d %H:%M:%S.%e] [%l] [%s:%#] %v")
```

也可以使用 [**Sink.SetPattern**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L39) 修改单个 sink 的日志模板。

```sourcepawn
sink.SetPattern("[%Y-%m-%d %H:%M:%S.%e] [%l] [%s:%#] %v")
```

完整的日志模板通配符可参考：[**《spdlog wiki》**](https://github.com/gabime/spdlog/wiki/3.-Custom-formatting#pattern-flags)

注意：源代码位置相关的通配符（`%@`、`%s`、`%g`、`%#`、`%!`）只在使用 [**Logger.LogSrc**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L179) 和 [**Logger.LogLoc**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L192) 函数时有效。



## 刷新级别

通常，日志消息通常不会立即写入输出源，而是在底层代码[认为合适时](https://github.com/gabime/spdlog/wiki/7.-Flush-policy)才将日志消息刷新到输出源，从而保证良好的性能。

对于关键节点或重要的日志消息，可以通过以下方案提高刷新实时性。

**手动刷新**

使用 [**Sink.Flush**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/sinks/sink.inc#L61) 刷新单个 sink 的日志消息，或使用 [**Logger.Flush**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L248) 刷新 logger 拥有的全部 sink 的日志消息。

**基于时间自动刷新**

使用 `1.6.0` 版本中新增的静态函数 [**Logger.ApplyAll**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L180) 配合 [**Timer**](https://wiki.alliedmods.net/Timers_(SourceMod_Scripting)) ：

```sourcepawn
public void OnPluginStart()
{
    CreateTimer(5.0, Timer_FlushAllLogger, _, TIMER_REPEAT);
}

Action Timer_FlushAllLogger(Handle timer)
{
    Logger.ApplyAll(Timer_FlushAllLogger);
    return Plugin_Continue;
}

void Timer_FlushAllLogger(Logger logger)
{
    logger.Flush();
}
```

**基于日志级别自动刷新**

可以使用 [**Logger.FlushOn**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L322) 设置触发自动刷新的最低日志级别。

例如，当记录 `error` 或更高级别的日志消息时，自动触发刷新操作：

```sourcepawn
logger->FlushOn(LogLevel_Error);
```

**默认行为**

默认情况下 logger 记录日志时自动触发刷新的最低日志级别为 **`LogLevel_Off`**。



## 错误处理器

为了减少记录日志对插件其他代码逻辑的影响，拓展会尽量避免在 logger 记录日志的操作里抛出异常，而是将交由 logger 的错误处理器处理。

**默认行为**

默认情况下 logger 记录日志操作发生异常时，错误处理器会使用全局 logger 记录一条级别为 **`error`** 日志，日志内容为异常信息。

可以使用 [**Logger.SetErrorHandler**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L370) 修改 logger 的错误处理器行为。例如，这将使用 SourceMod 的 logging API 记录异常消息：

```sourcepawn
void SetLoggerErrorHandler(Logger logger)
{
    logger.SetErrorHandler(LogToSM);
}

void LogToSM(const char[] msg)
{
    LogError(msg);
}
```

记录日志时发生的异常主要有：参数格式化错误、目标文件无法打开、目标文件过大、滚动文件失败等。

其中，参数格式化错误发生在 `Logger.LogEx` 上时会将异常交给错误处理器处理，而发生在 `Logger.LogAmxTpl` 上时会直接抛出异常。

说明：虽然拓展内部也会少量使用全局 logger 协助调试，但发行版的编译级别为 `Info`，这意味着所有 `trace` 和 `debug` 日志都不会被编译。而错误类型的日志消息拓展将直接使用 SourceMod 的日志接口来记录，也就是说拓展不会在默认错误处理器以外的范围使用全局 logger，你可以放心的修改全局 logger 的日志级别为 `trace` 或 `debug`，这不会增加输出任何日志消息。



## 全局 logger

在加载 log4sp 拓展时，拓展会创建一个全局 logger handle，其名为 **`"log4sp"`**，即宏定义 **`LOG4SP_GLOBAL_LOGGER_NAME`** 的内容。

如 《2.4 错误处理器》 所写，全局 logger 最主要的作用就是作为默认错误处理器记录异常消息。

**默认行为**

默认情况下全局 logger 的属性都为默认值。即日志级别  `Info`，日志模板 `[%Y-%m-%d %H:%M:%S.%e] [%n] [%l] [%s:%#] %v`，刷新级别 `Off`，错误处理器行为 `使用自己记录错误信息`。

可以使用 [**Logger.Get**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L70) 获取全局 logger 并使用或修改。例如，这将为全局 logger 添加一个输出源：

```sourcepawn
void ModifyGlobalLogger()
{
    char path[PLATFORM_MAX_PATH];
    BuildPath(Path_SM, path, sizeof(path), "logs/log4sp-global-logger.log");
    
    BaseFileSink sink = new BaseFileSink(path);

    Logger logger = Logger.Get(LOG4SP_GLOBAL_LOGGER_NAME);
    logger.AddSink(sink);
    
    delete sink;
}
```



## 控制台指令

Log4sp 拓展提供了一个控制台指令 **"`sm log4sp`"** ，主要用于操作已有的 logger。借助这些指令，可以在不修改代码的情况下，实现动态读取或修改 logger。

例如，在测试环境的 cfg 文件中添加如下配置后，每当 cfg 文件加载时就会将所有 logger 的日志级别设为 `trace`：

```shell
sm log4sp apply_all set_lvl trace
```

完整的 "`sm log4sp`" 指令菜单：

```shell
Log for SourcePawn Menu:
Usage: sm log4sp <function_name> [arguments]
    list             - List all logger names.
    apply_all        - Apply a command function on all loggers.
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



## Handle 设计

在 [Sourcemod Handle](https://wiki.alliedmods.net/Handle_API_(SourceMod)) 系统中，handle 由两个属性 "保护"，可以简单理解为所有权和访问权。

通常，创建 handle 的插件拥有这个 handle 的所有权，能够对 handle 执行任意操作；

而其他插件是非所有者，没有 handle 的所有权，对这个 handle 执行操作的范围取决于访问权。

**默认行为**

默认情况下，非所有者的访问权是只读的，你可以读取别的插件创建的 handle 并使用，但不能释放它。

而 log4sp 拓展的访问权不同，所有的 logger handle 和 sink handle 都能被任意插件读取、使用和释放。

但有一个例外，全局 logger 是只读的，插件无法释放它，只有拓展能这么做。并且全局 logger handle 随着拓展的加载而创建，随着拓展的卸载释放。

例如，任意的插件都能使用 `Logger.Get` 获取全局 logger 并使用，但 `"delete logger"` 没有任何效果：

```sourcepawn
void GlobalLoggerAccess()
{
    // 可以被任意插件读取
    Logger logger = Logger.Get(LOG4SP_GLOBAL_LOGGER_NAME);
    
    // 可以被任意插件使用
    logger.Info("Hello Log4sp!");
    
    // 插件无法释放全局 logger，下面这行代码没有任何效果
    delete logger;
}
```

其他插件创建的 logger 则可以被任意插件读取、使用和释放。

例如，这将通过 A 插件创建一个名为 "logger-a" 的 logger：

```sourcepawn
// 插件 A 代码
Logger CreateLoggerA()
{
    Logger logger = Logger.CreateServerConsoleLogger("logger-a");
    return logger;
}
```

插件 B 可以通过 Logger.Get 读取、使用和释放 logger "logger-a"：

```sourcepawn
插件 B 代码
void GetLoggerA()
{
    // 可以被任意插件读取
    Logger logger = Logger.Get("logger-a");
    
    // 可以被任意插件使用
    logger.Info("Hello logger a");
    
    // 可以被任意插件释放
    delete logger;
}
```

使用其他插件创建的 logger 还存在一个小问题，那就是如果 A 插件无意间释放了 logger handle，B 插件不知晓且仍在使用，就会造成 "Invalid logger handle" 错误。对于这个问题，可以使用 [Handle.Clone](https://sm.alliedmods.net/new-api/handles/Handle/Clone) 来解决。