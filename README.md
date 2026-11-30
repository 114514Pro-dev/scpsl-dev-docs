# SCP:SL 通用开发文档

面向 SCP: Secret Laboratory 专用服务器的插件开发者、服主和建模人员。每个分区都有独立索引，可以按任务直接跳转。

## 分区

| 想完成的任务 | 从这里开始 |
| --- | --- |
| 从零创建并安装一个 LabAPI 插件 | [LabAPI](labapi/README.md) |
| 显示屏幕提示、状态行或倒计时 | [HintServiceMeow](hsm/README.md) |
| 在 Unity 建模并导出服务器可加载的模型 | [ProjectMER](projectmer/README.md) |
| 区分编译、加载、导出和客户端问题 | [验证与排查](verification/README.md) |

## 从哪里开始

- **插件开发。** 先用 LabAPI 示例确认插件能编译、加载并收到回合事件。需要提示和 HUD 同屏时，再接入 HSM。[编写第一个插件](labapi/quickstart.md) · [添加 HSM 提示](hsm/hud.md)
- **建模。** 从一个空根节点和少量基础块开始，先验证导出文件和服务端生成，再调整光照、碰撞和细节。[在 Unity 中建模](projectmer/authoring.md) · [导出并加载模型](projectmer/export.md)

示例以 LabAPI 1.1.7、HSM V5.5.1 和 Unity 导出器 v0.2.0 为参考。服务器、游戏程序集与第三方插件的版本应按目标环境核对。各页附有公开上游参考。
