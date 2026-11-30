# HintServiceMeow

HintServiceMeow（HSM）组合并排布发送给玩家的屏幕文字。已有多个 HUD 插件的服务器，可先核对它们的显示区域和刷新频率。

## 选择提示方式

| 使用场景 | 接口 |
| --- | --- |
| 单条简单提示 | LabAPI `Player.SendHint(text, duration)` |
| 与其他 HSM 内容同屏的短提示 | `PlayerDisplay.ShowHint(hint, duration)` |
| 持续 HUD、状态行或倒计时 | `AddHint` 一次，更新该实例的 `Text`，结束时 `RemoveHint` |
| 内容可在指定范围内避让 | `DynamicHint`，设置首选坐标、边界和无可用位置时的行为 |

引用配置、临时提示、持续 HUD、位置和清理见 [安装 HSM 并编写提示](hud.md)。

[返回总索引](../README.md) · [验证与排查](../verification/README.md)
