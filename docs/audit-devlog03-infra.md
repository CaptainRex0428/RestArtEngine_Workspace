# DevLog03 审计：D3D12 性能、诊断、Rider 工具链与构建助手

> 只读审计记录，仅本地，不提交、不发布。审计对象是提交历史与未提交工作区的分层，不是运行结果。
> 审计日期：2026-11-30（Asia/Shanghai）。审计窗口：2026-11-24～2026-11-30。当前 HEAD：`9aa4e87`（2026-11-30 01:38:57 +0800）。
> 证据等级沿用 [ZhihuSeries](ZhihuSeries.md) §3.4：A＝本轮亲自运行并观察，B＝代码/文档/历史运行记录存在但本轮未运行，C＝计划或推测。
> **本轮没有构建、没有运行引擎、没有截图、没有改任何被跟踪文件。所以本文所有数字都是 B；写进正文的“现在能”必须先在 DevLog03 终点重跑升 A。** 未提交的工作区改动只作线索，不算已验证实现。

## 0. 口径与一句话结论

| 项 | 值 |
| --- | --- |
| 审计对象 | 已提交 7 个：`027b45a`、`c7ffd4f`、`5243f64`、`bb44eb3`、`dcb2aad`、`51cb90c`、`360808d`；未提交：构建助手整套（见 §1.3） |
| 区间起点 | `8f7dd2c`（2026-11-23，远端基线；Rider 任务 v1/v2 的验证基线）；11-24～11-26 属主线对齐期 |
| 运行时性能读数区间 | 基线 `0131419`（2026-11-29 13:12:57）→ 终点 `0058576`（2026-11-29 13:47:40），共 6 个提交 |
| 工作区状态 | 构建系统改动全部未提交（`CMakeLists.txt`、`CMakePresets.json`、`RestArtEngine.lua`、`scripts/Copy-DxcRuntime.ps1`、`README.md` 已修改；`cmake/`、`scripts/Build.ps1` 等未跟踪）；另有其他任务的工程/资产与并发编辑改动（审计期间仍在变化），不属于本审计 |
| 本轮读过的快照 | `git log/show/diff`、`git rev-list/cat-file`、`git status`；`local/docs/DevelopmentStatus.md` 顶部段落、构建助手任务 v1/v2、`design/build-acceleration*.md`、`experience/BuildAcceleration.md`、`docs/Diagnostics.md`、`docs/RenderBackends.md`、`docs/RenderingDevelopment.md`、GI 审查 v13、Rider 任务 v1/v2；`artifacts/` 与 `build/` 下的 report.json、fastbuild-report.json、performance.json、CTest 日志 |

**一句话结论**：真正能给读者看的性能数字只有一组——同一 Cornell 机位、Debug 原生 D3D12、关闭 VSync 时应用帧从 **76.73 FPS 到 467.66 FPS**（中位帧间隔 12.93→1.89 ms，P95 15.36→4.60 ms），以及软件世界 GI 专项 **0.801→0.071 ms**；但它们是 `0131419→0058576` 的**累计区间**结果（帧提交重叠 + 探针复用 + 呈现测量口径一起改），不能拆给单个提交。诊断侧新增的是**测量口径**（VSync 持久化、`--vsync/--no-vsync`、桌面合成频率、FPS 的 `(VSync)` 标注），不是渲染能力。构建助手的 **67 次缓存命中、24.314→5.160 s、CTest 31/31** 全部来自未提交工作区，HEAD 上不存在；文章里最多一段工具链旁白，且必须先说明“未提交/无双机”。

### 证据总判定

| 断言 | 当前等级 | 说明 |
| --- | --- | --- |
| 原生 D3D12 双提交槽、常量 256 B 切片、split-pass 附件保留与 UI 纹理 ID 保留在 HEAD | **B（源码确认）** | `bb44eb3`、`51cb90c` diff；`docs/RenderBackends.md:57` 是公开契约 |
| 帧率 32.01→32.00 FPS（VSync on）、76.73→467.66 FPS（VSync off）、中位/P95、桌面合成 32 Hz | **B（历史运行记录）** | `tasks/2026-11-23-gi-review/v13.md` + `artifacts/gi-review/mirror-frametime/performance.json`；区间累计、Debug、单场景 |
| 软件世界 GI 纯间接漫反射 0.801→0.071 ms（20 个稳态 GPU 样本中位数） | **B（历史运行记录）** | v13；320×192 专项、基线 `0131419`、终点含 `dcb2aad`/`0058576` |
| 静态世界复用后每帧省 864,000 条 DDA 射线 | **B（文档+源码）** | `docs/GlobalIllumination.md:185`；30³ 探针 × 32 射线 |
| `--vsync/--no-vsync`、VSync 持久化、控制台呈现/合成率输出 | **B（源码确认）** | `5243f64`、`360808d`；`docs/Diagnostics.md:13` 已有测量命令 |
| FASTBuild 冷 24.314 s / 热 5.160 s / 67 命中 / CTest 31/31 | **B（历史运行 + 原始 JSON）** | 构建助手 v2 + `artifacts/build-assistant/`；**实现与入口全部未提交** |
| Rider `027b45a`：vswhere 找 VS 2022 工具链、Debug x64 0 错误 | **B（历史运行记录）** | `027b45a` 已提交；运行证据只在 Rider 任务 v1/v2 文档 |
| 本轮对以上任一数字重跑并观察 | **无 A** | 升 A 清单见 §5.2 |

## 1. 逐提交表与工作区分层

### 1.1 已提交（7 个，按时间）

类型缩写：**功**＝运行时功能，**修**＝修复，**诊**＝诊断/测量口径，**构**＝构建/工具链，**并**＝分支合并；“是否被替代”只描述语义，被后续扩展但仍保留可选项的不算替代。

