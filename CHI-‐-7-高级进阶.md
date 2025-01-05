
## 多输出源

每个 logger 都可以关联多个 sink，在记录日志时、修改日志模板时，logger 会遍历自己拥有的所有 sink  进行操作。

例如，这将创建一个拥有 [ClientChatSink](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/sinks/client_chat_sink.inc)、[ServerConsoleSink](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/sinks/server_console_sink.inc)、[DailyFileSink](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/sinks/daily_file_sink.inc) 三个 sink 的 logger，这个 logger 在记录日志操作时，会把同一份消息分别发送到玩家聊天框，服务器控制台，以及日志文件：

```sourcepawn
Logger CreateMultiSinkLogger()
{
    char file[PLATFORM_MAX_PATH];
    BuildPath(Path_SM, file, sizeof(file), "logs/log4sp-multi-sink.log");

    Sink sinks[3];
    sinks[0] = new DailyFileSink(file);
    sinks[1] = new ServerConsoleSink();
    sinks[2] = new ClientChatSink();

    Logger logger = new Logger("multi-sink-logger", sinks, 3);

    delete sinks[0];
    delete sinks[1];
    delete sinks[2];

    return logger;
}
```

> 示例中 "delete sink" 代码不会造成空指针异常，这只会删除 sink handle 与底层 sink 对象的引用关系。底层 sink 对象只有在清空所有引用关系后，才会真正从内存中删除。
>
>  "new Sink" 后，底层 sink 对象增加了与 sink handle 的引用关系，此时引用数为 1；
>
> "new Logger" 后，底层 sink 对象增加了与 logger 的引用关系，此时引用数为 2；
>
> "delete sink" 后，底层 sink 对象减少了与 sink handle 的引用关系，此时引用数为 1；
>
> "delete logger" 后，底层 sink 对象减少了与 logger 的引用关系，此时引用数为 0，底层 sink 对象将从内存中释放。
>
>  
>
> 如果没有 "delete sink"，在 "delete logger" 后，由于底层 sink 对象还有一个与 sink handle 的引用关系，所以底层 sink 对象不会被释放。
>
> 如果确定之后不再需要直接使用 sink handle，推荐直接使用 "delete sink" 释放 handle。



## 异步 Logger

同步记录器（Sync Logger）将记录日志任务直接发送给 sink 处理，而异步记录器（Async Logger）则发送到后台线程。

相较于同步方案，异步 logger 将日志消息发送到后台线程后，其任务便完成了，主程序可以继续执行其他工作，而同步 logger 需要等待所有的 sink 都输出完毕后才能继续执行主线程上的其他工作。

当 logger 拥有的 sink 数量较多，或者 sink 输出日志的操作耗时较高，可以考虑使用异步 logger 来降低主线程等待的时间。

**默认行为**

默认情况下，Logger 构造函数和 Logger 静态工厂创建的 logger 都是同步的，如果需要创建异步 logger，请将 **`async`** 参数设为 **`true`**。

例如，这将创建一个异步 logger：

```sourcepawn
Logger CreateAsyncLogger()
{
    char path[PLATFORM_MAX_PATH];
    BuildPath(Path_SM, path, sizeof(path), "logs/log4sp-async-logger.log");

    Sink sinks[1];
    sinks[0] = new BaseFileSink(path);

    Logger logger = new Logger("async-logger", sinks, 1, .async = true);
    return logger;
}
```



## 后台线程

后台线程在 log4sp 加载时创建，其内部维护一个任务队列，用于接收所有异步 logger 的记录日志任务，然后在后台线程中逐个处理这些任务。

主线程与后台线程是不同的线程，多线程访问同一份资源时需要加锁，而加锁操作，线程获取锁，等待锁释放等操作都需要消耗时间，这意味着异步 logger 的效率不一定会比同步 logger 高。

**默认行为**

默认情况下，log4sp 拓展会在加载时创建一个 **`1`** 后台工作线程和一个大小为 **`8192`** 的任务队列，用于服务所有异步 logger。

可以通过配置文件修改后台工作线程数和任务队列大小。

例如，这将在拓展加载时，创建 4 个后台工作线程和一个大小为 32768 的任务队列：

```json
"Core"
{
    /**
     * 线程池的工作线程个数
     */
    "Log4sp_ThreadPoolThreadCount"  "4"

    /**
     * 线程池的队列大小
     */
    "Log4sp_ThreadPoolQueueSize"    "32768"
}
```

注意：只有一个后台工作线程时，日志消息能够按照队列里任务的顺序输出；而有多个后台工作线程时，输出的日志消息可能会乱序。如果要保持消息顺序，请只创建一个后台工作线程。

