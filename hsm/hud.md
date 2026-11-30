# HSM 安装与 HUD 开发

## 安装与构建

选用和目标服务器匹配的 HSM LabAPI 构建。以 V5.5.1 为例，把发行包的 `HintServiceMeow-LabAPI.dll` 放入生效的插件目录，并把匹配的 `0Harmony.dll` 放到相应的依赖目录。编译项目添加 HSM 引用，部署时由服务器提供 HSM。[HSM V5.5.1 发行包](https://github.com/MeowServer/HintServiceMeow/releases/tag/V5.5.1) · [核心 API](https://github.com/MeowServer/HintServiceMeow/blob/V5.5.1/Docs/SimplifiedChinese/CoreFeatures.md)

在项目的 `ItemGroup` 中增加以下引用。示例从 `ReferenceHub` 获取显示对象，因此也引用目标专服的 Mirror 和 Unity 核心程序集。

```xml
<Reference Include="HintServiceMeow"
           HintPath="$(HintServiceMeowPath)" Private="false" />
<Reference Include="Mirror"
           HintPath="$(ScpslManaged)/Mirror.dll" Private="false" />
<Reference Include="UnityEngine.CoreModule"
           HintPath="$(ScpslManaged)/UnityEngine.CoreModule.dll" Private="false" />
```

以下类演示临时提示和持续状态行。可在 [LabAPI 快速开始](../labapi/quickstart.md) 的回合事件方法里将原生提示替换为 `PlayerStatusLine.ShowNotice(player)`。持续状态行由调用方为每位需要显示的玩家创建一次，保存实例，调用 `SetText` 更新，并在功能结束、玩家离开、回合清理或停用时调用 `Dispose()`。

```csharp
using System;
using HintServiceMeow.Core.Enum;
using HintServiceMeow.Core.Models.Hints;
using HintServiceMeow.Core.Utilities;
using LabApi.Features.Wrappers;

public sealed class PlayerStatusLine : IDisposable
{
    private const string Group = "ExamplePlugin.Hud";
    private readonly PlayerDisplay _display;
    private readonly Hint _hint;

    public PlayerStatusLine(Player player)
    {
        _display = PlayerDisplay.Get(player.ReferenceHub);
        _hint = new Hint
        {
            Id = "ExamplePlugin.Status",
            Text = "已就绪",
            FontSize = 22,
            YCoordinate = 830f,
            Alignment = HintAlignment.Center,
            YCoordinateAlign = HintVerticalAlign.Top
        };
        _display.AddHint(_hint, Group);
    }

    public void SetText(string text)
    {
        if (_hint.Text != text)
            _hint.Text = text;
    }

    public void Dispose() => _display.RemoveHint(_hint, Group);

    public static void ShowNotice(Player player)
    {
        var notice = new Hint
        {
            Text = "回合已开始",
            FontSize = 24,
            YCoordinate = 680f
        };
        PlayerDisplay.Get(player.ReferenceHub).ShowHint(notice, 3f);
    }
}
```

为示例保留原来的专服程序集路径，并在构建命令末尾加入 HSM 的实际路径。

```powershell
dotnet build ExamplePlugin.csproj -c Release `
  '-p:ScpslManaged=C:/Servers/SCPSL/SCPSL_Data/Managed' `
  '-p:HintServiceMeowPath=C:/Dependencies/HintServiceMeow-LabAPI.dll'
```

## 布局与清理

- **归属。** 用带插件名前缀的组名与 ID 区分界面条目。同一玩家的一条持续状态复用同一个对象。清理时移除自己持有的条目。需要提前取消的短提示也要记录实例，并从添加时使用的组移除。
- **刷新。** 状态变化时更新文字。秒级倒计时可用单调计时源计算剩余时间，在显示秒数变化时才重写文本。使用带自动移除的短提示接口时，重复通知应明确采用独立提示或主动替换旧提示，避免旧计时器清掉新内容。
- **排版。** `XCoordinate` 控制水平偏移，`YCoordinate` 越大通常越靠下，`YCoordinateAlign` 决定垂直锚点。示例数值仅供初次定位。用常见分辨率、不同 UI 缩放和多提示同屏测试位置与行距。玩家昵称等外部文本进入富文本前，先处理尖括号等标记字符。
- **可选接入。** 如果 HSM 是可选功能，把 HSM 类型和调用放在可延迟加载的实现中，启动时检测依赖并决定禁用布局或回退到短时原生提示。原生提示与 HSM 同屏的行为应按所装 HSM 版本实测。

[HSM 索引](README.md) · [验证与排查](../verification/README.md#hsm-提示)