| 提交 | 日期 | 类型 | 一句话变化 | 被替代/后续状态 |
| --- | --- | --- | --- | --- |
| `027b45a` | 11-26 20:01 | 构 | Premake vs2022 入口调用 `scripts/Generate-RiderToolset.ps1`：用 `vswhere` 找同时具备 MSBuild + VC 工具（v143）的 VS 2022，把 64 位 MSBuild 路径写进 solution 层 `RestArtEngine.sln.DotSettings`（该文件被 gitignore，模板入库）；找不到只警告、不中断生成 | 否；取代“在 Rider 个人层手选 MSBuild”的做法。生成物是机器本地层，个人层仍可覆盖 |
| `c7ffd4f` | 11-27 19:25 | 并 | Merge `origin/master`；实际内容只有 `6e7e017`（`app/EditorSmoke.cpp` +41/−3：`forceForegroundWindow` 的 `AttachThreadInput` + `SwitchToThisWindow` 兜底、`TwoSidedSerialization` 夹具清理） | 否。**注意前提修正见 §1.2** |
| `5243f64` | 11-29 13:30 | 诊 | VSync 写入 `UiPreferences`（`vsync=on/off`，用户偏好文件）并在勾选时保存；新增 `--vsync/--no-vsync` 单次覆盖；trace 结束时打印 VSync 状态、场景目标尺寸、最近一帧 GPU 总/分 Pass 耗时；`Diagnostics.md` 增一段帧率测量说明 | 部分被 `360808d` 扩展（同一段控制台输出继续加 viewport/合成率）；旧“每次启动默认 VSync、不保存”的行为被取代 |
| `bb44eb3` | 11-29 13:33 | 功/修 | 原生 D3D12 主队列改双提交槽（`maxFramesInFlight=2`，每槽独立 allocator/list/fence/owner 列表），`beginFrame` 只等两帧前自己那一槽，Present 不再同步等待；绘制常量改 64 KiB 上传页内 256 B 对齐切片（不再每次 `writeBuffer` 新建上传资源）；ImGui 主/副绘制按实际 TexID 收集纹理，只有分离平台窗口才等主队列，`finishUiFrame(renderedMain)` 统一提交与退休；`docs/RenderBackends.md` 的“同步 fence、无异步多帧并行”整句被替换 | 被 `51cb90c` 修正（异步化暴露的附件/描述符所有权缺失）；旧的单 allocator + 多处全量 fence 等待模型被取代 |
| `dcb2aad` | 11-29 13:35 | 功 | 静态世界软件探针复用：管线新增 `worldProbeAtlasCached`，达到角度采样预算（L1 512/L2 1024 方向）且迟滞>0 后跳过 `ProbeRayTrace`/`ProbeUpdate`，合成与 debug overlay 改读 `ProbeHistory`；世界 GI 下改 `indirectDiffuseIntensity` 只改显示、不再触发重采样；首个版本按“连续稳定 16 帧”冻结；`docs/GlobalIllumination.md` 记录每帧省 864,000 条 DDA 射线；smoke 增加稳态 GPU 中位数 | 机制保留；冻结门槛/收敛判断被 `0058576` 改为“与迟滞相符的样本数并保留稳态间接光”，图集重建后的重启被 `870667a` 补；v13 测的是修正后的 `0058576` |
| `51cb90c` | 11-29 13:37 | 修 | 修 `bb44eb3` 的两处所有权缺口：① 直视提交把活动 Pass 劈成两个命令列表时，新列表独立 retain 颜色/深度/读附件与 Pass 表；② 缓存的 ImGui TexID 在分离窗口里可能跨主队列 flush 存活，`prepareUi` 取出时重新登记 `uiBorrowedTextures`；`D3D12RhiTests` 增加“缓存平台 SRV 跨主队列交接”用例 | 否；它是异步提交的安全前提 |
| `360808d` | 11-29 13:39 | 诊 | 控制台呈现行补 viewport 尺寸与 `DwmGetCompositionTimingInfo` 的 `rateCompose`（“Desktop composition: N Hz”）；编辑器 FPS 读数追加 ` (VSync)`；VSync 勾选框加 tooltip | 否；扩展 `5243f64` 的输出。**未同步更新公开文档**（见 §3.4） |

命令核对（只读）：

```text
git log --first-parent --oneline -35
git rev-list --count 5243f64..0058576        → 6
git show --stat bb44eb3 51cb90c dcb2aad 360808d 5243f64 027b45a
git log -1 --pretty='%ad' --date=iso 0131419 → 2026-11-29 13:12:57 +0800
```

### 1.2 两条前提需要修正（对正文口径有影响）

1. **`c7ffd4f` 不是“合并远端 61 个提交”。** 它的两个父提交是 `c7c0937`（本地）和 `6e7e017`（远端），合并实际只带进 1 个远端提交：

```text
git log -1 --pretty='parents: %P' c7ffd4f  → c7c0937 6e7e017
git merge-base c7c0937 6e7e017             → 380a447
git rev-list --count 380a447..6e7e017      → 1
git show --stat c7ffd4f                    → 只有 app/EditorSmoke.cpp (+41/−3)
```

“本地 50 个提交对远端 61 个提交、以远端为主线”是 [DevelopmentStatus](DevelopmentStatus.md) L28 记录的 **2026-11-26 主线对齐**（`master` 对齐 `380a447`，本地链归档到 `archive/*`）的语境；`380a447` 在合并前已是 `c7c0937` 的祖先（`git merge-base --is-ancestor 380a447 c7c0937` 为真），所以那批远端提交在 `c7ffd4f` 之前就已在主线上。因此 11-27 这个合并只需一句话：“把 `EditorSmoke` 的前台激活兜底与夹具清理移植到新主线”，不要把它写成“合并 61 个提交”，也不要递归审那批旧基线。

2. **`027b45a` 不是 11-27 合并的产物，也不在 11-24 提交。** 它在 first-parent 上位于远端 11-23 基线 `8f7dd2c` 与远端 11-26 的 GI 提交 `01feb96` 之间，提交时间是 **11-26 20:01**，之后随主线对齐进入 `380a447`。DevelopmentStatus 把它放在“Rider 原生 C++ 工具链（2026-11-24）”段落是主题归类，不是提交日期；正文若写日期应按 11-26。

### 1.3 未提交工作区（构建助手，只作线索）

HEAD `9aa4e87` 上**不存在**这些文件/改动（已用 `git cat-file -e` 验证三个关键路径均 exit 128）。它们属于用户当前工作区，可能随时被继续修改：

