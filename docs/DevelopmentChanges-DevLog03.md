# DevLog03 写作底稿

> 内部文件。逐提交细节在七份审计里，本页只记范围、模块、证据和待办。
> 更新：2026-11-30。写作规范 [ZhihuSeries](ZhihuSeries.md)，底稿 [ZhihuSeriesLedger](ZhihuSeriesLedger.md)。

## 1. 范围

起点 `4193f55`（DevLog02 正文头写的终点），候选终点 `21f06ed`（2026-11-30）。171 个提交。工作区还有未提交的构建助手改动（`CMakeLists.txt`、`cmake/`、`scripts/Build*.ps1`），终点等它们提交后再冻结。对外版本 `v0.4.0`，发布日未定。

区间分两段：

1. **10-26～10-31 补课期**：选中描边、内容浏览器与 `.rasset`/GUID、Asset Details 与网格 Slot、诊断工具首版、相机/五灯/网格属性/控制台集成、渐进 DXR GI 与实时 GI 首版、README 重写、Cornell Box 示例。
2. **11-18～11-30 渲染期**：加载进度、原生 D3D12 主后端、FXAA/TAA、4096²+4×4 PCF、原生 DXR、实时 GI 质量轮（SSGI/DDGI/世界 GI/反射/时域）、材质图与每节点 HLSL。

`9aa4e87` 之后又有 3 个材质与编辑器提交（`fb598fa`、`e7ae8a5`、`21f06ed`：HLSL 语法提示、图节点输入声明、输入默认值）。材质编辑器界面变了，`06-material-graph.png` 要重拍。

四份基线审计：GI、RHI/DXR、AA/阴影/工具、UI/资产。三份增量审计：GI 质量轮（43 个 GI 提交）、材质图（5 个提交）、基建（D3D12 性能/诊断/工具链/构建助手）。

### 模块

| # | 标题方向 | 内容 | 主要证据 |
| --- | --- | --- | --- |
| 0 | 阶段目标与协作方式 | 分阶段、先证明一条链再换 API、失败保留、独立验收；这一阶段额外补了「先跑起来再写」 | 任务记录、真实失败日志 |
| 1 | 渲染管线抽象与双后端 | Pass 声明 17 种、FeatureState 六态、RHI 契约、后端选择/回退、原生 D3D12 提交槽与常量分块 | Pass/Feature 源码、启动四行、后端矩阵、帧率累计读数 |
| 2 | 硬件光追：从硬件预览到渐进路径追踪 | DXR 能力门槛、BLAS/TLAS、内联 RayQuery、三种输出（预览/Progressive/Realtime）、合成偏移与资源状态、60 B/px 开销 | 原生 DXR 8 项 PASS、PT 20 项/1117 dispatch、硬件套件 15 项/223 dispatch |
| 3 | GI 五档与回退 | PT/SSGI/DDGI/软件世界 GI；反射 DXR→SSR→体素三层回退；质量档 Low/Medium/High/Custom；debug 11/12 + EV | Cornell 同机位：关 / DDGI / SSGI；世界 GI 面板；质量档官方数字 |
| 4 | GI 稳定性：时域、空间与资源生命周期 | 时域稳定（分表面重投影、历史窗口）、噪声/弧带/黑斑定位、能量上限、镜面精度、验收门槛 | 时间极差 P95 12.43→0.77 等；三后端 validation 0；GPU Pass 时间 |
| 5 | 抗锯齿与阴影 | FXAA/TAA（无物体 MV、DXR 图像强制 FXAA）、4096²+4×4 PCF、材质深度门控 | AA 自测 MAE、AA 三模式夹具图、TAA resolve/present 0.009/0.023 ms |
| 6 | 材质图 + 其他变化 | 材质图 400–600 字带图；内容浏览器/描边/加载进度/诊断 UI/构建助手一段话 | 材质图编辑器截图、启动 GIF、其他变化一张 |

### 实测结果（2026-11-30）

构建：HEAD `9aa4e87`，`build/fastbuild-debug/RestArtEngine.exe`，SHA256 `36F59478…2FA6CD`，Debug + validation layer，RTX 5060。命令、日志和退出码在 `artifacts/devlog03/EVIDENCE-2026-11-30.md`。

