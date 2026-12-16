# Windows 构建助手与 FASTBuild

2026-12-16 已将引擎提交 `9148bf0` 推送到 `origin/master`，远端提交与验证过的源码一致。历史版本的提交状态按当次进度保留。

从引擎根目录运行 `scripts/Build.ps1`，命令示例见引擎 README 的构建章节。正常构建的日志在本机 `artifacts/build-assistant/`。

| 版本 | 结果 |
| --- | --- |
| [v1 本机构建](v1.md) | Premake、CMake、并行编译、耗时报告、DXC 配对部署与失败保护 |
| [v2 FASTBuild](v2.md) | 对象缓存、依赖失效和无远端节点时的本机执行 |
| [v3 跨版本复现](v3.md) | 更换 PowerShell 版本会多执行一次工程生成 |
| [v4 提交与验收](v4.md) | 固定排序后双向切换通过。CMake Debug 和 Release 各 31/31，FASTBuild Debug 重建命中 67/67 |

真实双机作业与加速比待验收。详见[构建经验](../../experience/BuildAcceleration.md)和[历史方案](../../design/build-acceleration.md)。
