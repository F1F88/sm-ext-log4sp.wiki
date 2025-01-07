
## 日志过滤

在 log4sp 拓展中定义了 7 种不同的日志级别，从低往高依次为：**`trace`**、**`debug`**、**`info`**、**`warn`**、**`error`**、**`fatal`**、**`off`**。

每当 `logger` 记录日志时，会使用 logger 设定的日志级别与日志消息的级别进行对比，只有设定级别低于日志级别，日志消息才会传递给 sink；

每当 `sink` 输出日志时，会使用 sink 设定的日志级别与日志消息的级别进行对比，只有设定级别低于日志级别，日志消息才会输出。

**默认行为**

默认情况下，logger 的日志级别为 **`info`** （即仅记录 info 以及更高级别的日志消息），而 sink 的日志级别为 **`trace`** （即任意级别的日志消息都会输出）

可以使用 [**Logger.SetLevel**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L202) 修改 logger 的日志级别。

```sourcepawn
logger.SetLevel(LogLevel_Warn);     // 只记录 warn 及以上的日志消息
```

也可以使用 [**Sink.SetLevel**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/sinks/sink.inc#L29) 修改 sink 的日志级别。

```sourcepawn
sink.SetLevel(LogLevel_Debug);      // 只输出 debug 及以上的日志消息
```



## 参数格式化

以 [**Logger.Log**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L229) 为例，每种记录日志方法都有三个重载函数。（SourcePawn 不支持重载，所以通过不同的函数名实现）

与日志过滤不同，日志参数的格式化操作只发生在 Logger 层，当 logger 校验日志级别通过后，会将日志参数格式化处理，并将日志消息发送到 Sink 层进行下一步处理。

|                                                              | Logger.Log |                         Logger.LogEx                         |                       Logger.LogAmxTpl                       |
| :----------------------------------------------------------: | :--------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
|                         **运行效率**                         |    最高    |                             较高                             |                             较高                             |
|                        **最多字符数**                        |   无限制   |                            无限制                            |                             2048                             |
|                      **日志参数格式化**                      |   不支持   |                             支持                             |                             支持                             |
|                      **参数格式化用法**                      |     -      | 与 [Format](https://wiki.alliedmods.net/Format_Class_Functions_(SourceMod_Scripting)) 文档一致 | 与 [Format](https://wiki.alliedmods.net/Format_Class_Functions_(SourceMod_Scripting)) 文档一致 |
|                      **参数格式化原理**                      |     -      | [重新实现](https://github.com/F1F88/sm-ext-log4sp/blob/main/src/log4sp/utils.h#L57) SM 的 Format 接口 |                  直接使用 SM 的 Format 接口                  |
|                      **参数格式化错误**                      |     -      |          触发错误处理器<br>继续执行 SourcePawn 代码          |           抛出错误信息<br>中断执行 SourcePawn 代码           |
| **参数格式化[BUG](https://github.com/alliedmodders/sourcemod/issues/2221)** |     -      |                            已修复                            |                           暂未修复                           |

> [!NOTE]
>
> 所有记录日志操作 （包括 Client Sink） 都是非 **"player directed"** 的，不支持通配符 **`%t`** 翻译。
>
> 这是因为 Logger 层格式化日志参数时无法获取输出目标，而 Sink 层输出日志时参数已被格式化，无法二次修改。



## 日志模板

日志模板是用来定义日志格式的一种机制，允许自定义日志的输出样式，附加其他信息。（如记录日志的时间、记录器的名称、日志的级别等）

与日志参数格式化不同，日志模板的格式化操作只发生在 Sink 层，当 sink 校验日志级别通过后，会将日志模板格式化处理，并将完整的日志消息输出。

**默认行为**

默认情况下，sink 的日志模板和输出样例如下：

````
[%Y-%m-%d %H:%M:%S.%e] [%n] [%l] [%s:%#] %v
````

```log
[2024-08-01 12:34:56:789] [log4sp] [info] [example.sp:123] message
```

可以使用 [**Logger.SetPattern**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L153) 修改 logger 拥有的全部 sink 的日志模板。

```sourcepawn
logger.SetPattern("[%Y-%m-%d %H:%M:%S.%e] [%n] [%l] %v");   // 不记录源代码位置
```

也可以使用 [**Sink.SetPattern**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L39) 修改单个 sink 的日志模板。

```sourcepawn
logger.SetPattern("[%Y-%m-%d %H:%M:%S.%e] [%l] %v")         // 不记录源代码位置和 logger 的名称
```
> [!NOTE]
> 
> 完整的日志模板通配符请参考：[**《spdlog wiki》**](https://github.com/gabime/spdlog/wiki/3.-Custom-formatting#pattern-flags) 
> 
> 其中源代码位置相关的通配符（`%@`、`%s`、`%g`、`%#`、`%!`）只在使用 [**Logger.LogSrc**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L179) 和 [**Logger.LogLoc**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L192) 函数时有效。



## 刷新级别

通常，日志消息通常不会立即写入输出源，而是在底层库[认为合适时](https://github.com/gabime/spdlog/wiki/7.-Flush-policy)才将日志消息刷新到输出源，从而保证良好的性能。

**默认行为**

默认情况下， logger 触发自动刷新的最低日志级别为 **`LogLevel_Off`**。

如果有关键节点或重要日志需要提高刷新实时性，可以参考以下方案实现：

<details>

<summary> <b>1. 手动刷新</b> </summary>

通过 [**Sink.Flush**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/sinks/sink.inc#L61) 刷新单个 sink 的日志消息。

```sourcepawn
sink.Flush();   // 刷新单个 sink
```

通过 [**Logger.Flush**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L248) 刷新 logger 拥有的全部 sink。

```sourcepawn
logger.Flush(); // 刷新 logger 的全部 sink
```

</details>

<details>

<summary> <b>2. 基于时间自动刷新</b> </summary>

通过 `v1.6.0` 版本新增的静态函数 [**Logger.ApplyAll**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L180) 配合 [**Timer**](https://wiki.alliedmods.net/Timers_(SourceMod_Scripting)) 实现定期自动刷新：

```sourcepawn
// 每 5 秒刷新所有 logger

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

</details>

<details>

<summary> <b>3. 基于日志级别自动刷新</b> </summary>

通过 [**Logger.FlushOn**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L322) 设置触发自动刷新的最低日志级别。

```sourcepawn
logger->FlushOn(LogLevel_Error);    // 当记录的日志消息级别为 `error` 或更高时触发自动刷新
```

</details>



## 多输出源

每个 logger 都可以拥有多个 sink，记录日志、修改日志模板时，logger 会遍历拥有的全部 sink  执行操作。即一次记录日志操作会将同一条日志消息输出到不同目标。

```sourcepawn
// 创建一个拥有 ClientChatSink、ServerConsoleSink、DailyFileSink 三个 sink 的 logger
Logger CreateMultiSinkLogger()
{
    char file[PLATFORM_MAX_PATH];
    BuildPath(Path_SM, file, sizeof(file), "logs/log4sp-multi-sink.log");

    Sink sinks[3];
    sinks[0] = new DailyFileSink(file);
    sinks[1] = new ServerConsoleSink();
    sinks[2] = new ClientChatSink();

    Logger logger = new Logger("multi-sink-logger", sinks, 3);

    logger.Info("Hello log4sp"); // "Hello log4sp" 消息将写入三个输出源

    // 后续不需要直接使用这些 sink，所以直接释放
    delete sinks[0];
    delete sinks[1];
    delete sinks[2];

    return logger;
}
```


> [!TIP]
>
> 上述代码中的 "delete sink" 不会造成 "空指针" 异常，这只是删除了底层 sink 与 sink handle 的引用关系，只有在底层 sink 引用关系数归 0 后，才会从内存中删除。
> 
> <details>
> 
> <summary> 引用数分析 </summary>
> 
> > "new Sink" 后，底层 sink 对象新增与 sink handle 的引用关系，此时引用数为 1；
> >
> > "new Logger" 后，底层 sink 对象新增与 logger 的引用关系，此时引用数为 2；
> >
> > "delete sink" 后，底层 sink 对象删除与 sink handle 的引用关系，此时引用数为 1；
> >
> > "delete logger" 后，底层 sink 对象删除与 logger 的引用关系，此时引用数为 0，底层 sink 对象从内存中删除。
> 
> </details>



## 错误处理器

为了减少记录日志对插件其他代码逻辑的影响，logger 在记录日志操作内出现异常时不会直接抛出，而是通过错误处理器来处理异常。

记录日志操作内发生的常见异常有：参数格式化错误、目标文件无法打开、目标文件过大、滚动文件失败等。其中，参数格式化错误发生在 `Logger.LogEx` 上时会将异常交给错误处理器处理，而发生在 `Logger.LogAmxTpl` 上时会直接抛出异常。

**默认行为**

默认情况下，logger 的错误处理器使用全局 logger 记录级别为 **`error`** 的日志，而日志内容即为异常的信息。

可以使用 [**Logger.SetErrorHandler**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L370) 修改单个 logger 错误处理器的处理策略。

```sourcepawn
// 通过 SourceMod logging API 将异常信息记录到 SM 日志里
void SetLoggerErrorHandler(Logger logger)
{
    logger.SetErrorHandler(LogToSM);
}

void LogToSM(const char[] msg)
{
    LogError(msg);
}
```


> [!TIP]
> 
> 虽然 log4sp 拓展内部也有少量使用全局 logger 协助调试，但在发行版里这些调试信息不会被编译，而内部错误则直接使用 SourceMod 的日志接口记录。
> 
> 换句话说，log4sp 拓展不会在默认错误处理器以外的范围使用全局 logger，可以放心修改全局 logger 的日志级别为 `trace` 或 `debug`，这不会增加任何一条日志消息。



## 全局 logger

全局 logger 在加载 log4sp 拓展时创建，其名为 **`"log4sp"`**，即宏定义 **`LOG4SP_GLOBAL_LOGGER_NAME`** 的内容。如 《错误处理器》 所写，全局 logger 最主要的作用就是作为默认错误处理器记录异常消息。

**默认行为**

默认情况下，全局 logger 除了名称，其余属性都为默认值。即日志级别  `Info`，日志模板 `[%Y-%m-%d %H:%M:%S.%e] [%n] [%l] [%s:%#] %v`，刷新级别 `Off`，错误处理器行为 `使用全局 logger 记录异常信息`。

可以使用 [**Logger.Get**](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L70) 获取全局 logger 并使用或修改其属性。

```sourcepawn
// 添加一个文件输出源到全局 logger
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

除了编写 SourcePawn 代码，控制台指令 **``"sm log4sp"``** 也能够简单使用或修改 logger。

例如，下面这行指令把所有 logger 的日志级别设为 `trace`：

```shell
sm log4sp apply_all set_lvl trace
```


<details>

<summary> 完整 <b>"sm log4sp"</b> 指令菜单 </summary>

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

</details>



## Handle 权限

在 [Sourcemod Handle](https://wiki.alliedmods.net/Handle_API_(SourceMod)) 系统中，handle 由两个属性 "保护"，可以简单理解为所有权和访问权。创建 handle 的插件拥有 handle 的所有权，而其他插件属于非所有者，只能在访问权的许可范围内操作 handle。

SourceMod 默认所有权能够执行任意操作（读取、使用、释放、克隆），而访问权可以读取、使用、克隆，不能释放。而 log4sp 为访问权增加了**释放权限**，即所有的 logger handle 和 sink handle 都能被任意插件执行任意操作（读取、使用、克隆、释放）。

```sourcepawn
// 插件 A 创建一个名为 "name-aa" 的 logger handle
Logger CreateLoggerA()
{
    Logger logger = Logger.CreateServerConsoleLogger("name-aa");
    return logger;
}
```


```sourcepawn
// 插件 B 代码可以读取、使用、克隆、释放 "name-aa" 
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


> [!WARNING]
> 
> 注意！使用其他插件创建的 logger 时需特别关注 logger 的生命周期。
>
> 例如：上述案例中，**`B`** 使用 **`delete logger`** 释放后，插件 **`A`** 可能会出现 `"Invalid handle"` 问题。
> 
> 此问题可以通过 [Handle.Clone](https://sm.alliedmods.net/new-api/handles/Handle/Clone) 解决。
> 
> <details>
> 
> <summary> 代码示例  </summary>
> 
> ```sourcepawn
> // 插件 B 代码可以读取、使用、克隆、释放 "name-aa" 
> void GetLoggerA()
> {
>     // 读取并克隆
>     Logger logger = Logger.Get("logger-a").Clone();
>
>     // 可以被任意插件使用
>     logger.Info("Hello logger a");
> 
>     // 不会导致插件 A 中出现 "Invalid Handle" 问题
>     delete logger;
> }
> ```
> 
> </details>

> [!TIP]
> 
> 全局 logger 只随 log4sp 的加载而创建，只随 log4sp 的卸载释放，何插件都无法释放全局 logger！
>
> <details>
> 
> <summary> 代码示例 </summary>
> 
> ```sourcepawn
> // 获取全局 logger 并使用
> void GlobalLoggerAccess()
> {
>     // 可以被任意插件读取
>     Logger logger = Logger.Get(LOG4SP_GLOBAL_LOGGER_NAME);
> 
>     // 可以被任意插件使用
>     logger.Info("Hello Log4sp!");
> 
>     // 任何插件都无法释放全局 logger
>     // 下面这行代码没有任何效果，不会导致 "Invalid Handle" 问题
>     delete logger;
> }
> ```
> 
> </details>