- E1 软件 GI 序列（D3D11）：DDGI 中位 GPU 帧 2.339 ms、SSGI 2.637 ms；64 帧收敛 + 改灯响应 + 遮挡/轨道序列，PASS。
- E2 质量档（D3D11）：SSGI 低/中/高 1.326/1.757/3.698 ms（trace 0.174/0.588/2.172 ms）；DDGI 0.583/0.591/0.867 ms；独立 SSR 反射红/蓝墙 delta≈0.0075。
- E3 世界 GI（D3D11）：near-mirror 命中 4721/4721、误中 82，neighbour 941/941、误中 0，稳态 GPU 帧 0.078 ms（320×192）。
- E4 AA（D3D11）：边缘 ROI MAE Off 23.329 / FXAA 15.782 / TAA(48 帧) 5.368；移动相机 16.624 vs 23.266；8 项 PASS。
- E6 DXR 渐进 GI（混合后端）：20 项 PASS，1117 dispatches，errors 0。
- E7 材质图（D3D11）：2 项 PASS；编辑器 1100×1010 真实截图。
- E8 硬件光追（混合后端）：15 项 PASS，223 dispatches，0 错误；1440×900 项目设置截图。
- E9 原生 D3D12（DXR）：8 项 PASS，validation 0；原生 DXR 硬件预览 + Realtime GI（4/8 samples、per-object motion、temporal+spatial denoiser），不建 D3D11 device；1440×900 原生 DXR 实时 GI 截图。
- E10 启动 Shader 编译进度：真实连续窗口录制，编码 GIF 716×402、18 s、**2,177,720 B**（≤4,000,000 B）。

媒体 23 个暂存 `artifacts/devlog03/media/`（17 PNG + 3 JPG + 3 GIF）：GI 关/DDGI/SSGI 同机位、SSGI/DDGI 间接光、SSR 反射、软件世界 GI 设置、AA 三模式与 1281×721 裁剪、材质图编辑器、原生 DXR 实时 GI 与硬件预览、DXR 反射开关对照、Path tracing 1/16/1024 spp 收敛、后端设置、加载页静帧、编辑器全貌；GIF 为启动编译（18.0 s，2,177,720 B）、相机轨道（5.4 s，2,992,383 B）、曝光滑块（5.6 s，2,337,312 B）。逐文件来源与字节见 `MEDIA-manifest.md`。

缺口：阴影 2×2 vs 4×4 同机位、GI probes 视图、GI 方法切换 GIF；材质图界面在 `9aa4e87` 之后又改过，已发的材质图截图只能标旧构建。2026-12-02 录完两条操作 GIF 后已关闭引擎，剩余项等正文定稿前再补。


## 2. 覆盖核对

四份审计的详细逐提交表：

| 审计文件 | 覆盖角色 | 提交规模 |
| --- | --- | --- |
| [audit-devlog03-gi](audit-devlog03-gi.md) | GI 主线 34 个 + 相邻支撑 7 个 + 被替换中间方案 12 条 | 约 481 行 |
| [audit-devlog03-rhi-dxr](audit-devlog03-rhi-dxr.md) | RHI/后端/DXR 主线 8 个 + 前置相邻 + 证据盘点 | 约 356 行 |
| [audit-devlog03-quality-tools](audit-devlog03-quality-tools.md) | AA、阴影、材质深度剔除、三角统计、诊断工具 | 约 597 行 |
| [audit-devlog03-ui-assets](audit-devlog03-ui-assets.md) | UI/编辑器/资产，归成 5 组 + 一段话建议 | 约 27 行（简报） |

171 个提交里，152 个进了七份审计的表格。19 个没展开：16 个是基线期间的仓库治理、文档、测试夹具、启动小修与示例资产（下面归类），另外 3 个是 `9aa4e87` 之后的材质/编辑器提交（`fb598fa`、`e7ae8a5`、`21f06ed`），归材质图小节一句话，不单独展开。