| 路径 | 状态 | 作用 | 验证状态 |
| --- | --- | --- | --- |
| `scripts/Build.ps1` | 未跟踪 | 统一构建入口：Premake/CMake/FASTBuild 三种后端，`-Configure/-Rebuild/-Target/-Jobs/-Distributed`，同仓库文件锁，日志与 `report.json`/`latest.json` | 历史运行有记录（v1/v2），本轮未跑 |
| `scripts/BuildSupport.psm1` | 未跟踪 | 子进程/环境变量/双流日志/退出码/中英任务时间解析 | 同上 |
| `scripts/FastBuild.ps1` | 未跟踪 | FASTBuild 后端：从 `vcvars64.bat` 取受限工具链环境、CMake FASTBuild 生成器、缓存/分发参数、原始 JSON 报告收集 | 同上 |
| `cmake/BuildAcceleration.cmake`、`cmake/ra_pch.h` | 未跟踪 | `RA_MP`（默认 ON）/`RA_PCH`/`RA_UNITY_BUILD`（默认 OFF）；仅 Visual Studio 生成器注入 `/MP` | 同上；PCH/Unity 只做过试点 |
| `scripts/Copy-DxcRuntime.targets` | 未跟踪 | Premake 生成的工程 import，普通构建交给 MSBuild 增量复制 DXC | 同上 |
| `scripts/Copy-DxcRuntime.ps1` | 已修改 | 增加 `Resolve` 参数集、`KitsRoot` 参数；只写所选 SDK 目录，复制交给 targets | 同上 |
| `scripts/Test-BuildAssistant.ps1`、`Test-FastBuildCache.ps1`、`Test-DxcRuntime.ps1` | 未跟踪 | 基础/缓存/DXC 夹具 | 历史运行记录 |
| `scripts/__pycache__/` | 未跟踪 | Python 缓存，与本任务无关 | — |
| `CMakeLists.txt` | 已修改 | `include(cmake/BuildAcceleration.cmake)`；`RA_UNITY_BUILD` 时排除 `app/*.cpp` 与 `ImGuizmo.cpp`；对引擎目标调用 `ra_apply_build_acceleration()` | **部分提交会坏**：被跟踪的 `CMakeLists.txt` 依赖未跟踪的 `cmake/` 目录 |
| `CMakePresets.json` | 已修改 | Windows VS 2022 preset 加 `"RA_MP": "ON"` | 同样依赖未跟踪的 `cmake/BuildAcceleration.cmake` |
| `RestArtEngine.lua` | 已修改 | 删掉 postbuild 的 PowerShell DXC 复制；vs2022 时 override `importExtensionTargets` 注入 `Copy-DxcRuntime.targets` | 依赖未跟踪的 `.targets` |
| `README.md` | 已修改 | 构建助手/FASTBuild 使用说明、`/MP` 说明、DXC 增量部署说明 | 未提交，正文不能引用 README |
| `Projects/**`、`.rascene`、`.rasset`、`.raproject` 及其他并发编辑 | 已修改 | 其他任务的示例资产/场景与编辑器文件改动（审计期间继续变化） | 不属于本审计，也不作为任何结论依据 |

### 1.4 不属于本审计的相邻改动

`92f75dc`（shader 加载耗时）、`4b38651`（shader 加载进度）等 11-30 提交是编辑器加载反馈主题，归其他专项；`0058576`、`870667a`、`a67a339` 等 GI 提交的语义面归 GI 专项，本审计只引用它们对性能读数的影响。

## 2. D3D12 性能改动：读者能感知到什么

### 2.1 原来的限制（提交前文档自己写的）

`bb44eb3` 之前的 `docs/RenderBackends.md` 原文是“原生 D3D12 使用同步 fence 提交与资源退役，以生命周期正确性为先；尚未提供异步多帧并行优化”。代码层面：只有一个 command allocator/command list，`beginFrame` 等上一次提交的 fence，`present` 在 Present 前后各同步等一次（`submitAndWait()` + `signalAndWait()`），ImGui 在 `prepareUi` 的 `beginFrame`、主 UI Draw 之后的显式 `submitAndWait()`、`finishUiFrame` 三处让 GPU 排空。也就是说，一帧里 CPU 至少要在三处停下来等 GPU，CPU 录制下一帧与 GPU 执行上一帧基本是串行的。

v13 的描述是“原生 D3D12 改为双提交槽，常量采用独立的对齐上传切片，窗口与描述符生命周期由各自 fence 保护”，这三点分别对应下面的机制。

### 2.2 `bb44eb3`：为什么重叠帧提交、为什么常量分块

1. **双提交槽 + 按槽 fence 退休。** `submissions_[2]` 每槽持有自己的 allocator、command list、fence、待退休对象/上传分配/UI 描述符。`beginFrame` 只等“即将复用的那一槽”（两帧前）的 fence，不等上一帧；`submit()` 关列表、Execute、记 fence 后轮换槽；`retireCompleted()` 按 `ID3D12Fence::GetCompletedValue()` 回收已完成槽。`present()` 只做状态转换 + `submit()` + `Present`，不再 Present 后等待；`finishUiFrame(renderedMain)` 只提交一次主 UI 并让描述符随提交退休；`submitAndWait()` 退化为 `waitIdle()`，`waitIdle()` 先补一次提交再等全局 fence，覆盖 Present/DXR/字体上传等外部提交。效果：命令分配器重置只发生在对应槽的 fence 完成之后，CPU 可以在 GPU 执行第 N 帧时录制第 N+1 帧，最多两帧在飞。
2. **常量分块（上传页切片）。** D3D12 的常量数据必须活到 GPU 消费完；旧实现每次 `writeBuffer(Constant)` 都 `CreateCommittedResource` 一块新上传堆、填数据、挂到 `pendingAllocations_` 等 fence 退休。现在在 64 KiB 上传页里按 `D3D12_CONSTANT_BUFFER_DATA_PLACEMENT_ALIGNMENT`（256 B）切独立切片，`memcpy` 写入，`Buffer12::constantOffset` 记录偏移，绑定时用 `GetGPUVirtualAddress() + offset`；**已发布的切片从不覆写**，页由引用它的提交 fence 保活，页满（64 KiB）才换新页。GPU 侧字节完全一样，省的是每 Draw 的上传资源创建/映射/命名/回收。测试用 64 KiB 大常量强制“页翻转时首帧绘制仍引用旧切片”。
3. **UI 提交按需等待。** ImGui 层先 `UpdatePlatformWindows()`，从主绘制与未最小化的副窗口绘制数据里收集实际 TexID，去重排序后交给 `prepareUi(ids, renderMain)` 只转换这些纹理；只有存在分离平台窗口时才 `submitAndWait()` 等主队列（副窗口队列要采样主队列写过的 SRV），否则不阻塞；`finishUiFrame(renderMain)` 负责主 backbuffer 转 PRESENT、提交并退休描述符。旧实现是每帧扫描全部 sampled 纹理，并在主 UI Draw 之后与 `finishUiFrame` 各同步等一次。

