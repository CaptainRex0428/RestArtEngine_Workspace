# 引擎进度与下一轮取舍（2026-12-31）

以下为实施前的核对记录。核对阶段没有改动引擎代码、测试脚本和用户工程。随后按用户指定范围开始[计划的第一轮](../design/EnginePlan-2026-12-31.md)，当前工作区结果见[开发进度](../DevelopmentStatus.md)。

## 基线

引擎 `master` 为 `9148bf0`，协作库更新前 `main` 为 `56a72b6`，分别与远端同名分支一致。12 月 16 日以来未发现新主线提交。自实际标签 `DevLog02`（`cc68a1b`）起有 189 个引擎提交，含两次合并。远端未见 DevLog03 标签。工作目录仍有 Sandbox、R8 与 Cornell 的本地试验，不计入主线。运行中的 20 份技能和角色文件与协作库清单一致。

当前定位是 Windows 静态场景编辑器与实时渲染开发环境。已有场景、资产和诊断工作流，尚缺通用组件、父子层级、骨骼动画、Prefab 和跨平台运行路径。后续计划以渲染与调试为主。

## 能力和边界

| 领域 | 已在引擎中找到 | 下一步判断依据 |
| --- | --- | --- |
| 场景和编辑器 | 场景、灯光、相机、Content 与引擎只读资产、实例材质槽、撤销、独立保存。Ctrl+S 校验引用并保存场景，Save All 分步处理其他脏数据 | `SceneEditor.cpp` 的 `saveScene` 与 `saveAll`。改名还不能撤销，普通场景保存不更新 GPU 缩略图。跨窗流程缺完整桌面验收 |
| 工程后端与 RHI | 严格 11、11 主设备配 DXR、独立 12 配可选原生 DXR。Auto 当前选择严格 11。后端重启提示区分当前、已保存与草稿状态 | [设置联动](../tasks/2026-12-15-project-settings/README.md)和[原生后端](../design/NativeD3D12Backend.md)。原生 12 仍属实验，未支持设备热切、设备丢失恢复、旧解析光追和 GPU 裁剪计数 |
| 场景渲染图 | `compileRenderGraph` 编译依赖、版本、使用区间与执行顺序，执行器可在降级后修正实际图 | `SceneRenderer.cpp` 与 `Pipelines/ScenePipeline.cpp`。底层资源状态转换和同步仍由后端负责，上传、UI、呈现和内部 DXR 命令没有全部进入场景图 |
| 原生诊断 | CPU Trace、日志和内存、GPU Pass 时间戳、Draw 绑定及常量、指定边界冻结、离线帧包和版本导航 | [Inspector 验收](../tasks/2026-12-15-inspector-graph/v4.md)。选择 Draw 没有该 Draw 独立图片，未实现完整回放、像素写入历史、Shader 单步或全部队列计时 |
| 材质与资产 | OBJ/FBX、多槽与四套 UV。材质图有命名输入、贴图、Custom HLSL 和失败保留，兼容图接入射线主次命中 | [光栅材质](../tasks/2026-11-30-material-graph/README.md)与[射线命中](../tasks/2026-12-15-dxr-graph-materials/README.md)。16 节点、4 次贴图采样。图片由图编辑器导入并按相对路径引用。尚无独立纹理资产、材质继承或 NPR 体系 |
| 光照与最终画面 | SSGI、DDGI、软件世界探针、混合 GI、渐进及实时路径追踪，支持低样本重建、景深、选中描边、FXAA 和光栅 TAA | [GI 进度](../design/RealtimeGiOptions.md)。实时路径追踪可以按物体重投影，光栅 TAA 仍依赖相机重投影与历史重置。部分中间图已用 HDR，场景色仍为 RGBA8 显示域 |
| 构建 | Premake、CMake、FASTBuild 共用入口，增量部署配对 DXC 文件，跨 PowerShell 版本稳定生成 | [验收](../tasks/2026-11-30-build-assistant/v4.md)。本机对象缓存验证通过，真实多机分发待测。对象缓存不覆盖运行时 Shader 编译 |

## 证据复查

本轮核对历史产物和源码，未重新编译或启动 GPU 自测。