| 类别 | 提交 | 一句话 |
| --- | --- | --- |
| 仓库治理/文档归属 | `9239226`（26 文件，回收 AI 工作流/DevLog 到本地）、`ba7311a`、`8ad6255` | 公开库只留引擎说明与源码；写作资料本地化 |
| 上一期收尾文档 | `ffb7936` | DevLog02 的审计交接文档，属上期边界，不算本期引擎进展 |
| 协作工具 | `b7f77fe` | 可选的协作入口与同步包装脚本；对外文章不展开 |
| 构建/IDE | `6a3c2b2` | 把 HLSL 列进 solution，方便 IDE 编辑（不参与 MSBuild） |
| 测试夹具/清理 | `d87156f`（自测跑临时工程副本）、`8727ffa`（每轮重建场景夹具）、`eb833a6`（选可见材质拖拽夹具）、`cd021a8`（C4189 清理） | 都在“证据可信度”里用，不单独讲 |
| 启动/窗口小修 | `b446f64`（无边框加载窗 28% 宽、编辑器 80% 居中）、`a678dba`（Project Manager 居中主屏） | 归 UI/启动组，一句话带过 |
| 文档补条 | `fdc49b5`（材质球实时预览说明）、`06db9db`（材质放进 `.rasset` 的决定）、`bae6db9`（Outliner 眼睛行结构） | 与对应模块一句话同步，不单列 |
| 示例内容 | `0ebaaa8`（Sandbox 场景更新） | 示例资产更新，不当能力 |

另外，DevLog02 已写过的内容不在本期重复：Docking 布局持久化、视口矩形、Alt 组复制与 Undo、实例 Details 与材质窗口草稿/Two-sided、资源 GC 与 Capture、加载页外观。本期只接「真实加载进度」和「Scene/Details 分工」。

## 3. 不展开的内容

模块见 §1 表；方案 B 不采用。

内容浏览器与资产身份（GUID/`.rasset`/Engine 内容只读挂载/导入与 Reimport/删除查引用）、Asset Details 与网格逐 Slot 材质、选中描边终态、Details/Scene 分工、Outliner 眼睛、浮动面板、底栏命令控制台、真实加载进度、Project Manager 居中、文档重写，都并进「其他变化」一段话。材质图单独占第 6 节，底稿里「无节点材质」的旧边界作废；仍未做的是纹理载荷压缩、父子层级、文件操作 Undo、描边多选/缩放截图。

## 4. 每模块的事实与坑（写作时直接取）

### 4.1 RHI 与声明式管线

- 起点（`7f8a585` 之前）：一帧是约 450 行顺序代码，Pass 依赖不可见，文档会漂移。
- `7f8a585` 只做声明与执行分离，执行器仍是原生 D3D11；`6a243b2` 才引入 `rhi::` 契约和 D3D11/D3D12 两个实现，`Rhi.h` 从引入到 HEAD 一直是 139 行，契约没被推翻。
- 三层建模：管线组织（Forward/Deferred）、图形后端（D3D11/D3D12；Vulkan/OpenGL 只有枚举占位）、可选特性（阴影/DXR/GI/AA/DOF/描边）。
- `FeatureState` 六态：`Off`/`Active`/`Degraded`/`UnavailableInBuild`/`UnsupportedByDevice`/`BlockedByDependency`；能力检查不改写用户请求，只并列记录请求与有效态。
- 边界：固定顺序执行，没有 Render Graph 编译、瞬态别名、多队列；RHI 契约只有 Vertex/Pixel，没有 Compute；DXR 走派生接口的 native 互操作，`SceneRenderer` 里存在 `if (native12)` 分支。
- 叙事：`Auto` 当前直接选严格 D3D11，是实验阶段策略，不是“测不出 D3D12”。

### 4.2 原生 D3D12 与原生 DXR

- 三个执行方式（项目设置下拉原文）：`D3D11 + D3D12 ray tracing`（混合）、`Auto`、`D3D11 (strict)`、`D3D12 (native DXR)`。回退复选框只在选 `d3d12` 时可编辑，且只包 device/窗口目标初始化失败。
- 原生自证：D3D12 生效却创建了 D3D11 device 就抛错——“原生”是可断言条件。
- 坑 1（最有故事性）：`a28f38c` 让加载窗 963×542 → 编辑器 2768×1191 resize；FXAA 把交换链目标存进持久成员，`ResizeBuffers` 一直看到借用图像而拒绝。修法：FXAA 不缓存目标、`releaseBorrowedUiTextures()`、resize 顺序重排。教训：交换链图像不能有跨帧持久句柄。
- 坑 2：编辑器视口是 scene target 的子矩形，原生 DXR 合成却复制到 `(0,0)`，右侧一条浅色竖带。修法：`copyTextureRegionTo(..., viewportX, viewportY, ...)`；回归测试还原修复会报 18007 个错位像素，修复后 AA 关 0、FXAA 2。
- 坑 3：DXR 间接光以 `sampled=true` 导入，被 UI 状态机改成 0xC0，DXR 自己按 0x80 起点 → validation error。修法：DXR 资源只当 copy source，间接光每帧复制到 RHI 自有纹理再采样。
- 边界：DOF/描边/解析光追/GPU primitive 未迁移；无热切后端、无设备丢失恢复；同步 fence 不承诺性能；Vulkan/OpenGL 未实现。