### 2.3 `51cb90c`：异步化要付的账

双提交槽把“一帧一个列表”的隐含假设打破了，于是出现两类生命周期问题，`51cb90c` 在 4 分钟内补上：

- **split-pass 附件所有权**：一次直视提交可能把活动的渲染 Pass 劈到两个命令列表（比如读回/UI 需要中间 flush）。`beginFrame` 在新列表上必须重新 `retain` 该 Pass 的颜色/深度/读附件与 Pass 描述符表，否则这些资源可能在旧列表还被 GPU 引用时就被释放。修复在 `beginFrame` 里显式 retain 后 `bindAttachments()`。
- **次级 UI 纹理 ID 所有权**：ImGui 的绘制数据会缓存 TexID，某些帧不会再调用 `uiTextureId()`；如果只靠 `uiBorrowedTextures_` 登记，缓存 ID 对应的纹理 owner 可能在主队列 flush 后、副窗口队列采样前被释放。`prepareUi` 现在从 `uiTexturesById_` 找回纹理并重新登记借用列表；测试用“缓存 ID → finishUiFrame → prepareUi → 释放 owner → submitAndWait → finishUiFrame”覆盖主队列交接。

这两处是**正确性**，不是性能；它们让“重叠提交”从“能跑”变成“敢用”。D3D12RhiTests 新增用例分别用阻塞 fence 验证两个在飞 UI 槽的纹理 owner 不被提前回收，用 64 KiB 常量强制页翻转验证旧切片仍有效。

### 2.4 数字：能引用什么、不能引用什么

**唯一成体系的运行时性能读数**在 v13（`local/docs/tasks/2026-11-23-gi-review/v13.md`），原始记录 `artifacts/gi-review/mirror-frametime/performance.json`：

| 指标 | 读数 | 口径 / 出处 | 等级 |
| --- | --- | --- | --- |
| VSync 开：应用 FPS | 32.01 → 32.00 | 基线 `0131419` → 终点 `0058576`；240 帧，排除前 45 帧；Cornell、完整编辑器、场景目标 2768×1191、视口 2205×647 | B |
| VSync 关：应用 FPS | **76.73 → 467.66** | 基线是“只把初始 VSync 设为 false”的同一基线构建；1000 帧；同上机位/尺寸 | B |
| VSync 关：帧间隔中位 | 12.93 → 1.89 ms | 按连续应用帧起点算墙钟间隔 | B |
| VSync 关：帧间隔 P95 | 15.36 → 4.60 ms | 同上 | B |
| 桌面合成频率 | 32 Hz | `DwmGetCompositionTimingInfo.rateCompose` 输出（`360808d` 后才打印） | B |
| 最近一帧场景 GPU 总耗时（终点构建 json 记录） | 3.2792 ms（VSync on）/ 1.44378 ms（VSync off） | `performance.json` 的 `lastSceneGpuMs`；只覆盖主场景渲染命令，不含 Present/合成 | B |
| 软件世界 GI 纯间接漫反射 | **0.801 → 0.071 ms** | 320×192 专项、20 个稳态 GPU 样本中位数；v13 §帧时间；终点含 `dcb2aad`+`0058576` | B |
| 静态世界复用省掉的射线 | 864,000 条/帧 | 30³ 探针 × 每探针 32 射线；`docs/GlobalIllumination.md:185`；迟滞 0.89 时约 260 次稳定更新后复用 | B |

归属与口径必须一起写：

- 帧率表是 `0131419→0058576` 的**累计**结果，包含 `5243f64`（VSync 持久化，使基线可测）、`bb44eb3`（提交重叠/常量切片）、`dcb2aad`（探针复用）、`51cb90c`（安全修复）、`360808d`（合成率输出）与 `30fe89a`/`0058576` 的 GI 收尾。**不能把 76.73→467.66 归给某一个提交。**
- 这组数是 **Debug 构建**、原生 D3D12、软件世界 GI + FXAA、DXR 关闭、单场景、RTX 5060（其余硬件与驱动未写入记录）。不能当“游戏场景/Release/通用显卡”的性能结论。
- VSync 开时前后都是 32 FPS，恰好等于桌面合成 32 Hz：这是在讲“测量被呈现链路钉住”，不是“改动没效果”。反过来，VSync 关时的 467 FPS 也不代表画面每秒会显示 467 次。
- **没有**独立的“D3D12 提交等待时间”或 CPU submit scope 数字。v13 的可复用经验里明确写了：“异步提交只改变等待位置时，单个 CPU scope 的缩短不能证明整帧变快。”所以正文不要写“某个 scope 降了 X ms”。

### 2.5 哪些只是架构改进、没有数字

| 内容 | 性质 | 可用的证据 |
| --- | --- | --- |
| `bb44eb3` 双提交槽、异步 Present/UI | 架构 + 正确性前提 | 源码 + `docs/RenderBackends.md:57` 的新契约 + `D3D12RhiTests` 两个新用例；**无单独性能数字** |
| `bb44eb3` 常量切片 | 架构（CPU 分配开销） | 源码 + 页翻转测试；**无单独计时** |
| `51cb90c` split-pass 附件/缓存 UI ID | 纯正确性修复 | 两个新测试；**不是性能提交** |
| `360808d` 合成率/FPS 标注 | 测量口径 | 源码 + `performance.json` 里的 `presentation`/`desktopRate` 文本；**不是渲染功能** |
| `5243f64` VSync 持久化/CLI 覆盖 | 测量口径 + 体验 | 源码 + `Diagnostics.md`；**没有性能数字** |

正文如果只有一段篇幅，建议只讲“原来每帧三处等 GPU → 现在两帧在飞”和“常量从每 Draw 新建上传资源变成上传页切片”，然后给 §2.4 的累计数字，明确标注口径；split-pass 修复作为“异步化的代价”一句带过。

## 3. 诊断：同步帧识别、桌面合成率、VSync 持久化

### 3.1 新增内容逐条

