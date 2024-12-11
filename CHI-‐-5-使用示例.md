# 快速入门

开始前，请确保您已经正确安装 Log4sp 拓展，否则代码可能不生效。（参考[《3 - 安装拓展》](https://github.com/F1F88/sm-ext-log4sp/wiki/CHI-%E2%80%90-3-%E5%AE%89%E8%A3%85%E6%8B%93%E5%B1%95)）

## 一、Hello Log4sp

由于 Log4sp 不是 SourceMod 自带的拓展接口，所以需要自己导入 Log4sp 库的头文件，告诉编译器如何处理它们。

引入 Log4sp 库不必手动一个头文件一个头文件的导入，`log4sp.inc` 贴心的处理了 Log4sp 库全部 API，只需使用下面的代码导入一次头文件，即可使用所有 Log4sp 库提供的 API：

```sourcepawn
#include <log4sp>
```

接下来注册一个服务器控制台指令，当指令触发时，输出 "Hello Log4sp!" 日志消息。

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

如果不需要使用 Sink 或修改 Sink 的配置，也可以使用 Logger 的静态工厂方法简化 `CommandHello` 函数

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
## 三、日志模板
## 四、刷新级别
## 五、日志回溯
## 六、异步记录器
## 七、参数格式化
## 八、多输出源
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