### 4.3 三档 GI

| 模式 | 需要什么 | 算法一句话 | 主要限制 |
| --- | --- | --- | --- |
| Path tracing | 必须 DXR（native 或 hybrid）；Progressive/Realtime | 逐样本路径积分 + 历史累积；Realtime 只输出间接光给光栅消费 | 唯一主射线最近命中，可见材质必须 ZTest Less/LessEqual 且 ZWrite On |
| Screen space (SSGI) | 不需 DXR，只 Deferred + 编辑器/离屏目标 | 屏幕空间 march 当前 direct-lit 副本，trace/composite 两 Pass + 时域混合 | 屏幕外信息缺失；同帧硬件传输时跳过 |
| Probe grid (DDGI) | 只 Deferred + 编辑器/离屏 | probe atlas；DXR 时逐 probe 光线追踪，无 DXR 时 8 方向×≤8 步屏幕 march | 软件 fallback 仍依赖屏幕可见表面；间接镜面不参与 |

- 三轮关键修复（正文最有价值）：
  1. SSGI 自反馈：首版单 Pass 采样场景色 → 拆 trace/composite → 采样当前帧 direct-lit 副本，避免自己给自己供能。
  2. DDGI atlas 大部分没写：`PSProbeUpdate` 沿用 scene viewport 而不是 1024×32 atlas viewport，表现像 DDGI 完全无效；再加 `probeAutoFit` 用场景包围盒推 grid center/spacing。
  3. 降级两次反转：先在 DXR-capable 后端关硬件光追时直接报不可用；后来改为跑软件光追 fallback 并标注 `Software ray-traced DDGI`，选择“可跑但明确说近似”。
- Debug 视图：11 = GI indirect；12 = GI probes。HEAD 是小圆点 billboard（`4e9a8dc`）；工作区未提交版改真实球体实例，未验证，正文只能按 HEAD 写。
- 边界：SSGI/DDGI 只在编辑器/离屏目标，runtime 交换链与 Forward 不启用；DDGI 首帧无有效 atlas；无透明/发光材质/体积。

### 4.4 降噪与 ReSTIR

- TAA 与 GI 的运动历史是两套东西：`23bab37` 的逐物体运动向量只服务实时 GI 时域重投影，不进 TAA。
- 降噪三层：5×5 空间滤波（按法线/平面距离/albedo/粗糙度边缘感知，粗糙度 <0.12 跳过）→ `denoiseIterations` 多尺度 tap（1–4 轮，粗尺度衰减）→ `Temporal + spatial` 用上一帧 VP + 主表面上一帧世界位置重投影，法线/深度/平面距离 + 邻域 clamp 拒绝失效历史。
- ReSTIR 是 Path tracing 实时模式的采样层：direct/indirect 各自候选数与 reservoir，上一帧 reservoir 20% 重投影，空间 reuse 是上一帧 3×3 邻域平均。
- 必须写清楚：direct 估计乘灯数并做 reservoir 校正、indirect 按亮度选样本，**不是严格无偏 ReSTIR**；空间 reuse 是估计平均，不是正式 reservoir 合并。
- 边界：渐进模式没有降噪器（靠累积收敛）；HDR 时间重建未实现；快速运动遮挡边界仍可能拖影。

### 4.5 抗锯齿与阴影

