## 配置文件

加载拓展 `log4sp.ext` 时，拓展会先从 `core.cfg` 中尝试读取键值，并将读取到的值用于初始化。如果读取的键值不存在，则使用默认值。

你可以在 "game/addons/sourcemod/configs/core.cfg" 中添加键值来自定义拓展如何初始化，例如：

```
"Log4sp_ThreadPoolQueueSize"    "<输入线程池队列大小>"
"Log4sp_ThreadPoolThreadCount"  "<输入线程池线程个数>"
```

修改后的 `core.cfg` 最终看起来像这样：

```
"Core"
{
    [...]

    "Log4sp_ThreadPoolQueueSize"    "8192"
    "Log4sp_ThreadPoolThreadCount"  "1"
}
```

## 全部配置项
下面是完整的可用键值及其默认值和文档，你只需要添加要修改的键值对到 `core.cfg` 文件里：

```
"Core"
{
    [...]

    /**
        * 线程池的队列大小
        */
    "Log4sp_ThreadPoolQueueSize"    "8192"

    /**
        * 线程池的工作线程个数
        */
    "Log4sp_ThreadPoolThreadCount"  "1"

    /**
        * 默认 Logger 的名称
        */
    "Log4sp_DefaultLoggerName"      "LOG4SP"

    /**
        * 默认 Logger 的类型
        * 0 = 异步，队列已满时阻塞
        * 1 = 异步，队列已满时丢弃旧的消息
        * 2 = 异步，队列已满时丢弃新的消息
        * 其他 = 同步
        */
    "Log4sp_DefaultLoggerType"      "1"

    /**
        * 默认 Logger 的日志级别
        * 可选项："trace", "debug", "info", "warn", "error", "fatal", "off"
        */
    "Log4sp_DefaultLoggerLevel"     "info"

    /**
        * 默认 Logger 的日志消息模板
        * 可选项：https://github.com/gabime/spdlog/wiki/3.-Custom-formatting#pattern-flags
        */
    "Log4sp_DefaultLoggerPattern"   "[%Y-%m-%d %H:%M:%S.%e] [%n] [%l] %v"

    /**
        * 默认 Logger 的刷新级别
        * 可选项："trace", "debug", "info", "warn", "error", "fatal", "off"
        */
    "Log4sp_DefaultLoggerFlushOn"   "off"

    /**
        * 默认 Logger 的回溯消息条数
        * 0 = 关闭回溯
        */
    "Log4sp_DefaultLoggerBacktrace" "0"
}
```