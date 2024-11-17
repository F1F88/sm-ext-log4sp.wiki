1. 支持 fmt 风格的格式化方案

    - 可能需要自定义一个 cell_t 类型来识别参数

    - 如何处理参数个数的问题？也许可以参考 flink tuple

2. 实现更多的 SPDLOG_API

    - 实现更多类型 Sink

    - 使用 forward 实现 logger、sinks 的 file_event_handlers

    - 支持纯 sourcepawn 自定义 sink

      - 实现一个代理 sink，初始化时传入 2 个回调函数，用于实现 sink_it\_() 和 flush\_() 的逻辑

      - 问题1：如何识别自定义的 sink 类型

      - 问题2：如何自定义构造器