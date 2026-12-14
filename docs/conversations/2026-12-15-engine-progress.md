# RestArtEngine 开发进度核对（2026-12-15）

本次由用户发起整体进度核对，主聊天汇总渲染和编辑器专项审查。引擎基线为 `master` 的 `a310493`，协作资料核对起点为 `main` 的 `9309351`。两个提交均已在各自远端确认。本次仅复核和记录，未改引擎代码或样例。

## 当前阶段

Windows 上已经能从静态模型导入、布置场景、编辑材质和灯光，一直做到渲染、抓帧、读像素和检查 GPU 耗时。现阶段最影响使用的是功能组合的限制，尤其是切换后端时的设置联动、图材质与光追的兼容，以及原生 D3D12 的编辑器功能差异。

| 范围 | 已有能力 | 重要边界 |
| --- | --- | --- |
| 工程与编辑器 | 同一个程序提供工程管理器和场景编辑器。支持面板停靠、独立窗口、实例 Details、Alt 拖动复制、撤销、命令行、截图另存和定时缓存回收。 | 资产、场景、设置分别保存。Ctrl+S 保存场景和引用，Save All 还会处理资产和草稿。材质草稿与场景撤销的范围不同。 |
| 资产与场景 | Engine 挂载默认材质和六种基础网格，Content 存项目资产。OBJ、FBX 静态网格支持导入、重导、引用保护、Slot 和预览。Actor 可以覆盖各槽材质。 | OBJ 只读 UV0，FBX 最多四套。源 DCC 材质图、骨骼及动画尚未随模型迁移。 |
| 相机、灯光与阴影 | 透视和正交、场景相机操控、四视图、独立预览、五类灯光、4096² 阴影图和 4×4 PCF。 | 四视图只有激活格维护主视图的 DXR 与 GI 历史。光栅景深和渐进追踪的薄透镜景深是两条路径。 |
| 渲染架构 | 严格 D3D11、D3D11 光栅搭配 D3D12/DXR、实验性原生 D3D12。Forward 和 Deferred 已通过实际 RHI 命令执行。主场景显式声明 Pass 读写，按帧报告生效特性。 | Auto 仍选严格 11。原生 12 启动失败可按配置退回 11。缺运行时设备热切换、完整 Render Graph 编译、原生 12 的光栅景深、选中描边和旧解析光追。 |
| 材质与着色 | 有 PBR 基础。材质图采用有序节点列表和输入选择器，含贴图、命名输入、默认值、Custom HLSL、提示、编译预览、保存重开和失败保留。 | 上限 16 节点、4 个纹理采样，输出底色、粗糙度、金属度。图材质尚未打通射线命中着色。独立 NPR 管线仍属目标。 |
| GI 与反射 | 延迟光栅可选 SSGI、DDGI、软件世界体素探针。支持屏幕反射、软件画外金属反射和可选 DXR 反射。硬件路径追踪提供渐进参考和实时模式，已有相机及逐物体重投影、时空降噪和可选 ReSTIR 风格复用。 | 屏幕追踪受视野限制，体素和探针受空间精度限制。薄墙漏光、历史重置、低采样稳定性和金属反射精度仍需优化。 |
| 抗锯齿与诊断 | Off、FXAA、TAA 实时切换。自研 Frame Inspector 支持 Pass 前后资源、真实 Draw 状态和常量、像素、分层阴影与离线 `.raframe`。Profiler 与 Runtime 提供 CPU Trace、GPU 时间戳、日志和内存分类。 | 光栅 TAA 仍缺逐物体运动矢量，未接入 MSAA。Inspector 尚无逐 Draw 图像回放、像素写入历史或 Shader 单步。外部 RenderDoc 未在本轮验收。 |

当前主线以 Windows D3D11 和 D3D12 为运行范围。Vulkan、OpenGL 的接口占位不能证明已经能绘制场景。旧分支的共享后处理链和异步 RHI 记录见 11 月 26 日的[主线同步说明](../DevelopmentStatus.md)，不计入当前功能。

## 设置和画面为何可能不一致

1. **Project Settings** 已按编辑操作处理依赖。关硬件光追会取消独立硬件反射、阴影和路径追踪，仍保留 SSGI、DDGI 和软件世界 GI。切换主后端或改变原生 12 的启动回退策略会提示重启。提示区分保存前、保存后和撤回，普通即时参数不触发重启。
2. **反向操作有缺口**。在 `ProjectSettings.cpp` 中硬件开关按后端禁用，但 GI 列表仍允许选 Path tracing。本次在临时小程序里调用原版 `applyProjectRenderingEdit`，先传 `Backend` 切到 Auto 或严格 11，再传 `GiMethod` 选路径追踪。两种情况下 `hardwareEditable=false`，硬件请求却从 false 变成 true。此时严格 11 仍无法执行 DXR。该结果只验证规则，未模拟这两次界面点击。后续应区分主动选择不兼容组合和打开旧工程保留请求。
3. **图材质影响整帧**。场景扫描到可见 Actor 的有效网格分段使用接入输出的材质图时，会保留硬件请求并暂停本帧的 DXR，包括路径追踪。屏幕命中沿用图结果，世界体素回退读取固定材质参数。只在 Content 中保存一份图资产不会触发这个条件。
4. **AA 会按实际路径变化**。渐进路径追踪自行累积样本，跳过额外 AA。实时路径追踪及实际执行 DXR 镜面反射时，TAA 请求会改用 FXAA。仅用 DXR 更新世界探针时可以保留光栅 TAA。路径追踪的运动矢量能力不能推断为光栅 TAA 已具备同等能力。

