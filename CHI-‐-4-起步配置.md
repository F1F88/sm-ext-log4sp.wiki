## 已弃用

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

## 完整配置项
下面是完整的可用键值及其默认值和文档，只需要添加要修改的键值对到 `core.cfg` 文件里即可：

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
}
```