- AA 三模式：`Off`/`FXAA`/`TAA`；工程默认 FXAA，低层 `SceneSettings` 默认关闭。
- TAA 依赖：相机重投影 + 3×3 深度膨胀 + 3×3 邻域 clamp + 深度兼容判定；Halton(2,3) 16 样本抖动；两张 RGBA16F 历史；**没有逐物体运动矢量**，物体/材质/灯光编辑直接重置历史。
- 五条回退规则：硬件图像+渐进 PT → AA 关；数据视图 → 关；TAA+离屏 → FXAA；TAA+硬件图像 → FXAA（保 DXR GI 历史稳定投影）；其余按请求。光栅 SSGI/DDGI 仍允许 TAA（未实测）。
- 阴影：默认 `ShadowMapPCF16`（4×4、16 次 `SampleCmpLevelZero`、固定偏移不抖动）+ 4096²×2 深度（约 128 MiB，texel 约 7.3 mm）；十种接法；选择是会话状态不写场景文件。
- 关键判断：FXAA/TAA 补不回阴影图缺失的覆盖率，所以先加分辨率与核宽；PCF16 用确定性核而不是随机旋转，正是为了静态不抖。
- 边界（不可省）：每像素 16 次比较、128 MiB、无质量档位、**区间内没有任何帧时间数字**；4×4 核“覆盖 8×8 texel”是旧说法，按源码推导约 5×5；MSAA/渲染缩放/HDR 时间重建未做；描边在 AA 之后，描边边缘不过 AA。
- 材质深度门控：任一可见材质 ZWrite Off 或非 Less/LessEqual，整帧硬件通道停用，并连带改变 TAA→FXAA 的回退——把“关一个材质开关”的连锁反应写进边界。

### 4.6 诊断工具

- 入口：`Debug → Profiler... / Frame Inspector... / Runtime...`、`Debug → Capture next scene frame`、底栏 `Tools`。
- Profiler：65536 事件上限、120 帧摘要、Chrome Trace、GPU Pass 计时带原 FrameID。
- Frame Inspector：下一主场景帧、Draw/PSO/常量版本、Pass Before/After/Final、CSM 两层 raw、`.raframe` 离线包、raw 预算 256 MiB。
- 边界必须写：不是 RenderDoc，不能逐 Draw 重放；GPU 时间不含 Present/独立 DXR/UI；进程内存不是显存驻留；原生 D3D12 无 GPU 裁剪统计；F9 截图 ≠ 帧捕获。
- 用法：用 GPU Pass 计时量 GI/AA/阴影代价；三角统计在同一 10M 场景读到 scene/input/postClip 全 10,000,024（10M 证据是 2×2/2048/hybrid 配置，不能外推 4096）。

## 5. 证据现状与剩余重跑

2026-11-30 在 `9aa4e87` 构建上跑过一轮：软件 GI、质量档、世界 GI、AA、DXR 渐进 GI、材质图、硬件光追、原生 D3D12，结果见 §1 与 `artifacts/devlog03/EVIDENCE-2026-11-30.md`。这些可以写「实测」。

仍然只有 B 的部分：RHI 迁移的 13 张图对照、D3D12 双提交槽与常量的累计帧率、阴影 2×2 vs 4×4 的耗时、10M 三角形基准、原生 DXR 视口偏移的「修复前」截图。它们有的是历史构建，有的只在任务记录里，正文引用时要带上构建/commit，不能外推到当前 HEAD。

### 5.1 历史候选（B，可讲演进）

- `artifacts/rhi-before|after` + `rhi-image-comparison-final.json`：D3D11 RHI 迁移前后 13 张非 UI 图逐字节一致。
- `artifacts/native12-*`：原生 D3D12 14 帧、不建 D3D11 device、validation 0；跨 API 9 张图最多 2 像素单通道差 1。
- `artifacts/backend-startup*`：启动矩阵与四行启动报告（旧文案「native DXR not available yet」）。
- `artifacts/gi*`、`cornell-*`、`r8-performance`：渐进 GI 收敛误差 0.07238/0.01262/0.00557（1/16/64 vs 256）、颜色互染 ROI、10M 三角形 hybrid DXR 计时（中位 15.46 ms，2×2/2048 配置）。
- `docs/images/`：`gi-compare.png`、`hrt-compare.png`、`pathtracing-cornell.png`、`shadow-pcf-compare.png`、`shadows-compare.png`、`diagnostics-pipeline.png`。公开文档图可以直接用，但 caption 要按实际参数写。


### 5.2 必须在 DevLog03 终点重跑（P0 → P2）

前提：GI 修复提交完成、工作区干净、HEAD = 终点 commit、隔离工程副本、记录 exe SHA256 + HEAD + 源文件哈希。

