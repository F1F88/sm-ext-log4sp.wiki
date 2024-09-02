## Configuration file

When loading the extension `log4sp.ext`, the extension first attempts to read the key-value from `core.cfg` and uses the read value for initialization. If the read key value does not exist, the default value is used.

You can be in `"game/addons/sourcemod/configs/core.cfg"` add keys to customize how to expand initialization, such as:

```
"Log4sp_ThreadPoolQueueSize"    "<Enter the thread pool queue size>"
"Log4sp_ThreadPoolThreadCount"  "<Enter the number of threads in the thread pool>"
```

So your `core.cfg` will end up looking like:

```
"Core"
{
    [...]

    "Log4sp_ThreadPoolQueueSize"    "8192"
    "Log4sp_ThreadPoolThreadCount"  "1"
}
```

## All configuration key-values

The full set of available options with their default values and documentation are below, you should only put ones you intend to change into `core.cfg`:

```
"Core"
{
    /**
     * The queue size of the thread pool
     */
    "Log4sp_ThreadPoolQueueSize"    "8192"

    /**
     * Number of worker threads in the thread pool
     */
    "Log4sp_ThreadPoolThreadCount"  "1"

    /**
     * Default Logger name
     */
    "Log4sp_DefaultLoggerName"      "LOG4SP"

    /**
     * Default Logger type
     * 0 = Asynchronous, blocking when the queue is full
     * 1 = Asynchronous, old messages are overrun when the queue is full
     * 2 = Asynchronous, new messages are discard when the queue is full
     * Orther = Synchronous
     */
    "Log4sp_DefaultLoggerType"      "1"

    /**
     * Default Logger level
     * option: "trace", "debug", "info", "warn", "error", "fatal", "off"
     */
    "Log4sp_DefaultLoggerLevel"     "info"

    /**
     * Default Logger message pattern
     * option: https://github.com/gabime/spdlog/wiki/3.-Custom-formatting#pattern-flags
     */
    "Log4sp_DefaultLoggerPattern"   "[%Y-%m-%d %H:%M:%S.%e] [%n] [%l] %v"

    /**
     * Default Logger flush level
     * option: "trace", "debug", "info", "warn", "error", "fatal", "off"
     */
    "Log4sp_DefaultLoggerFlushOn"   "off"

    /**
     * Default Logger backtrace message count
     * 0 = Disable backtrace
     */
    "Log4sp_DefaultLoggerBacktrace" "0"
}
```