## 版本与工作区

- 从实际标签 `DevLog02`（`cc68a1b`）到 `a310493` 有 171 个提交，其中 169 个非合并。以上次设置任务基线 `a28f38c` 为起点则有 84 个提交，含 1 次合并。11 月 19 日的 `b142549` 已纳入设置联动和抗锯齿，`c017ff8` 接入了原生 DXR。旧的 AA 暂停状态已结束。
- [DevLog03 底稿](../DevelopmentChanges-DevLog03.md)按正文区间 `4193f55..21f06ed` 统计，恰好也是 171 个提交。预览统计终点之后还有 `d3a6a6f` 的[材质图常量布局兼容](../tasks/2026-11-30-material-graph/v6.md)和 `a310493` 的[屏幕 DDGI 球面修复](../tasks/2026-11-23-gi-review/v16.md)。协作库已记录预览，当前没有 `DevLog03` 标签。底稿的拟发布版本为 `v0.4.0`，引擎清单、CMake 和 Windows 资源仍写 `0.2.0`。如需发版，应先明确对外版本和工程兼容标识的关系。
- 未提交的引擎差异集中于本机构建助手、FASTBuild、DXC 部署、文档和本地示例。构建助手有本机缓存验证记录，尚未在真实双机 worker 环境验收。协作库相应的构建助手资料也有本地增量。引擎运行副本中的技能和角色经 Status 核对均已同步。
- 测试从 Git 提交与固定的三个子模块单独导出。当前用户的 Sandbox、R8 测试资产、Cornell 配置和构建工具没有进入测试样本。

## 验证范围

仅在 Windows x64 使用 CMake 的 `windows-vs2022` 与 `windows-debug` 预设。本次编译通过，`ctest --test-dir build/cmake-vs2022 -C Debug --output-on-failure` 为 31/31。原生 D3D12 自测源文件 `app/NativeD3D12Smoke.cpp` 第 535 行仍有两条 C4459（width、height）。MSBuild 另有临时目录路径警告 MSB8029。

以下专项使用同一份 Debug 程序和 RTX 5060，指定后端并禁止启动回退。图形专项使用导出的 Cornell Box，材质和完整编辑器使用导出的 Sandbox。界面测试在独立桌面运行。不同专项使用各自的工作目录和临时工程，有些时段并行运行，因此不以本次耗时推算性能。

| 本次检查 | 范围与结果 |
| --- | --- |
| 双后端 Frame Inspector | 严格 11 与原生 12 的 `--inspector-self-test` 均通过。严格 11 未尝试初始化 12，原生 12 未创建 11 设备。各自捕获 5 份资源、5 次 Draw、4 个常量版本，验证错误均为 0，两份报告的 `supportsReplay` 都为 false。 |
| 项目设置 | 混合模式 `--project-settings-self-test` 通过。实际执行 192 次 DXR 派发，图形错误 0。检查了 GI 档位、独立反射、调试显示、重启提示和设置保存重载。上述反向规则缺口不在套件的断言范围内。 |
| 材质图 | 原生 12 的 `--material-graph-self-test` 通过。前向、延迟、预览、连线、HLSL 失败恢复和持久化均有覆盖。实际观察到启用图材质后 DXR 停止派发，撤销后恢复。 |
| 抗锯齿 | 原生 12 的 `--aa-self-test` 首次因 240 秒测试时限中断，延长时限后 9 项检查全部通过，实际执行 DXR，图形验证新增错误 0。192×144 几何边缘区域相对 4 倍参考图的 RGB 平均绝对误差，关闭 / FXAA / TAA 48 帧依次为 23.33 / 15.78 / 5.37。 |
| 光栅 GI | 原生 12 的 `--raster-gi-self-test --hardware-rt` 通过，共 12 组配置，图形验证错误 0。`Test-DdgiImageQuality.ps1` 和 `Test-SsgiCeilingImageQuality.ps1 -RequireDxr` 均通过，覆盖天花板、地板、球面和墙面互染。 |
| 软件世界 GI | 严格 11 的 `--world-gi-self-test --no-hardware-rt` 通过，图形验证错误 0。供光墙可见像素为 0，仍能测到颜色传递。相邻球倒影命中 941/941，误中 0。远墙命中 4721/4721，预期范围外还有 82 个变化像素。 |
| 路径追踪 | 混合后端的 `--gi-self-test --path-tracing` 通过，报告列出 24 项检查、1117 次硬件派发、0 个图形验证错误，覆盖渐进收敛、实时更新、颜色互染、材质与场景变更、重编译回退和视口偏移。 |
| 软件屏幕 GI | 在导出样例的另一个副本中按 v16 设置 1281×721、FXAA、3.61 倍漫反射、30³ 探针、32 射线、0.89 迟滞。严格 11 的 `--software-gi-self-test --no-hardware-rt` 和 `Test-SoftwareGiResponsiveness.py --baseline … --check` 通过。对比 DevLog03 留存的旧采集，第 1 帧和第 64 帧球底 13×13 邻域最大亮度缺口由 23.64 和 24.00 降至 2.14 和 1.79。新采集的 48 张 BMP 与 v16 修复后同参数样本逐一哈希相同。 |
| 完整编辑器 | 严格 11 的 `--editor-self-test` 返回 1。实例 Details、Alt 拖动复制、Slot 与悬停描边、导入重导、独立保存与诊断均通过。独立桌面上的 Content 浮窗可见且未最小化，系统前台句柄为空，`app/EditorSmoke.cpp` 第 4131 行在跨窗口拖拽前停止。该拖拽和后续的重新停靠、底栏、灯光及相机交互仍待在可用前台桌面验收。不能据此认定普通用户操作也会失败。 |