| 优先级 | 命令 | 验收 |
| --- | --- | --- |
| P0 | CMake Debug/Release 构建 | 无 warning/error，记录实际 CTest 总数（不能沿用历史的 23/24/25/29/30） |
| P0 | `scripts/Test-BackendStartup.ps1 -Executable <exe> -CaptureDirectory artifacts/devlog03-backend-matrix` | 6/6 PASS；严格 11 与 Auto 图像逐字节一致 |
| P0 | `--editor-self-test`（D3D11） | exit 0、D3D11 errors 0；桌面 focus 竞争失败保留首次失败证据 |
| P0 | `--native-d3d12-self-test --project <隔离 Sandbox> --capture-dir ...` | `native-d3d12-report.json`：`dxr.active`、`dxrViewport.mismatches`、`validationErrors:0` |
| P0 | `--gi-self-test`、`--hardware-rt-self-test` | 颜色溢出/收敛/历史重置/模式与贡献开关；记录 dispatch 数与 validation |
| P1 | `--aa-self-test` ×（默认/d3d11/d3d12 禁回退）+ `--aa-ui-self-test` | 三份 JSON `passed:true`；原生 D3D12 的 dxr 不再 skipped |
| P1 | 截图组：GI 三档同机位、debug 11/12、Cornell 渐进 1/16/256、AA off/fxaa/taa、2×2 vs 4×4 PCF、后端切换、视口偏移前后 | 同机位同参数；每张记命令、构建、尺寸 |
| P1 | 录屏：GI method 切换（Off→SSGI→DDGI→PT）或 AA 切换 | 真实连续录屏；≤5,000,000 字节；逐帧隐私检查 |
| P2 | 4×4 PCF 与 4096 的实际代价（Profiler `Shadow map` Pass A/B）、ReSTIR vs Uniform、SSGI/DDGI 帧时间 | 同场景同机位；没有数字就不写性能结论 |
| P2 | TAA + 光栅 SSGI/DDGI（D3D11）、原生 D3D12 TAA | 未测就写“未验证”，不能推断 |

### 5.3 证据身份

沿用 `native12-source-identity` 的做法：每次重跑保存 `git rev-parse HEAD`、exe SHA256、相关源文件哈希、命令与退出码、设备、分辨率、主题、隔离工程副本。这一轮要写成**终点 commit**，不是 `14a6b0d + 未提交快照`。

## 6. 媒体拍摄清单（沿用 DevLog02 规则）

> **2026-11-30 实际产出已取代本节计划**：8 PNG＋1 GIF 暂存 `artifacts/devlog03/media/`，逐文件来源／尺寸／字节／正文落点见 `artifacts/devlog03/MEDIA-manifest.md`。本 GIF 上限已按用户要求收紧到 **4,000,000 字节**。仍缺：阴影 2×2 vs 4×4 同机位、GI probes 截图、相机运动 GIF（不拼帧伪造）。下表保留为原始拍摄计划与补充参考。

发布素材放外部栏目根的 `YYYY-MM-DD_第03期_assets/`；原图/录屏留在独立证据目录。每个最终 GIF ≤ **4,000,000 字节**（十进制，实测字节数）。对比图必须同机位、同曝光、同渲染路径。

