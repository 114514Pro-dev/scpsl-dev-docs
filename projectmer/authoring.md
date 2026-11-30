# 用 Unity 为 ProjectMER 建模

服务端使用目标版本的 LabAPI 版 ProjectMER。作者端在 Unity 2021.3 或更高版本中安装兼容的 Project MER Unity Exporter。可通过 Package Manager 的 Git URL 安装并固定标签，示例为 `https://github.com/Michaelihc/projectmer-unity-exporter.git#v0.2.0`。已有 Unity 项目先检查 `Packages/manifest.json`，以项目锁定版本为准。[ProjectMER 服务端安装](https://github.com/Michal78900/ProjectMER#installation) · [Unity 导出器](https://github.com/Michaelihc/projectmer-unity-exporter)

以一个信息牌为例，创建空根节点 `InformationStand`，把原点放在牌子底部的预期落点。根的本地位置与旋转设为零，缩放设为一。子节点使用本地变换，模型设计尺寸写在子节点上。

```text
InformationStand
├── Frame       Cube，主轮廓，按需要开启碰撞
├── Accent      Cube，边缘装饰
├── Caption     Text 类型导出元数据
└── FillLight   Point Light
```

- **几何与材质。** 常用对象是 Unity 自带的 Cube、Sphere、Capsule、Cylinder、Plane、Quad，以及空节点、受支持的灯光和导出器文字块。导入的 FBX、OBJ、GLB 可作建模参考。导出时用游戏支持的基础形状重建轮廓。基础块通常只有单一颜色，贴图、自定义着色器、Unity 脚本和动画片段需用游戏支持的运行时方式另行实现。
- **元数据。** 自动识别失效时，通过 `Export Metadata` 显式设置 `Block Kind`。留 `Object Id = -1` 由导出器分配。需要引用特定节点时使用稳定的唯一正数 ID，并检查复制节点后的重号。运行时要移动的部件检查 `Static` 设置。
- **碰撞与灯光。** 用 `Collidable` 给行走面和阻挡面启用碰撞，并检查导出的 `PrimitiveFlags`。Unity Collider 只说明编辑器里的设置。灯光核对类型、颜色、强度、范围和父节点。用游戏客户端从正面、侧面、近处和远处检查亮度与遮挡。
- **对象预算。** 先用主要形状表达轮廓，再按观看距离增加细节。试验场景中记录块数、网络对象数、活动灯光和同时移动的部件。通过客户端观察卡顿与同步，再决定哪些细节合并或删减。

[ProjectMER 索引](README.md) · [导出与服务端加载](export.md)