旧的 Cornell 编辑器自测日志停在 Asset Details 切换场景。该用例固定请求 `Scenes/Default.rascene`，应使用带这个文件的 Sandbox。本次使用干净的 Sandbox 副本，已越过该断言。复测原生拖放时保留前台检查，避免测试窗口争用用户桌面。

历史性能数据只作特定条件的前后对照。[软件世界 GI 与帧时间专项](../tasks/2026-11-23-gi-review/v13.md)中，RTX 5060、D3D12 Debug、固定 Cornell 小场景关闭 VSync 时，编辑器帧间隔 P95 从 15.36 ms 降至 4.60 ms。开 VSync 时受当时 32 Hz 桌面合成限制，两次均约 32 FPS。不能推算为其他工程的帧率。

## 建议的后续顺序

| 优先项 | 原因与可复核的目标 |
| --- | --- |
| 设置与诊断对齐 | 先覆盖「先选后端，再选 GI」及反向操作。保存重开时保留合法请求，界面明确说明当前为何没有执行。 |
| 图材质和 DXR | 让已有材质编辑工作流能用于光追。用同一物体、同一材质比较 Forward、Deferred 和射线命中结果，记录每种不支持节点的降级原因。 |
| 原生 12 与捕获 | 补齐影响日常编辑的选中描边和景深，扩展 Inspector 的资源读写追踪。逐 Draw 回放另需命令和资源版本记录。 |
| GI 质量与性能 | 继续[实时 GI 任务](../tasks/2026-11-23-gi-review/README.md)，以渐进参考核对画面切换时的能量、低采样运动残影、镜面清晰度和 GPU 成本。 |

以上是核对后的建议，不构成新任务立项。

## 证据与文档差异

- 引擎源码均按 `a310493` 核对。设置见 `include/RestArtEngine/Editor/ProjectSettingsRules.h`、`src/Editor/ProjectSettings.cpp` 和 `tests/ProjectSettingsTests.cpp`。图材质和 GI 的条件见 `src/Renderer/SceneRenderer.cpp` 第 2056–2116、2371 行，场景保存见 `src/Editor/SceneEditor.cpp` 第 439–482 行。
- 引擎 `README.md` 仍称原生 12 未接入 DXR、没有纹理采样。`docs/Architecture.md`、`docs/RenderingDevelopment.md` 的旧 GI 段落落后于重投影和软件 GI 实现。`docs/RenderBackends.md` 与 `docs/EditorGuide.md` 对关闭硬件时取消 GI 的描述范围偏大。请结合 `docs/GlobalIllumination.md`、`docs/AntiAliasing.md`、`docs/Diagnostics.md` 和上述源码判断。公开说明未在本次核对中改写。
- 历史交付边界见[设置联动](../tasks/2026-11-19-project-settings-links/v3.md)、[原生诊断工具](../tasks/2026-11-18-native-inspector/v5.md)和[材质图](../tasks/2026-11-30-material-graph/README.md)。本机引擎的 `artifacts/progress-20261215/` 保留构建日志、专项报告、两份离线抓帧包和可切换 GI 与 AA 画面的 `RAEngine-Progress.html`。协作库只同步本文和进度索引。
