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
}
```