| 能力 | 提交 | 具体行为 | 读者能做什么 |
| --- | --- | --- | --- |
| VSync 持久化 | `5243f64` | `UiPreferences` 增加 `bool vsync = true`，偏好文件写 `vsync=on/off`；编辑器勾选即保存；启动时 `vsyncOverride.value_or(uiPreferences().vsync)` | 关掉 VSync 后重启仍是关；做帧率对照不必每次手点 |
| 单次覆盖 | `5243f64` | `--vsync` / `--no-vsync` 只覆盖本次运行，不写偏好；帮助文本同步 | 同一份用户设置下可跑“同步/非同步”两组对照，不必改配置 |
| 呈现报告 | `5243f64` | `--trace-output` 保存后打印 `Presentation: VSync on/off, scene target WxH` 与最近一帧已解析的 GPU 总/分 Pass 耗时 | 把 FPS 数字与呈现状态、尺寸、GPU 耗时绑在同一条记录里 |
| viewport 尺寸 | `360808d` | 呈现行追加 `, viewport WxH` | 区分场景目标分辨率与实际绘制视口（v13 是 2768×1191 目标 / 2205×647 视口） |
| 桌面合成率 | `360808d` | `DwmGetCompositionTimingInfo` 成功且分母非零时打印 `Desktop composition: N Hz` | 解释“FPS 为什么卡在整数”（例如 32 FPS ↔ 32 Hz） |
| 同步帧标注 | `360808d` | 编辑器状态行 `%.0f FPS%s`，VSync 开启时显示 `(VSync)`；勾选框 tooltip 提示“关掉以测未封顶编辑器 FPS” | 一眼看出当前 FPS 是否是同步后的读数，不把 VSync 限幅当引擎上限 |

注意“识别同步帧”的**准确含义**：它是在读数旁标注呈现是否同步、并把桌面合成节奏打印出来，**不是**自动给 Trace 帧打“已同步/未同步”标签，也不是逐帧判定 Present 阻塞。不要把它写成“引擎能检测每一帧是否被合成器吞掉”。

### 3.2 对读者的意义

- 帧率数字从此可以**复现**：同一相机/视口/GI 设置，跳过预热帧，按连续应用帧起点算间隔；记录 VSync 状态、场景目标、视口、桌面合成频率、GPU 耗时。`docs/Diagnostics.md:13` 已把这套命令写成公开建议（`--frames 240 --vsync --trace-output frames.json`）。
- 看到“32.0 FPS”这种整数时，先怀疑呈现链路：v13 里 VSync 开就是稳定 32.00，桌面合成 32 Hz；关掉后应用能跑 467 FPS，但显示仍受合成节奏限制。这是区分“引擎慢”和“显示链路限制”的最低成本判据。
- 对 GI/D3D12 这类异步改动，测量口径比单个 scope 更重要：VSync 状态会主导帧间隔，GPU 场景耗时只覆盖渲染命令，应用帧间隔还包含编辑器、队列等待和呈现。

### 3.3 边界与容易误读的点

- **合成率 ≠ 显示器刷新率**：`DwmGetCompositionTimingInfo` 给的是桌面合成器的节奏，远程桌面/虚拟显示/省电模式都可能与物理刷新率不同；本机 32 Hz 就是合成器的值。不要写“显示器 32 Hz”。
- **只在有分母时输出**：`rateCompose.uiDenominator == 0` 或 API 失败时整行省略，不伪造数字。
- **应用帧间隔 ≠ 呈现帧率**：FPS 按连续应用帧起点计算，可以高于合成率（v13 的 467 FPS / 32 Hz）；反过来 VSync 开时应用会等呈现。
- **GPU 时间 ≠ 帧时间**：D3D12 的 GPU 计时来自主队列 timestamp query，覆盖主场景渲染命令，不含 Present、ImGui 副窗口和独立 DXR 队列；不能拿它解释整帧间隔。
- **CLI 覆盖不持久**：`--no-vsync` 只作用于本次运行；持久化只发生在编辑器勾选后的用户偏好，且偏好是本机设置，不写工程。
- **文档漂移**：`360808d` 增加了 viewport 与桌面合成率，但 `docs/Diagnostics.md` 的测量段（`5243f64` 加的）只写了“控制台同时报告场景目标尺寸和最近一次完成的 GPU 计时”，**没有提 viewport 和合成率**。发布前要么补这段，要么正文只引用“VSync 状态 + GPU 耗时”这一层，不把合成率说成公开文档契约。另：`360808d` 没有改任何 `.md`，这也说明它当时是“顺手加输出”，不是正式诊断能力。

## 4. 构建助手：数字、提交状态、在文章里的分量

### 4.1 已记录的数字（全部 B；单次样本，机器负载未控制）

**A. FASTBuild 后端（v2，同机 Debug 引擎，12 本地线程，强制重建 `-rebuild -cache -j12`）**

| 指标 | 冷缓存 | 热缓存 | 口径 |
| --- | ---: | ---: | --- |
| FASTBuild 报告 `Real` | **24.314 s** | **5.160 s** | FASTBuild 自身构建阶段墙钟；`artifacts/build-assistant/20261130-172723-404166ca`、`...172905-ebe3acf6` 的 `fastbuild-report.json` |
| 助手端到端 | 34.639 s | 11.182 s | 含 configure（2.162 / 0.752 s）+ build（24.558 / 5.448 s）；`report.json` |
| 缓存 命中/未命中/写入 | 0 / 67 / 67 | 67 / 0 / 0 | 同上；热缓存原始报告 68 个 Object 节点中 67 个 HIT，另有 1 个无缓存键对象（`.rc.res`）每次重建 |
| 报告 CPU Time | 4m 4.797s（10.1:1） | 48.242s（9.3:1） | FASTBuild 汇总的并行 CPU 时间，不是墙钟 |

周边记录：`-Distributed -Target All` 只指定未启动 worker 的回环地址时，FASTBuild 命令行含 `-dist`、`Remote CPU Time` 为 0.000s、`all` 成功（`20261130-173025-38f81307`：端到端 50.377 s，FASTBuild 42.205 s，缓存命中 67 / 未命中 153，因为 `All` 含测试目标）；该构建树 `build/fastbuild-debug` 的 CTest 为 **31/31**（v2 记 11.62 s，`Testing/Temporary/LastTest.log` 里 31 行 `Test Passed`）。Release 独立冷构建：FASTBuild `1m 8.339s`，助手端到端 **75.150 s**，写入 67 个 Release 缓存条目（`...173226-4f26d3c4`）。

