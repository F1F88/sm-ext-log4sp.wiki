1. 支持 XXXAmxTpl 格式化的字符串无限长度

    - 目前 log4sp::FormatToAmxTplString 的缓冲区长度固定为 2048

2. 支持参数格式不匹配时不抛出异常

    - 目前 XXXAmlTpl 调用 sm API - `smutils->FormatString` 来格式化日志消息

    - 如果输入的模板与输入的参数类型不匹配，`smutils->FormatString` 会直接抛出异常

    - 值得考虑：其他API是否也可需要减少抛出异常？

3. 支持 fmt 风格的格式化方案

    - 可能需要自定义一个 cell_t 类型来识别参数

    - 如何处理参数个数的问题？也许可以参考 flink tuple

4. 实现更多的 SPDLOG_API

    - 实现更多类型 Sink

    - 使用 forward 实现 logger、sinks 的 file_event_handlers

    - 支持纯 sourcepawn 自定义 sink

      - 实现一个代理 sink，初始化时传入 2 个回调函数，用于实现 sink_it\_() 和 flush\_() 的逻辑

      - 问题1：如何识别自定义的 sink 类型

      - 问题2：如何自定义构造器

5. 添加 LogStackTrace，LogAction，ThrowError，ThrowNativeError 类似的 API

    - 这些方法写入的是 sm 的日志文件，实现后能减少来回查看 log4sp 和 sm 两份日志文件的情况

6. 通过定义宏配置编译时低于这些级别的 log 为空函数体

    - 例如: `#define LOG4SP_ACTIVE_LEVEL SPDLOG_LEVEL_INFO`