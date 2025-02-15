### 摘要

背景是构成所有背景空间的装饰元素

它位于 `layer-110` 并且*不与主要物理交互*。

| **背景/布景需求** | **值**                            |
| -------------------------- | ------------------------------------ |
| 文件夹                     | `res://Backgrounds/`                 |
| 基础脚本               | `res://Scenes/Classes/background.gd` |
|			     | `res://Scenes/Classes/scenery.gd`    |
| 类名		     | **Background**			    |
|			     | **Scenery**			    |
| 是否必须创建脚本     | **No**                               |
| Node类型                  | **Node2D**                           |
| 例子                    | [链接](https://github.com/ObaniGemini/PropFightDevTools/tree/main/examples/Backgrounds) |


### 背景/布景变量

- `FRONT_LAYER`: 一个可选的前景元素，将在`layer 100`上与背景一起实例化。它*必须*是 **Scenery** 元素*它可能应该存储在*`res://Backgrounds/`的**子文件夹**中

布景的基础脚本用于定义装饰对象的进出过渡，同时也是背景的基础脚本的基础

- `TIME_MIN`: 背景将持续的最小轮次数
- `TIME_RANGE`: 经过`TIME_MIN`后，背景可停留的最大随机轮数
- `sounds` **(布景变量)**: 背景中使用的声音列表。这用于在背景变化时进行平滑的输入/输出声音过渡

### 背景/布景 函数

**帮助函数**:
- `add_sound(_stream:Node)`: 此函数用于将声音添加到脚本中的 `sounds` 数组中（最好在 `_ready()` 函数中调用）

**可override的函数**:
- `exit()`: 如果你想在切景过程中有一个自定义的退出行为

### 名词解释

`Background`: **背景**

`Scenery`：**布景**