**B. 第一版本机助手（v1，非 FASTBuild 路径，同一基线 9aa4e87）**

| 验证 | 结果 |
| --- | --- |
| `Build.ps1 -Backend CMake -Configure -Rebuild` | 19.751 s（build 19.030 s），成功；两项既有 C4459 |
| `-Backend CMake -Target All` | 31.294 s |
| CMake no-op | 2.747 s |
| Premake 首次 / no-op | 22.821 s / 2.641 s |
| touch `TraceProfiler.h` 后 Premake 增量 | 16.466 s |
| 从仓库外目录 Release 重建 | 102.697 s（CL 96.294 s） |
| CTest（CMake 树） | **31/31**，8.38 s；`build/cmake-vs2022/Testing/Temporary/LastTest.log` 本轮仍可读到 31 行 `Test Passed` |

**C. 历史试点（不能与上面算加速比）**：`design/build-acceleration*.md` 记录的是另一套入口/设置：CMake 无 `/MP` 106.2 s → 有 `/MP` 16.5 s（6.44×）、PCH 1.13×、Unity 1.19×、Release `/MP` 68.3 s、公共头增量 28/59 TU 11.1 s；v1 明确写了“未以历史不同设置计算加速比”。正文如果要提“6.4×”，只能作为调研结论，不能和 FASTBuild 的 24.314→5.160 放进同一张对照表。

### 4.2 提交状态（关键）

- 上述构建助手实现**全部未提交**：`git cat-file -e HEAD:scripts/Build.ps1`、`HEAD:cmake/BuildAcceleration.cmake`、`HEAD:scripts/Copy-DxcRuntime.targets` 均 exit 128；HEAD 的 `CMakePresets.json`/`CMakeLists.txt`/`RestArtEngine.lua`/`README.md` 里没有这些内容。数字本身有历史运行记录与原始 JSON（B），但**代码不在 HEAD**，读者无法从提交复现。
- 部分提交风险：`CMakeLists.txt`（被跟踪）已经 `include(cmake/BuildAcceleration.cmake)`，而 `cmake/` 未跟踪；`CMakePresets.json` 设 `RA_MP=ON` 依赖同一文件；`RestArtEngine.lua` import 未跟踪的 `scripts/Copy-DxcRuntime.targets`。若只提交跟踪文件的改动，CMake configure 或 Premake/MSBuild 生成会坏。发布前要么整套提交并重跑，要么正文明确“工作区工具，尚未入库”。
- 工作区里同时有用户其他任务的资产/场景改动，提交构建助手时不要一起带走。

### 4.3 在文章里值得多少篇幅

**建议：一段话（3–4 句），放在“其他变化”，不单独成节。** 理由：

1. 它是构建流程工具，不是引擎能力；DevLog03 的计划是 6 个渲染技术模块，构建助手插进去会稀释主线。
2. 数字虽好（67 命中、24.3→5.2 s），但**一次单机样本 + 未提交 + 没有第二台 worker**，在“证据优先”的系列规则里不够支撑一整节。
3. 真正对读者有复用价值的是方法而不是这个工具：先量再改（`/MP` 6.4× 比分布式便宜）、缓存优先于分布式、UBA 式自研对 59 TU/单机不划算。这些可以作为“一段话”里的判断句。

如果 lead 想让它多占一点，最多在“其他变化”里给一个小标题 + 一张终端/report 截图；不要写成“现在能用 FASTBuild 加速构建”，因为 HEAD 上没有。

### 4.4 构建系统改动会不会影响 CPU 时间数字的可比性

结论：**不会改变运行时代码语义，但会破坏“可比性”的记账**，需要正文写清三点：

1. `/MP`、Build.ps1 包装、MSBuild 增量复制 DXC、`-Configure`/`-Rebuild` 只影响构建过程，不改变生成的机器码（编译器选项集合不变时）。CMake 的 `RA_MP` 只是 `MultiProcessorCompilation`，与代码生成无关。
2. PCH/Unity 在**默认构建里是 OFF**（`cmake/BuildAcceleration.cmake` 的 `RA_PCH`/`RA_UNITY_BUILD` 默认 OFF，premake 主路径未启用），FASTBuild 后端沿用 CMake 目标定义。因此“帧时间读数”与“构建入口”在默认路径上不应有系统性差异；但 FASTBuild Debug 用 CMake 的 `Embedded` 调试信息（`/Z7`，见 `scripts/FastBuild.ps1` 的 `CMAKE_MSVC_DEBUG_INFORMATION_FORMAT`），与非 FASTBuild 路径的调试信息打包方式不同，二进制布局可能有微小差异——如果要在同一张表里对比不同构建入口产出的帧时间，必须写明入口与调试信息格式。
3. 真正主导帧率可比性的是：**构建类型（Debug/Release）、VSync 状态与桌面合成率、分辨率/视口、场景与相机、后端与 GI 设置、commit**。v13 的 467 FPS 是 Debug 构建，不要和任何 Release 数字或历史试点数字混排。构建耗时（24.314/5.160 s、19.751/31.294 s）是**构建墙钟**，与运行帧时间没有任何可比性，不要放进同一张“性能”表。

## 5. 现有截图/日志候选与需要重跑的证据

### 5.1 候选（都在 gitignore 的 `artifacts/`/`build/` 下，不能直接给读者看绝对路径）

