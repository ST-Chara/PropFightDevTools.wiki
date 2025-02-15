# 测试你的Mod

**大多数Mod在单独执行时都不起作用。它们需要在游戏中进行测试，看看它们是否正常工作**

要测试你的Mod，只需 **执行PropFightDevTools-zh_CN Godot项目** *（你需要在Steam上安装PropFight）*。如果你没有修改主场景，它应该在沙盒模式下启动游戏，你可以在其中加载你的Mod

如果你想在游戏中测试它，请退出沙盒模式，并确保你新添加的Mod已启用

在游戏中测试Mod的另一种方法是导出它们，并将导出的文件放在游戏可执行文件的位置


# 导出你的Mod

[导出项目的Godot官方文档](https://docs.godotengine.org/zh-cn/stable/tutorials/export/exporting_projects.html)

在导出窗口的 *资源(`Resources`)* 选项卡中，选择导出模式 *"导出选定场景（和依赖关系）(`Export selected scenes (and dependencies)`)"*，然后选择mod功能的场景（如果某些场景依赖于其他场景，则也会添加依赖关系）。

接着，点击 ***导出PCK/Zip(`Export PCK/Zip`)*** 将mod导出为 ***Zip*** 文件（并不是***导出项目***）

*Et voila*，你的mod已经导出成功了，你可以把它放在与可执行文件相同的文件夹中，以在游戏中测试它。


# 发布你的mods