- 最终提交 `9148bf0` 的 Git 树与本机发布证据 `e36abf02` 一致。Debug 与 Release 的构建日志均为零警告、零错误，分别核到 31 项 CTest 通过。FASTBuild Debug 冷缓存写入 67 个对象，强制重建命中 67 个。
- [渲染集成](../tasks/2026-12-15-rendering-integration/v4.md)来自 `3eb61e6`。该提交到 `9148bf0` 只修改构建、说明、工具及忽略配置。核对本机 `artifacts/rendering-five-20261215/SHA256SUMS.txt` 中 1,431 条，内容均匹配。`verification.json` 包含 Debug 45 项、Release 13 项，全部记录为通过。混合模式的主设备为 11，符合设计。4 项没有单列图形错误计数，缺值未当零处理。
- [千万三角形实测](../tasks/2026-12-15-rendering-integration/v5.md)中，RTX 5060、1080p、静态场景、混合后端实时 GI，三次 Release 同步帧中位为 15.51–15.63 ms。区间从 CPU 提交到 GPU 完成，不含 UI 和呈现。原生 12 仍被 `MinimalApp.cpp` 的 D3D11 读回条件排除。复杂材质和运动场景尚无可比数据。
- [粗糙金属反射](../tasks/2026-12-15-metal-reflections/v7.md)对照中，11 档 DXR 平均显示误差下降约 66%，但合成开销与阈值附近的中心漂移增加。[24 个 FXC 入口](../tasks/2026-12-15-shader-build-cost/v2.md)的独立 /O3 编译总耗时减少 82.6%，/Od 仍有 135 条 X4000。两项都不能直接推算日常编辑帧率。

## 离线帧包复核

本轮按 `FrameCaptureArchive.cpp` 的 v1 容器布局读取本机 18 个样本，核对各包的 SHA-256、元数据、载荷数量、每段长度及文件结尾。17 份使用 v3 元数据，1 份使用 v2，共 79 个图像载荷。仅在同包、同 Pass、同逻辑资源、同层、同格式和同尺寸下配对 Before 与 After。7 份帧包可直接得到 9 对，其余 11 份按单图处理。原始字节任一通道不同就计入变化，深度和半浮点数据的位差不代表可见误差。

| 样本 | 资源 | 变化像素 / 总数 |
| --- | --- | --- |
| `depth-of-field` | SceneColor v1 → v2 | 7,128 / 65,536 |
| `selection-composite` | SceneColor v2 → v3 | 644 / 65,536 |
| `path-resolve` | SceneColor v1 → v2 | 17,411 / 65,536 |
| `forward-load-store`、`realtime-forward` | 每包各一对 SceneColor 和一对 Depth | 四对各 16,931 / 65,536 |
| `probe-versions` | 9,216 × 32 的半浮点探针历史 | 8,192 / 294,912 |
| `ssgi-versions` | 半浮点屏幕历史 | 16,750 / 65,536 |

本机统计在 `artifacts/progress-20261231/pairs.json`。这些数字只用于同批固定输入，不能作为不同驱动下重新渲染的精确阈值。对照样本的分析未改变原生面板。实际 UI 仍在 `DiagnosticsPanel.cpp` 单图浏览，读回限制见[诊断经验](../experience/NativeDiagnostics.md)。

## 为什么先补验收和渲染诊断

后端启动脚本仍依赖已删除的 `RayTracing_Simple`。公开文档 `Architecture.md`、`EngineDistribution.md`、`RenderBackends.md` 也有旧引用。此处通过 Git 树和脚本检查确认，未运行缺少样例的脚本。另一项独立问题是 `a310493` 与 `3eb61e6` 的编辑器完整测试都在 52 项通过后停在 Content 获得前台焦点的断言，说明跨窗交互与后续未运行项目仍需验收。两者均不能由 CTest 通过代替。

新增渲染效果前先让现有帧包可对照，并取得三种模式的性能数据。相比直接实现全量 GPU 回放，同阶段差分已有真实输入，能够先定位变化阶段，且不依赖完整的命令记录。外部 RenderDoc 抓帧尚未实测。后续由可复现的画面问题或性能数据决定首个优化项，再推进逐 Draw 局部快照、线性 HDR 和 NPR 试点。

此次仅同步协作库的进度与方案。协作提交由本页 Git 历史追溯，工程实现尚未开始。
