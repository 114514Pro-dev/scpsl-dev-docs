# ProjectMER 导出与服务端加载

## 导出与载入

1. 选择唯一的模型根，运行 `Tools → ProjectMER → Validate Selected Hierarchy`。修复错误并检查警告。编辑器没有该菜单时先检查包是否已加载、Unity Console 是否存在编译错误。
2. 运行 `Tools → ProjectMER → Export Selected Hierarchy…`，保存输出的 `.mer.json`。需要编辑已有模型时，可用支持导入的版本执行 `Load JSON…`，先检查警告和导入后的层级再重新导出。
3. 打开导出的 JSON，确认 `RootObjectId` 的语义、每个 `ObjectId` 唯一、可生成节点的父链能回到根且无环。再核对形状、变换、文字、灯光属性和碰撞标志。
4. 按服务端加载器实际要求安装模型。上游 `MapUtils.GetSchematicDataByName` 的目录形式为 `LabAPI/configs/ProjectMER/Schematics/<名称>/<名称>.json`。例如以 `InformationStand` 加载时，部署副本为 `Schematics/InformationStand/InformationStand.json`。测试时用该版本的管理命令加载，或从插件调用该版本公开的 `ObjectSpawner.SpawnSchematic`。后者返回的模型实例应由创建方记录，并在功能终止时通过该版本的销毁接口移除。[模型加载源码](https://github.com/Michal78900/ProjectMER/blob/master/Features/MapUtils.cs) · [生成接口源码](https://github.com/Michal78900/ProjectMER/blob/master/Features/ObjectSpawner.cs)

## 根 ID 冲突

若服务端报 `An item with the same key has already been added. Key: 0`，检查导出的 `Blocks` 是否包含与 `RootObjectId` 相同的 `ObjectId`。例如 v0.2.0 导出器会同时写入 `RootObjectId: 0` 和显式根块 `ObjectId: 0`。给多个子块设置同一个 `ParentId` 是正常的父子结构。[导出器源码](https://github.com/Michaelihc/projectmer-unity-exporter/blob/v0.2.0/Editor/ProjectMerSceneExporter.cs)

先查看目标服务端是否会预先用 `RootObjectId` 注册隐式根，再尝试创建同 ID 的块。如果符合这个条件，优先使用针对该加载器的兼容导出。也可以在部署副本中保留隐式根 ID，把显式根块改成一个未使用的正数 ID，并把它的 `ParentId` 设为隐式根 ID。原来直接挂在显式根块下面的子块改挂到新的显式根 ID。保留各块的本地变换，重查父链、其他对 ID 的引用和游戏内姿态。源文件和兼容副本分开保存。[ProjectMER 根节点生成源码](https://github.com/Michal78900/ProjectMER/blob/master/Features/Objects/SchematicObject.cs)

[ProjectMER 索引](README.md) · [Unity 建模](authoring.md) · [验证与排查](../verification/README.md#projectmer-模型)
