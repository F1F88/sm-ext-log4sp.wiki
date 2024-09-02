1. 编译 Windows 系统的 log4sp.ext.dll 并测试

2. 支持 XXXAmxTpl 格式化的字符串无限长度

    - 目前 log4sp::FormatToAmxTplString 的缓冲区长度是 2048

3. 支持参数格式不匹配时不抛出异常

    - 目前 XXXAmlTpl 调用 sm 的 API - `smutils->FormatString` 来格式化

    - 如果输入的模板与输入的参数类型不匹配，`smutils->FormatString` 会直接抛出异常

    - 值得考虑：其他API是否也可需要减少抛出异常？

4. 支持 fmt 风格的格式化方案

    - 可能需要自定义一个 cell_t 类型来识别参数

    - 如何处理参数个数的问题？也许可以参考 flink tuple

5. 实现更多的 SPDLOG_API

    - 如果有时间的话

    - 通过 forward 实现 logger、sinks 的 file_event_handlers

    - 实现更多类型 Sink

    - 支持纯 sourcepawn 自定义 sink

      - 使用一个代理 sink，通过 forward 来调用 sp 自定义的 sink_it\_() 和 flush\_()

      - 自定义构造器、以及如何识别自定义的 sink 类型还需要进一步考虑