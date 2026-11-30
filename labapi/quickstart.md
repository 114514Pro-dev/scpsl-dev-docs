# LabAPI 快速开始

## 准备项目与程序集

先确定目标专服版本。游戏引用从该专服的 `SCPSL_Data/Managed` 取得。LabAPI 可引用同版本的 `LabApi.dll`，也可使用对应版本的 `Northwood.LabAPI` NuGet 包。SDK 版本、C# 语言版本和运行目标框架分别配置。下面的项目以 LabAPI 1.1.7 和支持 .NET Framework 4.8 的专服为例。升级时核对服务器的目标框架、API 签名与实际游戏行为。[LabAPI 项目创建指南](https://github.com/northwood-studios/LabAPI/wiki/Creating-the-Project)

建立类库，把以下内容保存为 `ExamplePlugin.csproj`。后续使用 Unity、Mirror 或命令参数中的原生类型时，按需从同一目录添加 `UnityEngine.CoreModule.dll`、`Mirror.dll`、`Assembly-CSharp-firstpass.dll` 或 `CommandSystem.Core.dll` 等引用。

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net48</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <Reference Include="LabApi"
               HintPath="$(ScpslManaged)/LabApi.dll" Private="false" />
    <Reference Include="Assembly-CSharp"
               HintPath="$(ScpslManaged)/Assembly-CSharp.dll" Private="false" />
  </ItemGroup>
</Project>
```

保存以下示例为 `ExamplePlugin.cs`。回合开始时，它向已就绪玩家发送一条简短的原生提示。

```csharp
using System;
using LabApi.Events.Handlers;
using LabApi.Features.Console;
using LabApi.Features.Wrappers;
using LabApi.Loader.Features.Plugins;

public sealed class ExamplePlugin : Plugin
{
    public override string Name => "ExamplePlugin";
    public override string Description => "Shows a round-start message.";
    public override string Author => "Example";
    public override Version Version { get; } = new Version(1, 0, 0);
    public override Version RequiredApiVersion { get; } = new Version(1, 1, 7);

    public override void Enable()
    {
        ServerEvents.RoundStarted += OnRoundStarted;
        Logger.Info("ExamplePlugin enabled.");
    }

    public override void Disable()
    {
        ServerEvents.RoundStarted -= OnRoundStarted;
    }

    private static void OnRoundStarted()
    {
        foreach (Player player in Player.ReadyList)
            player.SendHint("回合已开始", 3f);
    }
}
```

在 PowerShell 中构建，路径换成目标专服的实际位置。

```powershell
dotnet build ExamplePlugin.csproj -c Release '-p:ScpslManaged=C:/Servers/SCPSL/SCPSL_Data/Managed'
```

## 安装与确认加载

LabAPI 的常见根目录在 Windows 上为 `%APPDATA%\SCP Secret Laboratory\LabAPI`，Linux 上为 `~/.config/SCP Secret Laboratory/LabAPI`。根据当前实例加载范围，把插件 DLL 放入 `plugins/<port>` 或 `plugins/global`，普通依赖库放入对应的 `dependencies/<port>` 或 `dependencies/global`。HSM、ProjectMER 这类也需要由 LabAPI 启用的插件放在插件目录。每个进程只加载一份同名程序集，游戏自带的 DLL 由专服提供。重启隔离测试服后，从本次启动日志确认插件版本、启用结果和依赖解析情况。[LabAPI 插件安装指南](https://github.com/northwood-studios/LabAPI/wiki/Installing-Plugins)

[LabAPI 索引](README.md) · [事件、配置与命令](plugin-development.md) · [接入 HSM](../hsm/hud.md)