注意：多个后台工作线程不一定能够提高运行效率，也可能会增加线程获取锁失败出现的概率。



## 任务队列

后台线程的通过任务队列存储需要处理的任务，虽然可以通过配置文件修改任务队列大小，但这仍是一个有限的数字，如果大量的异步 logger 同时记录日志，后台线程可能无法及时处理所有任务，导致任务堆积的数可能超过任务队列大小。

当待处理的任务数溢出后台线程的任务队列大小时，溢出的任务无法直接添加到任务队列里，此时后台线程将根据异步 logger 的溢出策略处理溢出的任务：

1. **`block`**（默认）：阻塞主线程，直到任务队列有新的空间
2. **`OverrunOldest`**：丢弃任务队列中加入时间最早的任务

3. **`DiscardNew`**：丢弃任务队列中加入时间最晚的任务

**默认行为**

默认情况下，Logger 构造函数和 Logger 静态工厂创建的 logger 的溢出策略都是 block，即阻塞主线程，直到任务队列有新的位置可以添加任务。如果需要不同的处理策略，请修改 **`policy`**  参数。

例如，这将在任务队列已满时，丢弃任务队列中加入时间最早的任务，从而加入新任务：

```sourcepawn
Logger CreateAsyncNoBlockLogger()
{
    char path[PLATFORM_MAX_PATH];
    BuildPath(Path_SM, path, sizeof(path), "logs/log4sp-async-noblock-logger.log");

    Sink sinks[1];
    sinks[0] = new BaseFileSink(path);

    Logger logger = new Logger("async-noblock-logger", sinks, 1, .async = true, .policy = AsyncOverflowPolicy_OverrunOldest);
    return logger;
}
```



## 线程安全

如果只使用同步 logger，所有操作都将在主线程中进行，所以不存在线程安全问题。但如果不恰当的使用异步 logger 组合单线程 sink，就可能出现预料之外的问题。

例如，有 2 个异步 logger 使用同一个单线程 sink：

```sourcepawn
// 错误用法

Sink g_sinks[1];

void CreateSingleThreadSink()
{
    char path[PLATFORM_MAX_PATH];
    BuildPath(Path_SM, path, sizeof(path), "logs/log4sp-share-sink.log");

    g_sinks[0] = new BaseFileSink(path);
}

Logger CreateAyncLogger1()
{
    Logger logger = new Logger("async-logger-1", g_sinks, 1, .async = true);
    return logger;
}

Logger CreateAyncLogger2()
{
    Logger logger = new Logger("async-logger-2", g_sinks, 1, .async = true);
    return logger;
}
```

正确的做法是使用多线程 sink，多线程 sink 会在访问共享资源时添加锁机制，以避免出现其他线程同时操作造成的异常：

```
// 正确用法

Sink g_sinks[1];

void CreateSingleThreadSink()
{
    char path[PLATFORM_MAX_PATH];
    BuildPath(Path_SM, path, sizeof(path), "logs/log4sp-share-sink.log");

    g_sinks[0] = new BaseFileSink(path, .multiThread = true); // 创建多线程 sink
}

Logger CreateAyncLogger1()
{
    Logger logger = new Logger("async-logger-1", g_sinks, 1, .async = true);
    return logger;
}

Logger CreateAyncLogger2()
{
    Logger logger = new Logger("async-logger-2", g_sinks, 1, .async = true);
    return logger;
}
```

**默认行为**

默认情况下，Sink 构造函数和Logger 静态工厂创建的 sink 是单线程的，如果需要创建多线程 sink，请在 Sink 构造函数里将 **`multiThread `** 参数设为 **`true`** 。

例如，这将创建一个多线程 sink：

```sourcepawn
Sink CreateMultiThreadSink()
{
    char path[PLATFORM_MAX_PATH];
    BuildPath(Path_SM, path, sizeof(path), "logs/log4sp-multi-thread-sink.log");

    Sink sink = new BaseFileSink(path, .multiThread = true);
    return sink;
}
```



## 日志回溯

启用日志回溯功能后，将使用一个环形缓冲区存储 **`trace`** 和 **`debug`** 级别的日志消息，可以在需要的时候使用 **[Logger.DumpBacktrace](https://github.com/F1F88/sm-ext-log4sp/blob/main/sourcemod/scripting/include/log4sp/logger.inc#L346)** 输出已储存的日志消息。

例如，这将存储 `30` 条 `trace` 和 `debug` 级别的日志消息，并在 `MapEnd` 时输出：

```sourcepawn
Logger logger;

void EnableBacktrace()
{
    logger.EnableBacktrace(30);
}

public void OnMapEnd()
{
    logger.DumpBacktrace();
}
```
