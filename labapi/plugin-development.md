# LabAPI 事件、配置与命令

- **事件与原生行为。** 从 `LabApi.Events.Handlers` 找事件，从对应 `EventArgs` 核对触发时机、可写字段和取消能力。拦截动作时用支持取消的前置事件，并检查 `IsAllowed`。只有动作真正完成后才应发放奖励或更新界面的，使用对应后置事件。需要确认原生逻辑时，查看匹配专服程序集中的事件触发点和参数使用处。访问玩家、房间和物品时优先用 `LabApi.Features.Wrappers` 中的包装器。[LabAPI 事件指南](https://github.com/northwood-studios/LabAPI/wiki/Using-C%23-Events-(P2))
- **生命周期。** 在 `Enable()` 订阅，在 `Disable()` 解除。按资源归属处理玩家离开、角色结束、回合重置及插件停用。停止定时任务，再释放它们更新的 HUD 或模型。延迟回调执行前重新确认玩家连接、角色或回合仍符合条件。对 Unity 对象和游戏状态的操作在游戏主线程执行。
- **配置。** 单文件配置可用 `Plugin<TConfig>`。给公开设置提供默认值，说明单位、有效范围和生效时机。启动后在 `LabAPI/configs` 下确认实际生成的目录和文件名。更新时兼容已有 YAML，并保留服主的设置。[LabAPI 配置示例](https://github.com/northwood-studios/LabAPI/wiki/Adding-Configurations-(P1))
- **命令。** 实现 `ICommand` 并用 `CommandHandler` 注册到需要的入口，例如 RA 或服务端控制台。命令执行时校验权限、参数和目标。控制台发送者可能没有对应的玩家对象。按 `ArraySegment<string>` 的索引或枚举读取参数，目标不明确时要求使用玩家 ID。[命令系统](https://github.com/northwood-studios/LabAPI/wiki/Commands) · [权限系统](https://github.com/northwood-studios/LabAPI/wiki/Permissions)

[LabAPI 索引](README.md) · [快速开始](quickstart.md) · [验证与排查](../verification/README.md)