| # | 文件（暂名） | 内容 | 生成方式 | 正文落点 | 图注要点 |
| --- | --- | --- | --- | --- | --- |
| 01 | `01-backend-settings.png` | 项目设置 Rendering 页：后端下拉、回退勾选禁用态、requested/effective/原因 | 编辑器实拍（F3） | 模块 1 后端选择段后 | 四个选项原文；切换需保存重启 |
| 02 | `02-d3d11-vs-d3d12.png` | 同场景严格 D3D11 vs 原生 D3D12 | 两次启动截同机位，必要时并排 | 模块 2 开头 | 只差 API，画面应一致；标 commit/设备 |
| 03 | `03-dxr-viewport-before-after.png` | 视口偏移前（右侧浅色竖带）vs 修复后 | 一次性分支还原旧 `(0,0)` 复制截“前”，回退截“后” | 模块 2 视口偏移段 | 18007 个错位像素 vs 0/2；不要直接改工作区 |
| 04 | `04-gi-off.png` / `04b-gi-pt.png` | Cornell Box：GI 关闭 vs 渐进 PT | `--gi-self-test` 或样例工程同机位 | 模块 3 开头 | 间接反弹、粗糙反射、可见发光面 |
| 05 | `05-gi-ssgi-ddgi-pt.png` | 同机位三档 GI（SSGI/DDGI/PT realtime） | 同一相机逐档切换截图 | 模块 3 三档对比 | 标注分辨率/曝光/构建/模式 |
| 06 | `06-gi-debug-indirect.png` + `06b-gi-probes.png` | debug 11（GI indirect）与 debug 12（probe 标记） | `--debug-view 11/12 --frames N --capture-temp` | 模块 3 debug 视图段 | HEAD 的 probe 标记是小圆点；说明 12 仍执行 probe update |
| 07 | `07-aa-off-fxaa-taa.png` | 同机位高对比边缘裁剪：Off/FXAA/TAA | `--aa-self-test` 的 1440×900 捕获或编辑器实拍 | 模块 5 AA 段 | 与 192×144 的 ROI MAE 分开写，不混一句话 |
| 08 | `08-pcf-2x2-vs-4x4.png` | 4×4 PCF vs 2×2 PCF 阴影边缘裁剪 | 同场景切 Shadow method | 模块 5 阴影段 | 4096²、固定偏移不抖；说明选择是会话状态 |
| 09 | `09-frame-inspector.png` | Profiler/Frame Inspector 实际界面 | 编辑器实拍 | 模块 6 | 标出 Pass 计时/资源/Draw 列表 |
| 10 | `10-content-asset-ui.png` | 内容浏览器终态或 Asset Details/网格 Slot | 编辑器实拍 | 其他变化段 | 只一张，说明 UI 不展开 |
| GIF | `11-gi-method-switch.gif` | 视口里连续切 GI method，看画面变化 | 真实桌面连续录屏 | 模块 3 末尾 | 3–6 秒、10–12 fps、800–960 px；不变速、不拼帧 |

不合格就换：历史 `docs/images/*` 只能当构图参考，不能当本期运行证据；不能把静态结果拼成“实时操作”。

## 7. 文档漂移与发布前修整

写正文前二选一：先修公开文档再引用，或正文只引用口径正确的那几份。

| 类 | 位置 | 漂移 |
| --- | --- | --- |
| 阴影分辨率 | `README.md`（L92/L333/L343）、`docs/RenderPipeline.md`（L62/L198/L246） | 仍写 2048²、特性表缺 `ShadowMapPCF16`；实现已是 4096² + 4×4 默认 |
| 阴影方案列表 | `docs/EditorGuide.md:282` | 缺 4×4 PCF（新默认） |
| PCF 覆盖口径 | `Scene.hlsl:483-485` 注释、`ShadowMethods.md`、`Architecture.md` | 写“约 8×8 texel”，按源码推导约 5×5 |
| GI 算法枚举 | `GlobalIllumination.md` 末尾 | 仍写“枚举只有 Disabled 与 Path tracing”，与四种方法矛盾；文末还有重复段落 |
| 硬件光追旧说法 | `HardwareRayTracing.md`、`Architecture.md`、`RenderingDevelopment.md` | 仍写“无运动重投影/未实现完整 DX12 场景后端”，与 23bab37、6a243b2 冲突 |
| 示例参数 | `PathTracing_CornellBox/README` vs `.raproject` | README 仍是 4 spp/1024，工程实际 16 spp/65536/12 bounces |

## 7.1 文档漂移修复清单（已验证行号，2026-11-21）

这些是公开文档，修完会形成一组独立提交；不要和用户正在进行的 GI 改动混在一起。行号取自当前提交 `26aaf1f` 附近的文件，修完以实际行号为准。

