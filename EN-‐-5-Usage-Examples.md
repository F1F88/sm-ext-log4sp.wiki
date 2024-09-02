## Example 1

```sourcepawn
#include <sourcemod>
#include <sdktools>
#include <log4sp>

Logger myLogger;

public void OnPluginStart()
{
    // Default LogLevel: LogLevel_Info
    // Default Pattern: [%Y-%m-%d %H:%M:%S.%e] [%n] [%l] %v
    myLogger = Logger.CreateServerConsoleLogger("logger-example-1");

    RegConsoleCmd("sm_log4sp_example1", CommandCallback);

    // Debug is lower than the default LogLevel, so this line of code won't output log message
    myLogger.Debug("===== Example 1 code initialization is complete! =====");
}

/**
 * Get client aiming entity info.
 */
Action CommandCallback(int client, int args)
{
    if (client <= 0 || client > MaxClients || !IsClientInGame(client))
    {
        // [2024-08-01 12:34:56.789] [logger-example-1] [info] Command is in-game only.
        myLogger.Info("Command is in-game only.");
        return Plugin_Handled;
    }

    int entity = GetClientAimTarget(client, false);
    if (entity == -2)
    {
        // [2024-08-01 12:34:56.789] [logger-example-1] [fatal] The GetClientAimTarget() function is not supported.
        myLogger.Fatal("The GetClientAimTarget() function is not supported.");
        return Plugin_Handled;
    }

    if (entity == -1)
    {
        // [2024-08-01 12:34:56.789] [logger-example-1] [warn] client (1) is not aiming at entity.
        myLogger.WarnAmxTpl("client (%d) is not aiming at entity.", client);
        return Plugin_Handled;
    }

    if (!IsValidEntity(entity))
    {
        // [2024-08-01 12:34:56.789] [logger-example-1] [error] entity (444) is invalid.
        myLogger.ErrorAmxTpl("entity (%d) is invalid.", entity);
        return Plugin_Handled;
    }

    char classname[64];
    GetEntityClassname(entity, classname, sizeof(classname));

    // [2024-08-01 12:34:56.789] [logger-example-1] [info] client (1) is aiming a (403 - prop_door_breakable) entity.
    myLogger.InfoAmxTpl("client (%d) is aiming a (%d - %s) entity.", client, entity, classname);

    return Plugin_Handled;
}
```

## Example 2

```sourcepawn
#include <sourcemod>
#include <log4sp>

Logger myLogger;

public void OnPluginStart()
{
    // Create a single-threaded Logger object named "myLogger"
    myLogger = Logger.CreateServerConsoleLogger("logger-example-2");

    // Change the level of myLogger. Default is LogLevel_Info
    myLogger.SetLevel(LogLevel_Debug);

    // Change the pattern of myLogger. Default is "[2014-10-31 23:46:59.678] [name] [info] message"
    myLogger.SetPattern("[Date: %Y/%m/%d %H:%M:%S] [Name: %n] [LogLevel: %l] [message: %v]");

    /**
     * Each manually created sink is registered to the sink register within the extension
     * meaning that the number of references must be at least 1
     */
    // Create a Sink object for output to the client console
    ClientConsoleSinkST mySink = new ClientConsoleSinkST();

    // Change the level of mySink. Default is LogLevel_Trace
    mySink.SetLevel(LogLevel_Info);

    // Set mySink filter. Default output to all client in the game
    mySink.SetFilter(FilterAlivePlayer);

    // Add mySink to Logger myLogger
    myLogger.AddSink(mySink);

    /**
     * Now myLogger has 2 Sinks
     * One is ServerConsoleSink added when "Logger.CreateServerConsoleLogger()"
     * One is ClientConsoleSink added when "myLogger.AddSink()"
     *
     * Now mySink has 2 references
     * One is the reference registered in SinkRegister when using new "ClientConsoleSinkST()"
     * One is myLogger references mySink when using "myLogger.AddSink()"
     */

    // If you do not need to modify mySink any more, you can 'delete' it
    delete mySink;

    /**
     * This will not cause INVALID_HANDLE, as myLogger also references this ClientConsoleSink
     *
     * "delete mySink;" actually just removes the reference to mySink from the SinkRegister
     * So the number of references to mySink object will be decreases 1
     * But only when the number of references decreases to 0, the mySink object will be truly 'delete'
     *
     * In this example is   "delete mySink;"    +   "myLogger.DropSink(mySink);"
     * or                   "delete mySink;"    +   "delete myLogger;"
     */

    RegConsoleCmd("sm_log4sp_example2", CommandCallback);

    myLogger.Info("===== Example 2 code initialization is complete! =====");
}

/**
 * ClientConsoleSink filter
 * Used to filter out dead players, we only output log messages to live players
 *
 * Only when (IsClientInGame(client) && !IsFakeClient(client)) == true, the extension will call this filter
 * So there is no need to repeat IsClientInGame(client) or IsFakeClient(client) within this filter
 */
Action FilterAlivePlayer(int client)
{
    return IsPlayerAlive(client) ? Plugin_Continue : Plugin_Handled;
}

Action CommandCallback(int client, int args)
{
    static int count = 0;
    ++count;

    /**
     * Due to the modification of the level in "mySink.SetLevel(LogLevel_Info);"
     * So this message will only be output to the server console, not to the client console
     */
    myLogger.DebugAmxTpl("Command 'sm_log4sp_example2' was called (%d) times.", count);

    /**
     * Due to the modified level of "myLogger.SetLevel(LogLevel_Debug);" being greater than LogLevel_Trace
     * So this message will not be output anywhere
     */
    myLogger.TraceAmxTpl("CommandCallback params: client (%d), args (%d)", client, args);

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

##### More Examples

https://github.com/F1F88/sm-ext-log4sp/tree/main/sourcemod/scripting
