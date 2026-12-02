# 本地开发

## 代码入口

| 目录 | 内容 |
| --- | --- |
| `prototype/` | Godot 战斗、英雄与技能、关卡、怪群渲染、寻路、联机和验证脚本 |
| `prototype/native/` | 可选的 Windows x64 C++ GDExtension 源码和 CMake 配置 |
| `lobby/` | Electron 主进程、IPC 和项目自己的大厅适配。界面依赖原协作工程及其构建工具 |
| `game/` | 早期 Godot 样板 TIDEBREAK |
| `art/` | 项目编写的素材处理和音效生成脚本 |

## 在自己电脑上定位安装目录

1. 在 Windows 找到你已经安装的英雄联盟游戏文件夹。可以从启动入口的「打开文件所在的位置」开始，再核对游戏本体的位置。Riot 启动器和游戏本体也可能位于不同目录。
2. 如果要运行仓库中已有的本地资源清点脚本，先确认你有权限读取和使用相关内容，再把 PowerShell 当前会话的 `LEAGUE_INSTALL_DIR` 设为游戏本体目录。示例中的路径需要换成自己的实际路径。

   ```powershell
   $env:LEAGUE_INSTALL_DIR = 'D:\Games\League of Legends'
   ```

3. 原生安装文件和 Godot 的运行资源格式不同。项目实际需要的相对路径由 `prototype/` 和 `game/` 下的 `res://` 引用决定。优先用自制或可再分发的替代资源，把本地资源和私有配置留在 Git 之外。普通客户端安装不一定有旧版本活动的全部内容，也不会自动生成项目使用的 JSON 配置和 GLB 模型。
4. 使用 Godot 4.6.2 打开 `prototype/project.godot`。补齐项目依赖后，在编辑器运行主场景。碰到缺少文件时，查编辑器输出里的 `res://` 路径。当前主战斗入口会读取 `opening-config.json`、`stage8-config.json`、`boss21-config.json` 等本地配置。
5. 需要构建 Windows 原生扩展时，按 `prototype/native/CMakeLists.txt` 准备兼容的 Godot C++ 绑定、CMake 和编译器，再检查 `swarm_native.gdextension` 的 DLL 目标路径。部分已有 Python 工具另需 Python 包、工具源码或本地参考数据，依赖记录在各脚本的 import 和路径定义中。

准备大厅时，还需从有权访问的协作源取得其源码和资源，或实现自己的大厅。可以直接从 Godot 的战斗入口开始开发。

请保留第三方许可证。提交改动前，检查 `git status --short`，避免提交本地素材、游戏数据、存档或私人配置。
