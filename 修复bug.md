**PropFight**有一些调试工具，用于帮助你寻找bug出处

### 测试工具控制台

当你通过**PropFight开发工具**项目运行Mods时，退出游戏将显示游戏的控制台输出。这有助于调试关键问题（例如崩溃）。

### 游戏内控制台

我们的游戏提供了一个游戏内控制台，它不显示引擎错误，但允许显示自定义日志消息，这有助于测试你的模组行为。要显示此控制台，请按**²**

`debug` 类包含用于调试的函数

- `debug.dbg(s:String)`
    将字符串 `s` 打印到控制台
- `debug.park(callable: Callable，debug_msg:String)`
    对函数 `callable` 的执行时间进行基准测试，并在消息 `debug_msg` 之后打印该时间
- `debug.print_msg(s:String)`
    此函数打印用户在控制台外可见的错误消息
    **应当尽可能少地使用**