| 路径 | 内容 | 等级/能否直接用 | 建议用途 |
| --- | --- | --- | --- |
| `artifacts/gi-review/mirror-frametime/performance.json` | VSync 开/关的 FPS、中位/P95、presentation 文本、desktopRate、lastSceneGpuMs、adapter、warmup 45 | B；**数字底稿**，但需在终点重跑覆盖 | `§2.4` 表格来源；重跑后替换 |
| `.../cornell-editor-comparison.png`（968×226） | v13 的 Cornell 编辑器前后对比条（裁剪图） | B；可作“编辑器实拍”候选 | 若用于帧率段，必须标 VSync 关/Debug/单场景；不能靠截图声称帧率 |
| `.../before-editor.png`、`after-editor.png`（900×387） | 编辑器完整画面（前/后） | B；可作编辑器 UI 截图候选 | 与帧率表分开使用 |
| `.../before-off.json`、`before-off.log`、`final-off.*`、`before-ui.*`、`final-ui.*` | 每组的帧时间原始记录 | B；内部复核用 | 不直接进正文 |
| `artifacts/build-assistant/<run>/report.json`、`fastbuild-report.json`、`build.log` | 冷/热、Release、分布式入口的原始记录 | B；本机绝对路径 | 内部核对；若做图，截终端/摘要，注意打码路径 |
| `build/cmake-vs2022/Testing/Temporary/LastTest.log`、`build/fastbuild-debug/Testing/Temporary/LastTest.log` | 各 31 行 `Test Passed` | B | CTest 31/31 的原始依据；发布前重跑 |
| `scripts/Generate-RiderToolset.ps1` + `027b45a` diff | Rider 工具链机制 | B（源码） | 一句话旁白即可；无 Rider 截图 |

### 5.2 需要在 DevLog03 终点重跑（P0→P2）

前提：工作区干净、HEAD = 终点 commit（当前 `9aa4e87` 或打标签后的提交）、隔离工程副本、记录 `git rev-parse HEAD`、exe SHA256、设备、分辨率、构建入口与配置。

| 优先级 | 动作 | 验收/记录项 |
| --- | --- | --- |
| P0 | 终点 Debug（+Release）构建 | 无新增 warning/error；记录实际 CTest 总数（不沿用历史 31，除非本次日志 31/31） |
| P0 | `RestArtEngine --project <隔离 Cornell> --frames 240 --vsync --trace-output ...` 与 `--frames 1000 --no-vsync --trace-output ...` | 按 `performance.json` 同口径整理（`artifacts/gi-review/mirror-frametime/analyze.py` 可复用）；控制台 `Presentation:`/`Desktop composition:` 原文；中位/P95；记录构建入口与 VSync 状态 |
| P0 | `--native-d3d12-self-test --project <隔离 Sandbox> --capture-dir ...` | 原生 D3D12 实际执行、validation 0、DXR（若可用）状态；不能沿用历史报告 |
| P0 | `D3D12RhiTests`（含新增 UI 退休/常量页翻转/缓存 SRV 用例） | pass 记录；跨 ctest 总数一起报 |
| P1 | 软件世界 GI 320×192 专项复测 | 若正文要引用 0.801→0.071 ms，需产出同口径的旧/新两组中位数；只测新值不够 |
| P1 | FASTBuild 冷/热 + CTest（若正文要保留构建助手数字） | 清缓存后强制重建；`report.json` + `fastbuild-report.json`；CTest from `build/fastbuild-debug` |
| P1 | 编辑器截图（同相机/同参数） | 若用 `cornell-editor-comparison.png`，需重拍或确认参数；标注构建/设备 |
| P2 | 双机 FASTBuild（无 worker 时不做） | 没有第二台机器就写“未验证”，不要用回环地址的 0 Remote CPU 冒充分布式 |
| P2 | D3D12 submit/UI 的 CPU Trace scope 对照 | 仅当正文想写“等待减少”才需要；v13 已提醒单个 scope 不能证明整帧变快 |

### 5.3 重跑时最容易漏的记录项

- 构建入口（Premake/CMake/FASTBuild）与 Debug/Release —— v13 的 `performance.json` 只写了“D3D12 Debug”，没写入口。
- VSync 状态必须出现在数字旁边；不要只放在正文。
- `DwmGetCompositionTimingInfo` 的原始输出（合成率）要一起存，否则 32 FPS 无法解释。
- 场景目标与**视口**尺寸要分开记录（v13 是 2768×1191 / 2205×647）。
- 旧基线 `0131419` 要写清是“只改初始 VSync 默认值”的构建，不能与新基线混用。

## 6. DevLog03 落点建议与正文候选句

### 6.1 落点

| 内容 | 建议落点 | 理由 / 篇幅 |
| --- | --- | --- |
| 双提交槽、常量切片、split-pass 附件保留 | **模块 2（原生 D3D12 / DXR）末尾**，小标题如“提交与生命周期”，2–3 段 | 它是 D3D12 后端的实现深化，不是独立渲染特性；`51cb90c` 可以写成“异步化的账”，有故事性 |
| 帧率表 + VSync/合成率口径 | **模块 6（诊断工具）**，在帧捕获/GPU 计时之后加“帧率怎么量”一段 + 一张 3 行小表 | 数字属于测量口径而不是渲染能力；与模块 2 互相引用（“前面的重叠提交，只有在关掉 VSync 后才看得出来”） |
| 静态世界探针复用 + 0.801→0.071 ms + 864k 射线 | **模块 3（三档 GI）** 的软件世界 GI 段末 | 这是 GI 稳态复用的一部分，GI 专项已有 9 处时域/空间修复，顺理成章 |
| Rider 工具链 | **“其他变化”** 一段，1 句 | 已提交、有证据，但对渲染主线是旁支 |
| 构建助手（Build.ps1/FASTBuild/数字） | **“其他变化”** 一段，3–4 句；若 lead 决定先提交，可加一句“已在 HEAD 可复现” | 未提交 + 单机 + 无 worker，只够旁白；方法与“先量再改”的结论比工具本身值得写 |
| `Diagnostics.md` 合成率文档漂移 | 发布前修公开文档，不写进正文 | 当前文档只承诺场景目标尺寸 + GPU 计时，与 `360808d` 的实际输出不一致 |

### 6.2 正文候选句（均带证据条件，A 未升前不能写“现在能”）

**D3D12 段（模块 2）：**

> 原生 D3D12 原来每帧要在三处等 GPU：下一次 `beginFrame`、Present（前后各一次 fence）、ImGui 提交。现在主队列轮换两个提交槽，每帧只等两帧前自己那一槽的 fence，命令分配器、描述符和上传切片都按 fence 退休；Present 返回后 CPU 就能准备下一帧。GPU 做的活没变，变的是 CPU 不再排队等 GPU。（B；需重跑确认 HEAD 行为）

> 绘制常量也换了做法：以前每个 Draw 的常量更新都要新建一块上传资源、等 fence 再回收；现在在 64 KiB 的上传页里切 256 字节对齐的切片，一次 memcpy 就够，已发布的切片从不覆写，所以早先提交的 Draw 仍看到自己的版本。（B；源码 + 页翻转测试）