| # | 文件:行 | 现状 | 应改为 |
| --- | --- | --- | --- |
| 1 | `README.md:92` | 「阴影有九种接法……共用一张 2048² × 2 切片深度数组」 | 十种接法（加 4×4 PCF）；4096² × 2 |
| 2 | `README.md:333` | Sandbox 说明「金属反射与 2048² 阴影」 | 4096² 阴影；GI/阴影参数按当前 `.raproject`（4/512/4 或实测值） |
| 3 | `README.md:343` | 渲染管线图「2048² × 2 Texture2DArray」 | 4096² × 2 |
| 4 | `docs/RenderPipeline.md:62` | ShadowMap「2048² 方向光深度数组」 | 4096²；并在特性表（约 L246）补 `ShadowMapPCF16` 行 |
| 5 | `docs/RenderPipeline.md:198` | 「设置 2048² 视口」 | 4096² |
| 6 | `docs/EditorGuide.md:282` | Shadow method 列表缺 4×4 PCF（新默认） | 补「4x4 PCF（默认）」并说明 2×2 仍保留给低开销预览 |
| 7 | `docs/ShadowMethods.md:11`、`:15` | 「16 次双线性比较覆盖约 8×8 texel」 | 统一为「16 次双线性比较，每个比较自带 2×2 texel 邻域，合并覆盖约 5×5 texel」；或只写「16 次比较」不写覆盖数 |
| 8 | `docs/Architecture.md:224` | 同样写「约 8×8 texel 覆盖」 | 与 ShadowMethods 同步口径 |
| 9 | `Shaders/Private/Scene.hlsl:483-485` 注释 | 「effective footprint is eight texels wide」 | 与文档同步（约 5 texel），避免注释与文档再次互相证明错误 |
| 10 | `docs/GlobalIllumination.md` 末尾（约 L194-200） | 仍写「枚举只有 Disabled 与 Path tracing」「逐物体运动向量仍待扩展」；文末还有重复的「单矩形发光面示例」段落 | 改成四种方法；删除“仍待扩展”旧说法（23bab37 已有逐物体）；合并重复段落 |
| 11 | `docs/HardwareRayTracing.md:3`、`:53`、`:89` | GI method 只列 Disabled/Path tracing；「尚未实现完整 DX12 场景后端切换」；「仍无空间 reuse」 | 四种方法；原生 D3D12 已接入（写清实验性边界）；`restirSpatialReuse` 已存在但只是邻域平均 |
| 12 | `docs/RenderingDevelopment.md`、`docs/Architecture.md` 相关段 | 仍写「无运动重投影」 | 实时 GI 已有相机/逐物体重投影；TAA 仍无逐物体 MV（分开说） |
| 13 | `Projects/PathTracing_CornellBox/README.md` | 写 4 spp／1024／8 bounces | 与 `.raproject` 一致：16 spp／65536／12 bounces（或反过来把工程改回 README，但不要两头不一致） |

修完后跑一次公开文档链接/关键词检查：`2048`、`8×8`、`九种`、`无运动重投影`、`只有 Disabled` 应不再出现在旧语境里。

## 8. 决定与剩余待办

已定：

1. **版本**：对外 `v0.4.0`；程序内 `0.2.0` 不动。
2. **模块**：6 个技术节。
3. **档位**：GIF 单文件 ≤ 4,000,000 字节。
4. **预览**：已发在个人站 <https://captainrex0428.github.io/blog/restarengine-devlog-03/>（站点提交 `e3a5c38`，首次上线 `a676038`，Actions 部署成功）。预览页含 20 张截图（17 PNG + 3 JPG）和 3 条 GIF。

待定／待办：

1. 文章短主题（`重启 RestArtEngine DevLog 03｜<短主题>`）；建议「渲染管线：RHI、硬件光追与实时 GI」。
2. 发布日。原定 2026-11-23 已过，等正文定稿再定日期和文件名。
3. 终点：当前 `21f06ed`，工作区还有构建助手改动；冻结时打 `DevLog03` 标签。
4. 按 §7.1 修公开文档漂移。
5. 引擎恢复后补：阴影同机位、GI probes、相机运动与设置操作 GIF；材质编辑器截图随 3 个新提交重拍。
6. 发布后回填底稿并做知乎／手机预览。

## 9. 风险

- 2026-11-30 21:47 起停止启动引擎（用户要求）。之前的多次启动干扰了前台，留下了未命名场景和加载窗尺寸的问题；后续截图必须等引擎状态确认后再做，不能边跑边改工作区。
- 证据分两层：`9aa4e87` 构建上实测的可以直接写；历史构建、任务记录里的数字要带 commit 和配置，不能外推。
- 171 个提交按时间讲会变 changelog，必须按模块合并；10-27 的 39 个资产/编辑器提交和 11-20 的 21 个 GI 修复提交都要压缩。
- 文档漂移会被熟悉 UE/DXR 的读者抓住，尤其 2048²→4096² 和 GI 枚举两处。
- 仓库外临时日志（11-19 的 DXR stdout/err）不能入库，也不能截图进正文。
- 10M 三角形、4096 阴影、ReSTIR 三组数字来自不同配置，不能拼成一句话。
- 材质图界面在 `9aa4e87` 之后又改了（输入声明、HLSL 提示），现有截图只能标为旧构建。