> 异步化不是白拿的。一次直视提交可能把渲染 Pass 劈成两个命令列表，新列表必须自己持有颜色/深度/采样附件和 Pass 表；`51cb90c` 补的就是这笔所有权账，顺带修了 ImGui 缓存 TexID 在分离窗口上的退役漏洞。（B）

**GI 段（模块 3）：**

> 30³ 探针、每探针 32 条射线时，这套软件世界 GI 每帧要打 864,000 条 DDA 射线。静态场景收敛后（迟滞 0.89，约 260 次稳定更新）直接复用图集，纯间接漫反射专项的 20 个稳态 GPU 样本中位数从 0.801 ms 降到 0.071 ms；相机转动和漫反射强度滑块只改显示，不再触发重追踪。（B；320×192 专项）

**诊断段（模块 6，含帧率表）：**

> 同一台机器、同一 Cornell 机位、Debug 原生 D3D12：关掉 VSync，应用帧从 76.73 FPS 到 467.66 FPS，中位帧间隔 12.93→1.89 ms，P95 15.36→4.60 ms；打开 VSync，前后都是 32.0 FPS——因为这台机器的桌面合成频率就是 32 Hz。这组数字量的是应用循环吞吐，不是画面刷新率；它也不是某一个提交的功劳，而是提交重叠、常量切片、静态探针复用等改动一起生效的结果。（B；区间 `0131419→0058576`，需在终点重跑）

> 编辑器现在会保存 VSync 偏好，命令行 `--vsync/--no-vsync` 只覆盖本次运行；trace 结束时打印 VSync 状态、场景目标/视口尺寸、桌面合成频率和最近一帧 GPU 耗时。以后再看到 32 FPS 这种整数，先看它是不是被合成器钉住的。（B）

**其他变化段（Rider + 构建助手）：**

> Rider 那侧不再靠个人设置手选 MSBuild：premake 生成时用 `vswhere` 找同时带 MSBuild 和 v143 C++ 工具的 VS 2022，把 64 位 MSBuild 路径写进 solution 层配置；找不到只警告，不中断生成。（B；已提交 `027b45a`）

> 构建侧先量再改：试点里 CMake 路径补 `/MP` 后 Debug 干净重建从 106.2 s 降到 16.5 s，PCH/Unity 在 `/MP` 之上只有 1.1–1.2×，所以没有自研分布式，先做了本机助手（统一入口、DXC 增量部署、FASTBuild 对象缓存）。同一台机器 Debug 引擎强制重建，冷缓存 24.314 s、热缓存 5.160 s（67 次命中），由该构建树跑的 CTest 31/31。这套入口目前仍是工作区改动，也没有第二台机器，所以只算工具链旁白，不是引擎能力。（B；实现未提交）

### 6.3 不能写的话（负面清单）

- 不能把 76.73→467.66 FPS 归给 `bb44eb3` 或 `dcb2aad` 单个提交；必须写“累计区间 + Debug + 单场景 + VSync off + 32 Hz 合成”。
- 不能写“GPU 变快了”：v13 的 `lastSceneGpuMs` 是 1.44–3.28 ms，提升来自 CPU 侧等待与探针复用；也不能把 GPU 耗时当帧时间。
- 不能把 24.314→5.160 s 说成“运行帧时间”，不能与 16.5/68.3/106.2 s 算加速比（不同入口/设置，v1 自己否过）。
- 不能在正文写构建助手“已提交/已在 README”；HEAD 上没有。
- 不能写“桌面合成率就是显示器刷新率”，也不能说“VSync 开关影响 GPU 耗时”。
- 不能引用 `artifacts/`、`build/` 的本机绝对路径给读者；发布素材要复制到外部 `YYYY-MM-DD_第03期_assets/`。
- 不能把“CTest 31/31 通过”写成“所有测试在所有后端通过”；那是 CMake Debug 树的 CTest 计数，替代不了 GPU 画面/后端矩阵/帧捕获专项。

## 7. 遗留问题（需 lead 决定）

1. **构建助手是否在 DevLog03 前提交**：若提交，需要整套（含未跟踪 `cmake/`、scripts、targets）一起进，并重跑冷/热与 CTest；若来不及，正文按“未提交工具”写，或只保留调研结论（`/MP` 6.4×、PCH/Unity 不值、分布式上限低），不讲具体 FASTBuild 数字。
2. **帧率表是否独立成小表**：建议成表（3–4 行），但必须表注“Debug/单场景/VSync on-off/合成 32 Hz/累计区间”，并在终点重跑后替换数字。
3. **是否补 `Diagnostics.md` 的合成率/viewport 说明**：发布前修公开文档，或正文只写“VSync 状态 + GPU 耗时”。
4. **Rider 只一句**即可；不要为它拍图。
5. **是否采用 `cornell-editor-comparison.png`**：它是 v13 的对比条，若用需重拍或确认参数，且不能作为帧率证据。

## 8. 本次读取/核对的材料（只读）

- `git log/show/diff/rev-list/merge-base/cat-file/status`；7 个提交的完整 diff 或 stat。
- `local/docs/DevelopmentStatus.md` L1–46 与 L72–80；`local/docs/tasks/2026-11-30-build-assistant/{README,v1,v2}.md`。
- `local/docs/design/build-acceleration.md`、`build-acceleration-pilot.md`；`local/docs/experience/BuildAcceleration.md`、`RealtimeGiVerification.md`。
- `local/docs/tasks/2026-11-23-gi-review/{README,v13}.md`；`local/docs/tasks/2026-11-24-rider-msbuild/{README,v1,v2}.md`。
- `docs/Diagnostics.md`、`docs/RenderBackends.md`、`docs/RenderingDevelopment.md`、`docs/GlobalIllumination.md`（相关段）。
- `local/docs/DevelopmentChanges-DevLog03.md` §3/§4.6/§5/§6（落点与证据规则）。
- `artifacts/gi-review/mirror-frametime/performance.json`、`cornell-editor-comparison.png` 等文件清单与尺寸。
- `artifacts/build-assistant/` 的 `report.json`/`fastbuild-report.json`、`build/cmake-vs2022` 与 `build/fastbuild-debug` 的 `LastTest.log`。
- 本审计的结构与证据分级沿用 [audit-devlog03-gi.md](audit-devlog03-gi.md) 的约定。
