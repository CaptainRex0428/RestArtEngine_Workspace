# DevLog03 审计补充：GI 质量轮（2026-11-20～11-29）

> 只读审计记录，仅本地，不提交、不发布。审计对象是提交历史与任务记录，不是工作区。
> 审计日期：2026-11-30（Asia/Shanghai）。引擎区间：`26aaf1f..9aa4e87`（HEAD=`9aa4e87`，2026-11-30 01:38）；本页只负责其中 **2026-11-20～11-29 的 GI 质量轮**，即 `2df9527..a67a339`。
> 证据分级沿用 [ZhihuSeries](ZhihuSeries.md) §3.4：**A**＝本轮亲自构建/运行并观察；**B**＝代码/文档/历史运行记录存在但本轮未运行；**C**＝计划。
> **本轮没有构建、没有运行引擎、没有截图、没有改任何被跟踪文件。** 任务目录与 `artifacts/gi-review/` 里的数字全是历史证据（B）；要写进正文的“现在能”必须在 HEAD 上重跑升 A。
> 工作区有未提交改动（`CMakeLists.txt`、`CMakePresets.json`、`README.md`、`scripts/`、`cmake/`、`RestArtEngine.lua`、`Projects/PathTracing_CornellBox` 与 `Projects/Sandbox` 的工程/场景/材质），**全部不计入结论**；`git diff HEAD -- docs/` 为空，本页引用的文档即 HEAD 版本，源码引用也以 `git show HEAD:` 为准。

## 0. 口径与结论摘要

| 项 | 值 |
| --- | --- |
| 上期审计终点 | `26aaf1f`（2026-11-20 18:23，SSGI/软件 DDGI 修复），见 [audit-devlog03-gi.md](audit-devlog03-gi.md) |
| 本期区间 | `26aaf1f..9aa4e87`，共 **51** 提交（`git rev-list --count`） |
| 其中 GI 质量轮 | **43** 提交（`2df9527..a67a339` 含两端共 46 个，去掉 3 个非 GI：`027b45a` 构建、`6e7e017` editor 测试、`c7ffd4f` 合并） |
| 区间内非 GI | `027b45a`、`6e7e017`；`a67a339` 之后 5 个（`4b38651`/`92f75dc` 启动着色器进度、`5c9ace6`/`093fc9e`/`9aa4e87` 材质图），均不计入本页 |
| GI 质量轮首/末 | `2df9527` 2026-11-20 20:00 probe 真实球体 → `a67a339` 2026-11-29 23:51 暗色光泽反射与静止子像素累积 |
| 任务记录 | `local/docs/tasks/2026-11-23-gi-review/`：README + v1–v15；另 [RealtimeGiVerification](../experience/RealtimeGiVerification.md) 为验收方法经验 |
| 历史运行证据 | `artifacts/gi-review/`（本机忽略目录，约 4522 张图 + JSON/日志；11-23～11-29 生成），**不在仓库内**，不能当公开链接 |
| 读过的快照 | `git log/show/diff`（只读）、`git show HEAD:<path>` 的 GI 文档/头文件/`SceneRenderer.cpp`/`ProjectSettings.cpp`/GI shader、任务 v1–v15、`DevelopmentStatus.md` 顶部、`artifacts/gi-review` 的清单与关键 JSON |

**一句话结论**：11-20～11-29 这一轮把 GI 从“四种方法、能出图”推进到“**五种方法 + 三档质量 + 共享软件金属反射 + 世界体素 GI + 可量化的图像质量验收**”。可验证的实质变化是：软件 DDGI 的 composite 从 probe tracing 中拆出并写进 AA 源目标；DDGI 升级为可配置 SH-L1/L2 入射辐照度并加能量上限；SSGI 改成线性 HDR、可见性 march、半分辨率、逐物体运动、多弹射、方差自适应滤波，并接入屏幕空间与 DXR 镜面；新增 Software world GI（体素探针）作为第五种方法；软件金属反射在 SSGI/DDGI/SoftwareWorld 三方法间共享；DDGI 探针换真实实例化球体、网格变化重置 atlas；诊断侧补齐同步帧/桌面合成率与 VSync 持久化。质量数字（时间极差 P95、像素差、命中率、GPU 毫秒）都留在任务目录与 `artifacts/gi-review/`，属 **B**；本页没有 A。

### 证据总判定（先给结论）

| 断言 | 当前等级 | 说明 |
| --- | --- | --- |
| 五种 GI 方法、能力矩阵、三档质量、反射回退、debug/EV 视图 | **B（源码+HEAD 文档交叉确认）** | 见 §2；`docs/GlobalIllumination.md` 与代码一致 |
| 43 个提交的逐条变化与替代关系 | **B（git 历史）** | 见 §1；只读 `git show/log` |
| v1–v15 的图像质量/GPU 数字 | **B（历史运行记录）** | 任务 md + `artifacts/gi-review/` 的 BMP/JSON/日志；对应构建/提交见表 §3.1；本轮未复跑 |
| HEAD `9aa4e87` 的画面、稳定性、性能 | **C/未验证** | 没有本轮构建与运行；工作区另有未提交工程/构建改动 |
| `a67a339`（暗色光泽反射 + 子像素累积） | **B（仅代码/文档/测试代码）** | 提交晚于 v15（23:34），任务目录无 v16、`artifacts/gi-review/` 无对应产物；只有 `AntiAliasingSmoke` 代码与 `docs/AntiAliasing.md` |
| 跨 GPU/跨场景泛化、低端档位、动态角色 | **缺失/未验证** | 全部数字只来自 RTX 5060 + Cornell（少量 Sandbox）；见 §6 |

## 1. 逐提交表

### 1.1 GI 质量轮提交（43 个，按时间）

类型：**功**＝运行时功能，**修**＝修复，**档**＝文档，**测**＝测试/验收脚本，**构**＝构建。  
“被替代/收敛”只写 GI 语义；仍保留为可选项的不算删除。

| 提交 | 日期时间 | 类型 | 一句话变化 | 被后续替代/收敛 |
| --- | --- | --- | --- | --- |
| `2df9527` | 11-20 20:00 | 功 | probe debug 改真实实例化球体：RHI 加 per-instance attribute + `drawIndexedInstanced`（D3D11/D3D12），`GI probes` 用内置 Sphere 的 debug LOD、按 atlas 辐照度染色 | 保留；替换 `4e9a8dc` 的 billboard 圆点，旧审计 §6.4 的工作区改动在此落地 |
| `d311996` | 11-20 20:11 | 修 | grid dims/spacing/auto-fit 变化时清 raster probe atlas、debug 球实例缓存并 bump `giHistoryEpoch`，DXR probe history 同步重置 | 保留 |
| `2fff0f3` | 11-20 20:27 | 修 | SSGI 参数改动当帧生效：历史键排除纯设置变化，改设置只 bump epoch/重置历史，不再等若干帧 | 保留 |
| `e42fef4` | 11-20 20:28 | 档 | 文档写明 SSGI 立即更新历史 | 文档 |
| `0addad7` | 11-21 11:06 | 修 | 软件 DDGI 拆两段：Deferred 先输出 direct-only，probe update 从 direct copy 追踪（24 步），独立 `DDGI composite` 再叠回 SceneColor | 机制保留；被 `333c936` 修目标、`eef5db0` 改 SH 布局 |
| `333c936` | 11-21 11:50 | 修 | composite 写 `rasterDestinationImage`（AA 源目标）而非被 AA resolve 覆盖的图，Lit 下软件 DDGI 不再“看不见” | 保留；pipeline tests 覆盖 |
| `cbacf03` | 11-21 11:53 | 档 | 文档记录 DDGI composite 的 AA 目标 | 文档 |
| `b097159` | 11-22 01:02 | 修 | 软件 DDGI 平滑：方向 8→64 + per-probe 旋转、atlas 与上帧邻域混合、接收端 3×3×3 软滤波，消点状/岛状亮斑 | 保留；SH 投影后由 `eef5db0` 改布局、`77046e6`/`870667a` 加强滤波 |
| `aa5a2dc` | 11-22 01:03 | 档 | 文档记录软件 DDGI 平滑 | 文档 |
| `39c52ec` | 11-22 01:10 | 修 | 饱和场景能量上限：composite 去掉 ×2 增益，新增 `BoundProbeIndirect` 按直接光亮度限制间接亮度 | 保留；由 `2297926` 复用到硬件路径 |
| `2297926` | 11-22 01:11 | 修 | 同一能量上限用于硬件 DDGI | 保留 |
| `eef5db0` | 11-22 02:53 | 功 | DDGI 改**严格 SH-L1 入射辐照度**：atlas 4096×32、每 probe 4 texel 存线性 radiance；DXR 线性投影、软件路径加 `ProbeLinearSource`；接收端 8 probe 插值算 `E(N)`、`albedo/π·E`，线性空间 composite 后一次 `DisplayColor` | atlas 布局被 `587b921` 扩为 9216×32 并可 L2；SH 语义保留 |
| `e8a6ca5` | 11-22 03:09 | 档 | 文档记录 SH-L1 入射辐照度 | 文档 |
| `587b921` | 11-22 22:22 | 功 | `probeShOrder`（1/2）可配置；atlas 9216×32（L1 4 texel、L2 9 texel）；切换自动失效 atlas/history 并调写 viewport；接收端支持 L1/L2 clamped-cosine | 保留 |
| `77046e6` | 11-23 00:13 | 修 | composite 前加 3×3×3 Gaussian SH 系数邻域滤波，消大墙面低频块状斑 | 被 `870667a` 的逐轴可见性显示滤波取代（旧的屏幕空间邻域分支仍在，世界探针走新分支） |
| `d632278` | 11-23 00:13 | 档 | 文档记录 probe atlas 滤波 | 文档 |
| `34b5e67` | 11-23 00:52 | 功 | SSGI 改线性 HDR 源 + 可见性感知 march：cosine 半球方向、前向 depth march、front-face/thickness 复核、off-screen 环境 fallback | 保留；被 `e672b08` 扩展 |
| `e672b08` | 11-23 01:27 | 功 | SSGI 半分辨率可见性 trace、逐物体上一帧世界位置（t16）、一次上帧间接光二次反弹 | 保留；镜面与滤波由后续提交继续改 |
| `cdbd3ea` | 11-23 01:27 | 档 | 文档记录 SSGI 线性/可见性/运动/半分辨率 | 文档 |
| `e554fe3` | 11-23 01:43 | 功 | SSGI 屏幕空间间接镜面：半分辨率 SSR、roughness 抖动、Fresnel/roughness 衰减、Environment miss | 保留为 DXR 不可用时的软件 SSR；金属解析/体素回退由 `30fe89a`/`cc76181` 扩展 |
| `a3fe3d1` | 11-23 01:43 | 档 | 文档记录屏幕空间间接镜面 | 文档 |
| `42cbf37` | 11-23 02:55 | 功 | P0：native DXR reflection-only dispatch 供 SSGI 用；DXR 关闭时低分辨率软件 DDGI probe update 作 off-screen fallback | 保留；hybrid 路由由 `9150b36` 补 |
| `552c48e` | 11-23 02:56 | 档 | 文档记录 P0 DXR 反射与 probe fallback | 文档 |
| `9150b36` | 11-23 03:01 | 功 | hybrid DXR 反射经 `CopySubresourceRegion` 拷进 RHI 反射目标，供 SSGI 消费 | 保留 |
| `8f7dd2c` | 11-23 03:01 | 档 | 文档记录 hybrid DXR 反射路径 | 文档；此提交是任务 `2026-11-23-gi-review` 的起点 |
| `01feb96` | 11-26 20:01 | 功 | **质量轮主提交**（+2674/−1364）：shader 拆 `ScreenSpaceGi.hlsli`/`ProbeGridGi.hlsli`/`ProbeLighting.hlsli`；SSGI 降噪/重投影/自适应、DDGI 历史权重/软滤波、软件 DDGI 交点复核与空间重建；DXR 镜面稳定方向与按表面采样；三档质量与 `resolveGiQuality`；`ProjectSettingsRules` 抽离；ProbeLinearRadiance/Reflection GI 资源；UI 状态与档位 | 后续 `5cd9ab7`（方差自适应）、`a3ac5e3`（世界体素）、`30fe89a`/`cc76181`（共享软件反射）、`870667a`/`a67a339` 继续改；文件结构保留 |
| `6cb5c89` | 11-26 20:01 | 测 | 新增 `app/GlobalIlluminationSmoke.cpp`（665 行）与 `scripts/Test-DdgiImageQuality.ps1`、`Test-SsgiCeilingImageQuality.ps1`、`Test-SoftwareGiResponsiveness.py`；`HardwareRayTracingSmoke` 扩展 | 保留；`800dc4a` 扩展 |
| `380a447` | 11-26 20:01 | 档 | 公开文档写质量档、镜面反射、验证入口（`GlobalIllumination.md` 160 行改动） | 部分段落被 `cc76181`/`870667a`/`a67a339` 继续更新 |
| `5cd9ab7` | 11-27 18:16 | 功 | SSGI 漫反射重建按射线方差与重投影覆盖率自适应：低方差收 3×3、首帧/运动用 7×7 高斯；trace 输出 alpha 写相对标准误差 | 保留 |
| `a3ac5e3` | 11-27 18:16 | 功 | **Software world GI 首版**：可见 Actor 三角形按材质槽保守体素化、软件 DDA 更新表面辐亮度、世界空间探针；静态探针按 4 帧轮换预算；新增 `SoftwareWorld` 方法、`WorldVoxelCoverage.h`/`WorldProbeScene.inl`/`WorldProbeGi.hlsli` | 保留；`0131419` 修曲面暗斑、`30fe89a` 接软件镜面、`dcb2aad` 静态复用 |
| `800dc4a` | 11-27 18:20 | 测 | 自测覆盖屏外 GI、运动响应、质量档；新增 `tests/WorldVoxelCoverageTests.cpp`；`--world-gi-self-test` 扩展 | 保留 |
| `c7c0937` | 11-27 18:26 | 测 | D3D12 单测覆盖 GI 常量槽 b10 合法、b11 越界 | 相邻；CTest 由 30→31 |
| `0131419` | 11-29 13:12 | 修 | 软件世界探针曲面暗斑：接收面沿法线外移 ≤半格、27 点二次 B 样条、按到切平面有符号距离连续衰减；只改世界路径 | 保留；HEAD 行为 |
| `5243f64` | 11-29 13:30 | 功 | VSync 持久化到 `UiPreferences`（`vsync=on/off`）+ `--vsync/--no-vsync` 单次覆盖 + 帧轨迹打印 `Presentation:`/`Last resolved scene GPU frame` | 保留 |
| `bb44eb3` | 11-29 13:33 | 功 | D3D12 双提交槽、常量独立对齐上传切片、各自 fence 保护；ImGui 平台提交重叠 | 相邻（GI 性能前提）；保留 |
| `dcb2aad` | 11-29 13:35 | 功 | 静态软件世界探针在角度采样收敛后复用 SH/显示图集（迟滞 0.89 时 260 次更新后），省 86.4 万条/帧 DDA 射线；改动世界探针管线 | 保留；`870667a` 补“图集重建后重新计数” |
| `51cb90c` | 11-29 13:37 | 修 | D3D12 保留 split-pass 附件、次级 UI texture ID | 相邻；保留 |
| `360808d` | 11-29 13:39 | 功 | 诊断识别同步帧：帧轨迹记录 VSync 状态/场景目标/视口，并用 `DwmGetCompositionTimingInfo` 报告桌面合成率 | 保留 |
| `30fe89a` | 11-29 13:44 | 功 | 软件金属反射对**世界几何**求解：≤12 个内置单材质图元按实例矩阵解析求交、命中沿反射视线着色，混合网格回退世界体素 | 保留；`cc76181` 推广到 SSGI/DDGI |
| `0058576` | 11-29 13:47 | 修 | 保留静态世界探针前先保留已收敛的间接光（避免复用瞬间回退到单帧估计） | 保留 |
| `cc76181` | 11-29 22:03 | 功 | 三种光栅 GI（SSGI/DDGI/SoftwareWorld）**共享同一套软件反射**：全分辨率接收点、简单场景解析交点、混合场景世界体素回退；项目设置显示“上一帧实际采用的镜面几何” | 保留；HEAD 行为 |
| `870667a` | 11-29 23:33 | 修 | 世界探针显示图集独立空间滤波（各轴两侧共用一次体素可见性查询、有表面即截断；每轴 ≥16 格取 2 邻居，否则 1），原始有符号 SH 仍用于时间积累；图集重建后重新计数，避免沿用上一代收敛计数 | 保留；HEAD 行为（v15 对应提交） |
| `a67a339` | 11-29 23:51 | 修 | 暗色光泽反射平滑（FXAA 在亮度不足时改用局部对比度最大通道做边缘搜索）+ TAA 静止时按 16 相位 Halton 逐像素累积子像素样本、抖动序号与历史帧号解耦、AA 场景键纳入 DXR 反射/阴影开关 | **HEAD**；晚于 v15，任务目录无记录，只有代码/文档/smoke 代码 |

### 1.2 同区间非 GI（不计入，避免误算）

| 提交 | 日期 | 说明 |
| --- | --- | --- |
| `027b45a` | 11-26 20:01 | 构建：Rider 发现 VS 2022 C++ 工具链（`.idea` 模板、`Build.lua`、`scripts/Generate-RiderToolset.ps1`） |
| `6e7e017` | 11-26 21:39 | 经 `c7ffd4f` 合并进来的 `test(editor)`：前台激活与夹具清理 |
| `c7ffd4f` | 11-27 19:25 | 合并 `origin/master`（第二父 `6e7e017`） |
| `4b38651`/`92f75dc` | 11-30 | 启动着色器加载进度/耗时（非 GI） |
| `5c9ace6`/`093fc9e`/`9aa4e87` | 11-30 | 材质图持久化、DX11/DX12 求值、编辑器预览（非 GI） |

### 1.3 被后续替换/演进的中间方案（写正文不要当现状）

| 中间方案 | 提交 | 被谁收敛 | HEAD 现状 |
| --- | --- | --- | --- |
| probe debug 平面圆点 billboard | `4e9a8dc`（11-20，上期区间） | `2df9527` | 真实实例化球体：每个球按自身 SH 与球面法线显向，暗探针保留淡轮廓 |
| 软件 DDGI 在一个 pass 里“先追踪再合成” | `0addad7` 之前 | `0addad7` 拆 direct-only → probe tracing → composite | 两段式；composite 目标再经 `333c936` 指向 AA 源目标 |
| DDGI atlas 4096×32、固定 L1 | `eef5db0` | `587b921` | 9216×32，`probeShOrder` 1/2，L1 4 texel / L2 9 texel |
| 3×3×3 Gaussian 屏幕邻域滤波 | `77046e6` | `870667a` 的逐轴可见性显示滤波 | 世界探针走 `FilterWorldProbeSH`；原始 SH 历史与显示图集分离 |
| SSGI 固定 5×5 空域重建 | `01feb96` | `5cd9ab7` 方差/覆盖率自适应 3×3↔7×7 | 半分辨率 trace 写噪声 alpha，滤波按局部误差选核 |
| SSGI 镜面只在屏幕空间 | `e554fe3` | `42cbf37`（DXR）、`30fe89a`/`cc76181`（软件解析/体素） | 三档反射共享：DXR / SSR+primitives / SSR+voxels |
| 软件金属反射只服务 Software world GI | `30fe89a` | `cc76181` | SSGI、DDGI、SoftwareWorld 共用 |
| 静态世界探针每帧重追 86.4 万条 DDA | `a3ac5e3` | `dcb2aad`+`0058576`+`870667a` | 收敛后复用显示图集；图集重建重新计数 |
| 早期“DXR-capable 后端关硬件光追就报 DDGI 不可用” | `3733d68`（上期） | `26aaf1f`（上期） | 软件光追 fallback；`2df9527` 起额外有真实球体可视化 |

## 2. 最终行为（以 HEAD=`9aa4e87` 为准）

### 2.1 编辑器里能选到的 GI 方法

入口：`Project → Project Settings... → Rendering`（F3）。`src/Editor/ProjectSettings.cpp:180` 的下拉字面量：

- `Disabled`
- `Path tracing`
- `Screen space (SSGI)`
- `Probe grid (DDGI)`
- `Software world GI (voxel probes)`

项目 JSON 值：`disabled` / `pathTracing` / `screenSpace` / `probeGrid` / `softwareWorld`（`docs/GlobalIllumination.md:255`）。  
状态标签由 `ProjectSettingsRules.h:9–53` 决定：`Off` / `Path tracing` / `SSGI` / `DDGI` / `Software world GI`；执行形态另显示 `DDGI (DXR probes)`、`DDGI (screen-space probes)`、`DDGI (reflections only)`、`SSGI + DXR reflections`、`Software world GI (voxel probes)`、`Software world GI (reflections only)`。镜面来源显示 `DXR` / `SSR + software primitives (metals)` / `SSR + world voxels (metals)` / `Off`（`Active in last scene frame`、`Scene reflections`、`Active quality`，`ProjectSettings.cpp:202–206`）。

### 2.2 能力矩阵（方法 × 后端/路径）

| 方法 | 严格 D3D11 | 混合 D3D11+DXR | 原生 D3D12 | 路径/目标 | 更新 | 消费/输出 |
| --- | --- | --- | --- | --- | --- | --- |
| Disabled | ✓ | ✓ | ✓ | 任意 | — | 硬件预览可单独用 DXR 反射/阴影 |
| Path tracing | **不可用**（请求 DXR；编辑后端/硬件时自动切回 Disabled） | ✓ Progressive/Realtime | ✓ Progressive/Realtime | Forward/Deferred 均可接收 | Progressive 累积 / Realtime 线性 HDR 间接光 | 渐进输出整图；实时给 Forward/Deferred 合成 |
| SSGI | ✓（软件屏幕追踪；DXR 关时低分辨率 probe fallback） | ✓ + 可选 DXR 镜面 | ✓ + 可选 DXR 镜面 | **只 Deferred**；Forward 报不可用 | 固定 Realtime | trace/composite 写回 SceneColor，写下一帧漫反射历史 |
| DDGI | ✓（屏幕空间探针 + 软件反射） | ✓ DXR 探针 + 可选 DXR 镜面 | ✓ | **只 Deferred** | 固定 Realtime | atlas → Deferred 采样；探针与镜面可独立开关 |
| Software world GI | ✓（体素软件追踪 + 软件反射） | ✓ + 可选 DXR 镜面 | ✓ | **只 Deferred** | 固定 Realtime | 世界体素辐亮度 → 场景探针 → 接收面；镜面独立 |

关键代码：`rasterGiMethod` 只按方法判断（`SceneRenderer.cpp:2014–2015`）；`deferredGiView = diagnosticMainScene && path==Deferred`、`diagnosticMainScene = !offscreenTarget`（`1902`、`2062`）。因此**HEAD 的光栅 GI 也支持运行时主视图**（旧审计“只在编辑器/离屏目标”已过时）；Forward 仍不可用（`Readme`：`This method requires the Deferred G-buffer.`）。  
硬件门槛：`projectBackendAllowsHardware` 仅 `D3D11Dxr`/`D3D12`（`ProjectSettingsRules.h:63–66`）；编辑后端或关硬件时路径追踪被改写为 Disabled，SSGI/DDGI/SoftwareWorld 保留请求（`68–94`）。`docs/GlobalIllumination.md:24` 与代码一致。  
材质图会让 DXR 通道停用（`hardwareMaterialCompatible = hardwareDepthCompatible && !graphMaterial`，`SceneRenderer.cpp:2040`），此时屏幕命中用材质图，体素回退用固定材质参数（状态原因见 `2334–2335`）。

### 2.3 质量档位（Quality tier）

UI 标签：SSGI 为 `SSGI quality`，probe 类为 `DDGI quality` / `World probe quality`（`ProjectSettings.cpp:246,262`）；下拉顺序 `Custom | Low | Medium | High`（`226–232`）；JSON 键 `screenSpaceQuality`、`probeQuality`，值 `custom|low|medium|high`（`GlobalIllumination.h:30–40`）。**默认 Custom**；缺失字段按 Custom 读取。

预算是“每帧局部副本”，切回 Custom 恢复作者值（`resolveGiQuality`，`GlobalIllumination.h:117–154`）：

| SSGI 档 | 每个半分辨率采样点方向数 | 每条屏幕射线最大步数 | 探针回退（网格/方向/步数） |
| --- | ---: | ---: | --- |
| Low | 2 | 6 | 6×3×6 / 12 / 6 |
| Medium | 4 | 12 | 8×4×8 / 24 / 8 |
| High | 8 | 24 | 12×6×12 / 32 / 12 |
| Custom（初始值） | 4（1–8） | 8（1–32） | 8×4×8 / 24 / 8 |

| DDGI/世界探针档 | 网格（探针数） | 每探针射线数 | SH | 软件每射线最大步数 | 每帧探针射线数 | 软件步进上限/帧 |
| --- | --- | ---: | --- | ---: | ---: | ---: |
| Low | 8×4×8（256） | 8 | L1 | 6 | 2,048 | 12,288 |
| Medium | 12×6×12（864） | 16 | L1 | 8 | 13,824 | 110,592 |
| High | 16×8×16（2,048） | 32 | L2 | 12 | 65,536 | 786,432 |
| Custom（初始值） | 16×8×16（2,048） | 16（1–32） | L1 | 24（1–24） | 32,768 | 786,432 |

补充事实：`resolveGiQuality` 只改预算字段，不改 `method`/贡献开关；`probeScreenSpaceSteps` 与 `DXR probe` 无关，只影响软件屏幕探针；世界探针的体素网格最长轴取 `clamp(2×max(probeGrid),16,64)`，Low/Medium/High 对应 16/24/32 格（`docs/GlobalIllumination.md:180`、代码 `SceneRenderer.cpp:2261–2264`）。

### 2.4 软件世界 GI 与 DDGI/SSGI 的关系

- **方法位置**：`SoftwareWorld` 是第五种 `GlobalIlluminationMethod`，与 `ProbeGrid` 同属 `isProbeGi`（`GlobalIllumination.h:11–15`），共用 `probeQuality`/探针网格/射线数/SH 阶数预算。
- **传输不同**：DDGI 的漫反射供光来自屏幕空间探针（无 DXR）或 DXR probe rays；SoftwareWorld 来自**软件体素场景**：可见 Actor 三角形按材质槽保守体素化，世界 DDA 更新表面辐亮度，探针 DDA 采样离屏与屏外表面（`WorldProbeGi.hlsli`、`WorldProbeScene.inl`）。它能接收屏外供光，但精度受体素尺寸限制。
- **探针历史不同**：两者都跨帧积累 SH，但世界探针用 512/1024 方向（L1/L2）成批投影、收敛后复用显示图集（省 864,000 条/帧 DDA 射线），并额外做一次显示滤波；DDGI 屏幕探针有 4 帧轮换预算，DXR 探针逐帧全量。
- **镜面共享**：自 `cc76181` 起三种光栅 GI 用同一套软件反射（`SSR+primitives` 或 `SSR+voxels`），SoftwareWorld 不再独占软件金属倒影；DXR 可用且开启 `Ray-traced reflections` 时三者都可走 DXR 反射。
- **回退关系**：SSGI 无 DXR 反射时用低分辨率屏幕探针补低频反弹（`probeFallbackGi`）；DDGI 无 DXR 时用屏幕空间探针；SoftwareWorld 无 DXR 时全部软件。三者互斥（一次只选一种 method）。

### 2.5 DXR/SSR 反射开关与回退

- `Indirect specular (reflections)`：每种 GI 的镜面贡献总开关；关掉后 Lit/GI indirect 仍可合成反射，漫反射探针照常（DDGI/SoftwareWorld）。
- `Ray-traced reflections`（`hardwareRayTracingReflections`）：只有硬件光追开启且（GI 关闭，或光栅 GI 且 `indirectSpecular`）时可编辑（`ProjectSettings.cpp:154–171`）。路径追踪由自身 `Indirect specular` 控制，不受此复选框支配。
- 判定顺序（`SceneRenderer.cpp:2073–2077`）：`dxrAvailable`（主场景 + 材质深度兼容 + 后端允许 + 项目硬件开关 + 管线就绪 + 设备支持 + 本帧未失败）→ `hardwareReflection = dxrAvailable && rasterSpecular && hardwareRayTracingReflections` → 否则 `screenSpaceSpecular = rasterSpecular && !hardwareReflection`（软件 SSR）。
- 软件镜面几何（`SceneRenderer.cpp:2194–2222`）：当场景全部由 **≤12** 个内置单材质、无材质图、深度兼容、analytic 的球/平面/立方体组成（ray object ≤32），走 `primitives` 解析求交；否则走 `voxels`：先屏幕内命中，剩余权重沿同一方向查世界体素。状态区显示 `Scene reflections` 的真实来源。
- DXR 反射只做**一层**物体倒影、使用当前帧；需要逐级反射/倒影内完整间接光时文档指向路径追踪。DDGI 的 `SSR distance/steps/thickness` 默认 2 m / 8 步 / 0.2 m，对应 `screenSpaceRadius/screenSpaceSteps/screenSpaceThickness`。
- 渲染路径：`Deferred 实时 GI` 先产出两张线性 HDR：直接漫反射副本与光栅光照基底；启用间接镜面时先从基底移出环境镜面，由选定反射通道的未命中部分补回，最终 HDR 合成、统一曝光与显示转换后进 AA（`docs/GlobalIllumination.md:99`）。

### 2.6 debug/EV 视图

视口 debug combo 13 项（`src/Editor/SceneEditor.cpp:3721`），GI 相关两项：

- **GI indirect**（`debugView=11`）：只显示间接贡献，背景黑；Rendering 面板 `Indirect view EV` 可加 0–4 EV（`1 EV = ×2`，只作用于显示，`SceneRenderer.cpp:2114`；项目不保存）。关闭间接镜面可单看互染，关闭间接漫反射可单看倒影。
- **GI probes**（`debugView=12`）：Lit 场景叠加实例化探针球；每个球按自身 SH 与球面法线显示方向/颜色，暗探针保留淡轮廓；该视图持续更新探针，镜面通道暂停。
- 其他 debug 视图会暂停光栅 GI；`--debug-view 11|12 --frames N --capture-temp` 可在无编辑器时复现（`MinimalApp.cpp:872–875`，范围 0–12）。
- `GI effective` 状态与原因实时显示（`Active in last scene frame`、`reason`）。HEAD 文案已重写为实际路径：`SSGI.`、`SSGI with screen-traced probe fallback.`、`DDGI with DXR probe rays and directional visibility.`、`DDGI with screen-space probe rays. Off-screen geometry is unavailable to probes.`、`World-space probes trace voxelized scene geometry in software.`、`Diffuse probe update is off.`（`SceneRenderer.cpp:2328–2340`）。旧审计 D8/D12 的“previous-frame color / 只在编辑器离屏”文案已消失。

### 2.7 验收脚本与自测入口（HEAD 仓库内）

| 入口 | 覆盖 | 文件/位置 |
| --- | --- | --- |
| `--raster-gi-self-test --backend d3d11|d3d11Dxr|d3d12 [--hardware-rt]` | 首帧/稳定帧、实际路径与特性矩阵、零增益回光栅基底、间接调试曝光、档位、热编译成功/失败保留/恢复、TAA 历史边界 | `app/GlobalIlluminationSmoke.cpp` |
| `--software-gi-self-test` | Cornell SSGI/屏幕 DDGI 冷启动与改灯帧序列（1/4/8/32/64 帧）、移动镜头、GPU 时间戳、颗粒/新露出像素 | 同上 + `scripts/Test-SoftwareGiResponsiveness.py` |
| `--world-gi-self-test` | 屏外供光墙红/蓝换色、灯移动、薄隔墙、近摄镜球倒影、导入墙分槽、`roomResizeRecovered`、关灯阶跃 | 同上；报告 `world-gi.json` |
| `scripts/Test-DdgiImageQuality.ps1` | 1281×721 `ddgi-dxr-medium-indirect-ev3.bmp`：天花板残差 <9%、地板 <12%、16 px 折线天花板 <9%/地板 <14%、漫反射球近黑 <1% | 119 行，见脚本 |
| `scripts/Test-SsgiCeilingImageQuality.ps1` | 1281×721 `ssgi-{screen,dxr}-medium-indirect-ev3.bmp`：弧边落差 P90 <10（屏幕）/<6（DXR）、球上方亮度 >40、红/绿墙 tint >12 | 109 行，见脚本 |
| `--project-settings-self-test` | ImGui 实际点击档位/反射开关/迟滞、切间接视图、保存重载 | `app/HardwareRayTracingSmoke.cpp` |
| `--gi-self-test` / `--hardware-rt-self-test` | 路径追踪收敛、颜色溢出、两光栅接收端、硬件配置交互 | 既有入口 |

`GlobalIlluminationSmoke` 的报告键包括 `ceilingTemporal`（FXAA+3.61× 间接强度、预热 32 帧、连读 16 帧的 8×8 色块时间极差 P95）、`hysteresisEdit`（迟滞拖动/落 0 再回 1 的 16 帧误差）、`ddgiReflections`、`ddgiDxrTiming`、`roomResizeRecovered`、`sharedReflections/platform`。CTest 在本轮由 30/30 升到 **31/31**（`c7c0937` 起），v13/v14/v15 均记 31/31（B）。

### 2.8 源码入口（HEAD）

| 位置 | 内容 |
| --- | --- |
| `include/RestArtEngine/Renderer/GlobalIllumination.h:11–15` | 五种 method 枚举 + `isProbeGi` |
| `.../GlobalIllumination.h:30–40` | `GlobalIlluminationQuality` 与 JSON key |
| `.../GlobalIllumination.h:117–154` | `resolveGiQuality`：SSGI/DDGI 预设解析与 Custom clamp |
| `.../GlobalIllumination.h:156–182` | `SoftwareReflectionGeometry`、`GlobalIlluminationStatus`（含 `effectiveQuality`、`usesHardwareProbeTrace/Reflections`、`screenProbeUpdatePeriod/RayBudget`、`usesWorldSpaceProbes`、`softwareReflectionGeometry`） |
| `include/RestArtEngine/Editor/ProjectSettingsRules.h:9–94` | 方法/档位/执行/反射标签、后端能力与编辑依赖 |
| `src/Editor/ProjectSettings.cpp:180` | GI method 下拉 5 项 |
| `src/Editor/ProjectSettings.cpp:202–206,222–232,246–306` | 状态行、GI indirect/EV、质量档、SSGI/DDGI/世界探针参数与提示、SSR 参数 |
| `src/Renderer/SceneRenderer.cpp:1902,2014–2077` | 主场景/Deferred/GI method、SSGI/DDGI/世界 GI、反射判定 |
| `SceneRenderer.cpp:2194–2222` | 软件镜面 ≤12 primitives 解析路径与 voxel 回退开关 |
| `SceneRenderer.cpp:2249–2257` | `worldProbeGi`/`hardwareProbeGi`/`rasterProbeGi`/`probeFallbackGi` |
| `SceneRenderer.cpp:2315–2341` | 光栅 GI 的 effective/reason 字符串 |
| `SceneRenderer.cpp:2261–2264,2505` | 世界体素分辨率、512/1024 方向预算 |
| `SceneRenderer.cpp:3035–3036` | `softwareReflectionGeometry` 实际值 |
| `Shaders/Private/Scene.hlsl:133,856–858` | include `ProbeLighting.hlsli`、`WorldProbeGi.hlsli`、`ProbeGridGi.hlsli`、`ScreenSpaceGi.hlsli` |
| `Shaders/Private/ProbeGridGi.hlsli` | `ProbeVisibility`（Chebyshev）、`EvaluateProbeSH`（Geomerics L1/L2）、`ProbeIrradiance`（bias + 27 点 B 样条）、`ScreenProbeRay`、`PSProbeSpatialFilter`/`FilterWorldProbeSH` |
| `Shaders/Private/ScreenSpaceGi.hlsli` | `SsgiReadHistory`、`PSSsgiDiffuseFilter`（方差/覆盖率自适应）、`PSScreenSpaceGi`、SSR 与软件镜面 |
| `Shaders/Private/WorldProbeGi.hlsli` | `TraceWorldVoxels` DDA、`WorldProbeRay`、`PSWorldProbeLighting` |
| `Shaders/Private/ProbeLighting.hlsli` | `ProbeSHBasis`/`ProbeCosineBasis`/`ProbeSamplePhase`/`ProbeDirectionFromPhase`/`ProbeDistanceWeight`/`ProbeUpdateWindow` |
| `Shaders/Private/AntiAliasing.hlsli` | FXAA 通道对比度边缘搜索（`a67a339`）；TAA 静止子像素累积在 `AntiAliasing.inl` |

## 3. 质量数字（全部 B，历史证据）

### 3.1 任务记录 → 构建/提交/验证范围

| 记录 | 日期 | 对应引擎构建/提交 | 验证范围与产物 |
| --- | --- | --- | --- |
| `v1` | 11-24 | 基线 `8f7dd2c` + 隔离工作区 | 首轮 513×385 Cornell 读回；D3D11/原生 D3D12；发现问题清单；`artifacts/gi-review/baseline/` |
| `v2` | 11-24 | 同上 | 1281×721 三后端 GPU 计时、0–4 EV 调试曝光、首帧/档位/零贡献断言；接收掩模首轮失败（保留 `v2/d3d11/raster-gi.json`） |
| `v3` | 11-24 | 同上（源码未提交） | 三后端 `raster-gi.json` passed、validation 0：严格 D3D11 6 组、原生 D3D12/混合各 12 组；颜色传递 125,211 地板像素；GPU 中位数；CTest 30/30；`delivery/cornell-gi-comparison.png` |
| `v4` | 11-24 | 同上 | 中档 DXR 白斑/格纹：逐轴拟合、27 点 B 样条、非负 L1；`blotches/verified/*`、`temporal-d3d12.json`；D3D11 6 组、混合/原生各 12 组 passed，validation 0；CTest 30/30 |
| `v5` | 11-25 | 同上 | Cornell 录屏频闪与 DXR 反射颗粒；8×8 色块时间极差 P95、相邻帧像素差；迟滞滑块双向；`recordings/` |
| `v6` | 11-25 | 同上 | 天花板弧带来源分通道/屏蔽供光对照；无源码修改；`ceiling-arc/` |
| `v7` | 11-25 | 同上 | 弧带修复：外弧落差 P90、区域二阶差、时间极差；三后端 6/12/12 通过；`ceiling-arc/before-after.png`、`temporal-and-cost.json` |
| `v8` | 11-25 | 同上 | DDGI 独立金属反射：换色/MAE/纯金属掩模 32,923 px、屏外 19° 对照；三后端 6/12/12；`ddgi-reflections/cornell-metal-reflections.png`、`offscreen/offscreen-reflection.json` |
| `v9` | 11-25 | 同上 | 软件 DDGI 色斑与 SSGI 首帧响应：首帧/第 4 帧二阶差、距 64 帧误差、改灯 1/4/8 响应、GPU；`software-realtime/{baseline,candidate-VI}` |
| `v10` | 11-25 | 同上 | 软件 GI 颗粒与金属球倒影缺口：5/9/17 px 残差、转动第 16 帧、SSR 暗孔面积；`software-noise/refined`、`ssr-rings/ssr-final-metrics.json` |
| `v11` | 11-27 | **`380a447` 基线 + `5cd9ab7`/`a3ac5e3`，测试 `800dc4a`** | 自适应更新/世界体素/屏外供光；三分辨率 GPU 表、新露出像素、墙角梯度、换色差分；`adaptive-world/`、`world-space/final/` |
| `v12` | 11-29 | **`0131419`** | 曲面暗斑：P99 亮度亏损 3.50→1.33（门槛 2.50）、球面红均值；D3D11/原生 D3D12 各验证；`world-sphere-spots/` |
| `v13` | 11-29 | **`5243f64..0058576`**（v13 自述） | 镜球倒影解析精度、静态探针复用、D3D12 双提交、VSync/帧率；`mirror-frametime/performance.json`、`cornell-editor-comparison.png` |
| `v14` | 11-29 | **`cc76181`** | SSGI/DDGI 共享软件金属反射：命中/漏中/墙外响应、双槽导入墙、128 帧编辑器画面；`shared-mirrors/{d11,d12}/world-gi.json`、`cornell-ssgi-ddgi.png`；CTest 31/31 |
| `v15` | 11-29 | **`870667a`** | 世界空间 GI 平面光斑：天花板/后墙残差 RMS（1/8/280 帧）、编辑器裁剪区；严格 D3D11 + 原生 D3D12 `--world-gi-self-test` 通过、`roomResizeRecovered=true`、validation 0；CTest 31/31 |
| （无记录） | 11-29 | `a67a339` | 暗色光泽反射 + 静止子像素累积；只有代码/`docs/AntiAliasing.md`/`AntiAliasingSmoke` 代码，**无任务记录、无 `artifacts/gi-review` 产物** |

> v1–v10 的数字对应“`8f7dd2c` + 未提交工作区”，这些工作区代码后来在 **11-26 20:01 的 `01feb96`（+ `6cb5c89`/`380a447`）** 一次性落地（本审计用函数签名交叉核对：`01feb96` 的 `ScreenSpaceGi.hlsli`/`ProbeGridGi.hlsli` 已包含 v9/v10 的 3×3↔7×7 滤波、步段交点复核等）；不要把 v3–v10 的数字错误标注成某个 11-24 的提交。v11 之后能对上具体提交。

### 3.2 时间极差 / 空间残差（可直接引用的 B 数字）

| 指标（条件） | 修复前 → 后 | 记录 |
| --- | ---: | --- |
| SSGI+DXR 反射，天花板 8×8 色块 16 帧极差 P95（2768×1191，FXAA，5.78× 漫反射） | 12.43 → 0.77 | v5 |
| DXR DDGI（迟滞 0.86）同上 | 9.27 → 0.81 | v5 |
| DXR DDGI（迟滞 0.50）同上 | 28.71 → 4.38 | v5 |
| 屏幕 DDGI（迟滞 0.86）同上 | 14.24 → 1.27 | v5 |
| SSGI+DXR 天花板相邻帧单像素差 P95 | 11.00 → 0.72 | v5 |
| 金属球下半区四邻高频残差（缎面 / 镜面） | 3.15/4.03 → 0.41/0.78 | v5 |
| SSGI 天花板弧带外弧落差 P90（满标 255） | 6.31 → 1.73 | v7 |
| 弧带区域 8×8 二阶差幅值 P95 | 2.105 → 0.476 | v7 |
| SSGI 天花 8×8 极差 P95（对照图） | 0.77 → 0.55 | v7 |
| 软件 DDGI 天花首帧 8 px 二阶差 P95 / 第 4 帧 | 13.55→4.14 / 9.47→2.96 | v9 |
| 软件 SSGI 同上 | 11.00→4.34 / 6.34→2.62 | v9 |
| 软件 DDGI/SSGI 首帧距第 64 帧的 32 px 平均亮度差 | 3.44→2.16 / 6.20→2.77 | v9 |
| 改灯后 1/4/8 帧响应（DDGI / SSGI） | 63/84/88% 与 84/91/95% | v9 |
| 软件 SSGI / 软件 DDGI 完整 Lit 首帧颗粒 P95（8 位码值） | 1.56→0.61 / 1.28→0.51 | v10 |
| 转动第 16 帧 Lit 颗粒 | 1.27→0.55 / 1.08→0.43 | v10 |
| SSR 金属球倒影暗孔面积（120/82/601 px） | → 0 / 0 / 0，信号保留 98.4/86.9/95.8% | v10 |
| 世界空间 GI 天花板残差 RMS（1/8/280 帧） | 7.02→2.20 / 1.77→0.87 / 0.85→0.72 | v15 |
| 后墙残差 RMS（1/8/280 帧） | 3.37→1.02 / 0.93→0.40 / 0.38→0.32 | v15 |
| 编辑器天花板裁剪区第 4 帧残差 / 平均 RGB | 2.83 → 0.97 字节；68.68 → 69.24 | v15 |
| 近摄球面暗斑 P99 亮度亏损 | 3.50 → 1.33（门槛 2.50） | v12 |
| 天花板弧边落差 P90（脚本，屏幕 / DXR） | 14.16/9.38 → 6.41/3.12（门槛 10/6） | v7/v8 |

`artifacts/gi-review/world-spots/raw-self/world-gi.json`（11-29 23:31，`passed:true`、`validationErrors:0`）与 v15 数字一致：天花板 7.0179/1.7667/0.8518、后墙 3.3684/0.9294/0.3752（1/8/280 帧），可作为数字可追溯的旁证。

### 3.3 像素差 / 命中率 / 能量（B）

- **颜色互染**（v3，原生 D3D12，125,211 个地板像素，红/蓝通道均值）：SSGI 0.0524/0.0325 → 0.0328/0.0517；屏幕 DDGI 0.0421/0.0275 → 0.0278/0.0415；DXR DDGI 0.0837/0.0597 → 0.0608/0.0821（红墙/蓝墙互换）。
- **屏外换色**（v11，窄视角供光墙红蓝互换，可见 Albedo 变化 0 像素）：地板 软件 0.19445/0.05481/0 vs DXR 0.18643/0.05096/0；灰球 0.06242/0.02367/0 vs 0.09098/0.04852/0（近灯/远灯/隔板）。
- **新露出像素**（v11）：灰球移开后 4564 px（1281×721），原遮挡与新稳定 SSGI RGB 平均差 28.36 个 8 位码值，第 1/4 帧误差 2.33/1.24；1080p/1440p 为 11,610/21,924。
- **金属倒影**（v13/v14）：镜中邻球 913/941 → 941/941，外侧误中 18/16,644 → 0；墙内命中 962/4721 → 4721/4721，墙外换色响应 5/12,534 → 82/12,534；两方法（SSGI/DDGI）均达到同一组命中数，`metalDiffuseOnly` 为 0。
- **双槽导入墙**（v13/v14）：只改第二材质槽时镜内 1806 px 随色变、3213 px 保持。
- **反射信号**（v10）：三处倒影保留 98.4% / 86.9% / 95.8%。
- **DDGI 能量上限**：去除 composite ×2 增益并 `BoundProbeIndirect` 后，纯红/纯绿饱和场景不再被探针推成“自发光盒子”（`39c52ec`/`2297926` 的提交说明，B；无独立像素表）。

### 3.4 GPU 时间（B；RTX 5060，除非另注）

| 条件 | 数字 | 记录 |
| --- | --- | --- |
| 1281×721 原生 D3D12，主光栅帧中位数，16 样本（Low/Med/High） | SSGI 屏幕 0.74/1.17/3.45 ms；屏幕 DDGI 0.51/0.51/0.59 ms；DXR 探针 dispatch 0.07/0.16/0.27 ms | v3 |
| 全分辨率 DXR 镜面（同场景，单独） | ≈0.60 ms | v3 |
| 中档 DXR 探针 dispatch / DDGI composite | 0.334 ms / 0.446 ms | v4 |
| SSGI 的 DXR 反射 dispatch / 光栅 SSGI 合成 | 0.632→1.714 ms / 0.254→0.436 ms（v4→v5） | v5 |
| DXR DDGI dispatch / DDGI 合成 | 0.314 ms / 0.448 ms | v5 |
| SSGI 漫反射追踪 pass（开 DXR 镜面前后） | 0.587→0.584 ms（无额外成本） | v7 |
| 仅探针 / 仅反射 / 同时（原生；混合） | 0.314/1.693/1.979 ms；0.319/1.692/1.977 ms | v8 |
| 软件 DDGI / 软件 SSGI 主光栅 GPU 中位数（v9 修复引入回退） | 1.41→1.98 / 1.28→1.88 ms；DDGI 步进≈1.01 + SH 滤波≈0.08；SSGI 合成≈0.87 | v9 |
| 全效果主光栅 GPU（SSGI / 软件 DDGI） | 1.87→1.88 / 1.97→2.66 ms | v10 |
| 1281×721 静置 DDGI/SSGI；转动 DDGI/SSGI（峰值） | 2.47→1.72 / 1.90→1.84；2.46→2.43（2.68）/ 1.86→1.85（2.07） | v11 |
| 1080p 同四项 | 4.06→3.15 / 4.32→4.15；3.86→4.01（4.19）/ 4.40→4.21（4.50） | v11 |
| 1440p 同四项 | 6.05→5.07 / 7.63→7.27；6.00→5.91（6.77）/ 7.35→7.29（7.66） | v11 |
| 1440p 静置探针追踪 pass / SSGI 半分辨率滤波 | 1.10→0.30 ms / 1.24→1.06 ms | v11 |
| 320×192 纯间接光，静态世界探针复用前后 | 0.801→0.071 ms（20 个稳态 GPU 样本中位数） | v13 |
| 完整编辑器（2768×1191 场景目标，实际视口 2205×647） | VSync 开：32.01→32.00 FPS（240 帧）；VSync 关：76.73→467.66 FPS（1000 帧），帧间隔中位数 12.93→1.89 ms，P95 15.36→4.60 ms；桌面合成率 32 Hz | v13 |
| 320×192 世界 GI 稳定帧（`world-div.json`） | `medianGpuFrameMs` 0.0735；`DDGI composite` 0.0267；`GI linear lighting` 0.0274 | `artifacts/gi-review/world-spots/raw-self/world-gi.json` |

注意：表中“主光栅帧”只覆盖 RHI 光栅时间戳区间；DXR dispatch 单独计时，不含加速结构构建/历史复制/队列同步；整帧还含 CPU、提交与呈现。任何 FPS 数字都绑定 RTX 5060 + Cornell/编辑器布局 + Debug 构建，不能外推。

### 3.5 验证覆盖（B）

- **三后端**：严格 D3D11、混合 D3D11+DXR、原生 D3D12。v3/v4/v7/v8 的 `--raster-gi-self-test` 分别为严格 D3D11 **6 组**、混合/原生各 **12 组**，报告 `passed:true`、图形验证错误 0（v3/v4/v7/v8 均记录）。
- **CTest**：v3/v4/v5/v8/v9/v10 记 30/30（v7 只记三后端 6/12/12 与 FXC/DXC，未记 CTest）；v13/v14/v15 记 **31/31**（`c7c0937` 新增 D3D12 GI 槽位单测）。
- **软件路径**：v9 在“关闭硬件”的原生 D3D12/严格 D3D11/混合（主光栅为 D3D11）三种启动配置下做软件 GI 专测 + raster GI 回归，validation 0、DXR dispatch 0；v12 严格 D3D11 与原生 D3D12 的 P99 相同。
- **构建**：v3 起 CMake + Premake Debug 双构建；v11 起 CTest 31/31、安装包检查；v13 记录 `Validate-Render` 通过。
- **Shader 编译**：FXC `ps_5_0` 与 DXC `ps_6_0` 离线编译多轮；FXC 仍报告既有 PCSS 循环变量重名/分支未初始化告警（不是本轮引入）。

## 4. 现有截图/GIF 候选

所有 `artifacts/gi-review/` 内容都在**忽略目录**，不在仓库、不能发布为公开链接；作为 DevLog03 配图前必须重跑并升 A（同一终点 commit、同一机位/曝光、记录 exe SHA256 与命令）。尺寸/体积已在本机核对。

| 候选 | 内容 | 截图方式 | 体积/尺寸 | 能否直接当 DevLog03 配图 |
| --- | --- | --- | --- | --- |
| `delivery/cornell-gi-comparison.png` | 四列同视角：场景曝光 + 下排 +3 EV 单独间接光（SSGI/屏幕 DDGI/DXR DDGI 等） | `--raster-gi-self-test` 三后端 + 拼图 | 300.5 KB | v3 产物（11-23），结构最像“正文对比图”；需在 HEAD 重拍 |
| `ceiling-arc/before-after.png` | SSGI 天花弧带修复前后（实际 DXR 镜面开启的完整 Lit） | 固定第 100 帧，D3D12 2768×1191 | 115.2 KB | 适合讲“空间质量 vs 时间稳定”；需重拍 |
| `ddgi-reflections/cornell-metal-reflections.png` | 金属球倒影：探针/SSR/DXR 组合对照 | `--raster-gi-self-test --hardware-rt` | 407.8 KB | 适合“镜面三路径”；需重拍 |
| `software-realtime/candidate-VI/lit-first-frame.png` | 软件 GI 冷启动首帧（SSGI/DDGI） | `--software-gi-self-test` | 603.4 KB | 适合“首帧响应”；需重拍 |
| `software-noise/refined/` | 5/9/17 px 颗粒与 SSR 暗孔对照图 | 同机位读回 + 掩模 | 目录 | 适合颗粒讨论；需重跑脚本 |
| `adaptive-world/`、`world-space/final/{d3d11,d3d12}/*.bmp` | 屏外供光墙红/蓝换色、地板/灰球/隔板 | `--world-gi-self-test` 320×192 | 每个 BMP 245,814 B | 适合“屏外供光”量化；需重跑 |
| `world-sphere-spots/compare.png`、`sphere-lit-comparison.png` | 曲面暗斑前后近摄 | 近摄 + 纯间接/法线 | 196.7/150.7 KB | 适合 v12 坑；需重拍 |
| `mirror-frametime/cornell-editor-comparison.png` | 完整编辑器实拍（含 UI）对比 | 固定 Cornell 镜头、编辑器 2205×647 视口 | 91.7 KB | **是少数带编辑器 UI 的 GI 图**；适合“实际编辑器帧率”段；需重拍 |
| `shared-mirrors/cornell-ssgi-ddgi.png`、`ssgi-overview.png` | SSGI/DDGI 共享软件金属反射 | `--world-gi-self-test` 128 帧 | 95.6/85.7 KB | 适合“反射共享”；需重拍 |
| `world-spots/`（`final-*`、`raw-self`） | 世界空间 GI 平面前后、逐帧残差 | `--world-gi-self-test` 320×192 | 每个 BMP 245,814 B + `world-gi.json` | 适合 v15 坑；需重拍 |
| `blotches/verified/d3d12/*.bmp`、`temporal-d3d12.json` | DDGI 白斑/格纹档位矩阵（低/中/高，Lit/indirect/+3EV） | `--raster-gi-self-test` | 3.69 MB/BMP | 适合档位对照；需重拍（1281×721） |
| `recordings/before-after.webp` | Cornell 录屏前后（SSGI+DXR 反射 / DXR DDGI） | `--frames 112` 采集 | **5,180,216 B** | **超过发布上限 5,000,000 B，不能直接发布**；需重新编码（或裁剪/降帧）后同一证据重跑 |
| `recordings/comparison-poster.png` | 录屏海报帧 | 同上 | 269.6 KB | 可当静态替代；需重拍 |
| `docs/images/gi-compare.png`、`pathtracing-cornell.png`、`sandbox.png`、`hrt-compare.png` | 公开文档已用图（GI off vs PT、Cornell 渐进 3840 spp、Sandbox 实时 GI、硬件对比） | 10-31 构建 | 0.43–1.29 MB | **仓库内已存在**，可复用但必须标“10-31 旧构建/B”，不能当质量轮现状 |

结论：
1. 质量轮**没有一张已提交到仓库的图**；所有候选都在忽略目录，且大多是无 UI 的 320×192/1281×721 自测图。
2. 正文最值得补拍的三张：① HEAD 上同机位 **Off / SSGI / DDGI(DXR) / DDGI(软件) / Software world GI / PT** 多列对比（可参考 `cornell-gi-comparison.png` 的构图）；② debug 11 与 12（真实球体探针）；③ F3 设置页（GI method 5 项 + 质量档 + `Scene reflections`）实际截图。
3. 录屏必须重跑并控制在 ≤5,000,000 字节；现有 `before-after.webp` 已超标。
4. 隐私/署名：截图应固定 Cornell 隔离工程，不使用用户 Sandbox 资产（工作区 Sandbox 材质/场景仍改过，不能当样张）。

## 5. 建议正文切分与素材

### 5.1 GI 部分 2 节（承接 DevLog03 方案 A 的“三档 GI”与“降噪/ReSTIR”，按质量轮重写）

**GI-1《GI 不再只有三档：软件世界探针与共享镜面》**（700–900 字）
- 现状→改动：`2df9527`（探针可视化）→`01feb96`（质量层与三档）→`a3ac5e3`（Software world GI 第五种方法）→`cc76181`（共享软件镜面）：方法从 PathTracing/SSGI/DDGI 扩到 **5 种**（加 Software world GI）；质量档 Low/Medium/High/Custom；软件 DDGI 拆两段、atlas 9216×32 + SH-L1/L2 + 能量上限；SSGI 线性 HDR/可见性 march/半分辨率/逐物体运动/多弹射；三种光栅 GI 共享软件金属反射（≤12 primitives 解析 / 体素回退），DXR 反射仍是可选上层。
- 源码：`GlobalIllumination.h:11–15,117–154`、`ProjectSettingsRules.h:9–53`、`SceneRenderer.cpp:2194–2222`。
- 证据（B→需 A）：F3 设置页、`Scene reflections` 状态、三种镜面来源对照图；GPU 表只引 v3/v8/v11/v13 的同条件数字。
- 边界：SSGI/DDGI/SoftwareWorld 只 Deferred；Forward 不可用；体素精度限制薄面；DXR 只做一层倒影；路径追踪仍要求 DXR。
- 取舍：为什么“共享反射”而不是第四套镜面代码；为什么世界探针是独立 method 而不是 DDGI 的开关。

**GI-2《把 GI 从“能出图”改到“经得起看”：时域、空间与验收》**（800–1000 字）
- 现状→改动：`0addad7`/`333c936` 修软件 DDGI 自反馈与被 AA 覆盖；`b097159`/`eef5db0`/`587b921`/`77046e6` 改 SH 与滤波；`5cd9ab7` 方差自适应；`0131419` 曲面暗斑；`dcb2aad`/`0058576`/`870667a` 静态复用与图集生命周期；`a67a339` 暗色光泽与静止子像素。
- 证据（B）：时间极差 P95（12.43→0.77 等）、弧带 P90（6.31→1.73）、颗粒 P95（1.56→0.61）、残差 RMS（7.02→2.20）、命中率（941/941、4721/4721、误中 0）；三个验收脚本的门槛（DDGI 9%/12%/1%；SSGI 10/6、亮度>40、tint>12）。
- 源码：`ScreenSpaceGi.hlsli` 的 `PSSsgiDiffuseFilter`/`PSScreenSpaceGi`、`ProbeGridGi.hlsli` 的 `EvaluateProbeSH`/`ProbeVisibility`/`FilterWorldProbeSH`、`AntiAliasing.inl` 子像素累积。
- 公式：见 §5.3。
- 边界：单 GPU/单场景；低迟滞仍波动；屏外/薄壁漏光；运行时光栅 GI 与 TAA 组合（v13 之后）仍缺独立验收。
- 坑：见 §6.2。

叙述原则：不按 commit 顺序写；按“缺陷→定位手段→修改→量化→边界”写。两节都用“旧审计/上期结尾还只有三档、且 DDGI 刚有软件 fallback”作起点。

### 5.2 可贴源码片段候选（5–20 行，路径＋提交）

| 编号 | 位置 @ HEAD | 行数 | 说明 |
| --- | --- | --- | --- |
| S1 | `include/RestArtEngine/Renderer/GlobalIllumination.h:11–15` + `117–121` | 10 | 五种 method + `isProbeGi` + 质量预设入口，讲“方法/档位是两份独立预算” |
| S2 | `src/Renderer/SceneRenderer.cpp:2194–2210` | 17 | `maxMirrorPrimitives=12` + 解析/体素回退判定，讲“为什么镜面要两条软件路径” |
| S3 | `src/Renderer/SceneRenderer.cpp:2062–2077` | 16 | Deferred/主场景 + SSGI/DDGI/反射/探针回退的组合判定 |
| S4 | `Shaders/Private/ProbeGridGi.hlsli` `EvaluateProbeSH` | 18 | 非线性 L1 重建（Geomerics），讲“线性 SH 会把曲面整片截黑” |
| S5 | `Shaders/Private/ProbeGridGi.hlsli` `FilterWorldProbeSH`（`870667a`） | 20（可删循环内两行） | 世界探针显示滤波 + 逐轴体素可见性截断 |
| S6 | `Shaders/Private/ScreenSpaceGi.hlsli` `PSSsgiDiffuseFilter` 的 trust/broad/kernel 段 | 12 | 方差/覆盖率自适应核宽 |
| S7 | `Shaders/Private/ProbeLighting.hlsli` `ProbeUpdateWindow` | 8 | 迟滞→有界历史窗口（直观、适合配图） |
| S8 | `src/Renderer/AntiAliasing.inl`（`a67a339`，`stationary` + `aaJitterIndex`） | 12 | 静止时逐像素累积子像素样本；抖动序号与帧号解耦 |

优先 S1+S2+S4+S7；要讲“AA 与 GI 互相影响”加 S8；要讲世界 GI 加 S5。

### 5.3 可配公式候选（2–5 个，每个对应代码）

1. **DDGI 历史窗口**（`ProbeLighting.hlsli` `ProbeUpdateWindow`）：
   `w_moving = 1 / max(1 - h, 1/1024)`，`w_settled = min(1024, 1 + 16·(w_moving - 1))`，`window = min(w_settled, w_moving + stableFrames)`。正文一句：“迟滞不是固定混合系数，而是有界平均窗口；0 取当帧、1 仍持续采样。”
2. **SH-L1 非线性重建**（`ProbeGridGi.hlsli` `EvaluateProbeSH`，Geomerics）：
   `E = mean·lerp((p+1)·q^p, 1, isotropic)`，`mean = max(0.2821·L0, 0)`，`c = saturate(|L1|/(√3·L0))`，`q = saturate(0.5 + 0.5·(L1·N)/|L1|)`，`p = 1 + 2c`，`isotropic = (1-c)/(1+c)`。说明“线性 L1 会在半球上出现负值；这里重建正瓣并保持球面均值”。
3. **Chebyshev 可见性**（`ProbeGridGi.hlsli` `ProbeVisibility`）：
   `v = σ²/(σ² + max(d - m - 0.06, 0)²)`，`σ² = max(E[d²] - E[d]², 0.0025)`，六方向按 `|dir|` 加权。说明“距离矩只压漏光，不产生遮挡阴影”。
4. **SSGI 自适应滤波**（`ScreenSpaceGi.hlsli` `PSSsgiDiffuseFilter`）：
   `trust = coverage·(1 - smoothstep(0.75,4,motionPixels))`，`broad = max(1-trust, smoothstep(0.04,0.30,noise))`，`kernel = lerp(narrow, gaussian, broad)`。说明“低方差且历史可信才用 3×3；首帧/运动自动变 7×7”。
5. **软件镜面能量合成**（`docs/GlobalIllumination.md:149–152` + `ScreenSpaceGi.hlsli`）：各追踪器输出入射辐射与命中权重，未命中部分采环境，接收面只乘一次 Fresnel/粗糙度权重。正文必须写“只有一层倒影、当前帧”。

### 5.4 读者可复现的小实验（3 步内）

1. 打开 `Projects/PathTracing_CornellBox`，F3 → Rendering：GI method 依次选 `SSGI` / `DDGI` / `Software world GI`，确认自动提示 `Use Deferred`，看 `Active in last scene frame` 与 `Scene reflections` 如何变。
2. 同场景切 `DDGI`，关闭 `Hardware ray tracing` → 状态应显示屏幕探针与软件反射；打开硬件但关 `Ray-traced reflections` → 探针 DXR、镜面软件；再开反射 → `DXR`。用视口 debug `GI probes` 看真实球体探针。
3. debug `GI indirect` + `Indirect view EV` 从 0 调到 +3，观察间接贡献（不影响 Lit/项目曝光）；再对比 `Test-DdgiImageQuality.ps1`/`Test-SsgiCeilingImageQuality.ps1` 的门槛与自测图命名。

## 6. 待验证清单与常见坑

### 6.1 必须重跑才能写成“现在能”（P0→P2）

| ID | 事项 | 现状 | 升 A 验收条件 |
| --- | --- | --- | --- |
| V1 | HEAD 五种 GI 的实际画面与状态 | 只有 v1–v15 历史（B） | 干净 Debug 构建，记录 commit/exe SHA256/GPU/驱动；严格 D3D11、混合、原生 D3D12 各跑 SSGI/DDGI/SoftwareWorld/PT，抓 `raster-gi.json` 与状态行 |
| V2 | v3–v10 的数字能否在 HEAD 复现 | 对应 01feb96 之前的隔离工作区 | 同机位 Cornell、同参数重跑三个图像脚本，比较时间极差/残差/命中率是否仍达标 |
| V3 | 软件世界 GI（voxel）在 HEAD 的屏外供光/镜面 | v11/v12/v13/v15（B） | `--world-gi-self-test` 严格 D3D11 + 原生 D3D12；检查 `world-gi.json` 的 `passed`、`roomResizeRecovered`、`sharedReflections`、`validationErrors=0` |
| V4 | 静态探针复用与图集重建（v13/v15） | 0.801→0.071 ms、残差 RMS 数字 | 统计复用时每帧省下的射线数、首帧/重建后第 2 帧与再次收敛的残差；确认窗口 resize 触发 |
| V5 | SSGI/DDGI/SoftwareWorld 在**运行时主视图**（`--no-ui` 全屏） | 代码支持，历史任务多跑编辑器目标 | `--project <fixture> --backend d3d12 --no-ui --frames 8`，确认 effective 与画面；补 Forward 不可用原因 |
| V6 | 三方法共享软件镜面（v14） | 只 RTX 5060 + Cornell | 两种 GI（SSGI/DDGI）× 三种后端；镜球命中/误中/墙外响应；确认 DDGI 在软件反射时仍执行 DXR 探针（如开启） |
| V7 | `a67a339` 暗色光泽反射 + 子像素累积 | 无任务记录、无产物 | TAA 静止/移动对比、暗色金属/有色轮廓 FXAA 前后、Xbox/PS 无关；确认 AA 场景键纳入反射开关后切开关不残影 |
| V8 | 低端/高质量档位的真实代价与画面 | v11 有 3 档 GPU 表，但低端档画面未单独验收 | Low/Medium/High 同机位图 + 主光栅 GPU 中位数；注明“档位不是画质承诺” |
| V9 | 动态场景/角色/其他 GPU | 未验证 | 移动 Actor、镜头连续运动的录屏（≤5,000,000 B）；至少一台非 5060 设备或明确写“未验证” |
| V10 | 性能口径统一 | v3–v13 的“主光栅/ DXR dispatch/编辑器 FPS”混用 | 每次重跑记录分辨率、视口、VSync、AA、质量档、DXR 开关、构建类型；不要跨表比较 |

### 6.2 常见坑（写作/复现时最容易被误导）

1. **“图像稳定”不等于“空间正确”**。v5 已把时间极差从 12.43 压到 0.77，但 SSGI 仍有固定天花弧带（v6/v7）；v13 静态复用把帧率拉满，天花仍有色斑，最后靠显示滤波与图集生命周期修（v15）。写正文时不要把“不闪”当成“对”。
2. **软件 DDGI 的两个连环坑**：先是在一个 pass 里对自己输出采样 → 红白块/过曝（`0addad7` 拆 direct-only → probe tracing → composite）；拆完后 composite 又写回被 AA resolve 覆盖的图 → “DDGI 看不见”（`333c936` 改 `rasterDestinationImage`）。这类“pass 目标/输入选错”不会报 validation error。
3. **探针估计的偏差需要显式补偿，但不能靠乘 2**：饱和场景 probe 间接光把场景推成“自发光盒子”，最终去掉 composite ×2、加 `BoundProbeIndirect`（`39c52ec`/`2297926`）；SH 线性 L1 在曲面会出现负瓣整片截黑，需要非线性重建（`eef5db0`/v4）。
4. **采样进度必须绑定图集生命周期**：迟滞滑块曾把整个 GI 配置纳入历史键，拖动就整卷重置（v5）；静态复用又把“上一代图集的收敛计数”沿用给新图集，单帧估计被过早缓存成永久斑块（`870667a`/v15）。凡是“复用/缓存”，都要同图集重建、窗口 resize、灯/几何/材质变更一起失效。
5. **屏幕空间方法的固定空间缺陷要用分来源对照定位**：天花弧带要靠“分开直接光/漫反射/镜面 + 屏蔽单个供光球”定位（v6）；金属球倒影暗孔要靠供光墙颜色掩模与暗孔面积（v10/v13）。只调节时域参数会把固定误差抹得像“稳定”。
6. **DXR 与软件路径不是同一画质**：DXR 探针可命中屏外/隐藏几何，屏幕探针不能；软件世界 GI 受体素尺寸限制，薄壁/小物件漏光；软件镜面只有一层、只做当前帧。写“三种方法”时必须同时写这些差异，不能用同一张图外推。
7. **反射开关的组合很多**：`Indirect specular`、`Ray-traced reflections`、`Hardware ray tracing` 三个开关 + 方法 + 后端 = 至少 8 种实际组合；只有 `Scene reflections` 显示的是“上一帧实际来源”。正文举例子时先固定组合，再谈画面。
8. **AA 与 GI 互相牵连**：`a67a339` 后 SSGI/SoftwareWorld/仅 DXR 探针的 DDGI 在 Deferred Lit 下支持 TAA；一旦启用并实际执行 DXR 镜面/实时 PT/独立硬件全图，TAA 请求退为 FXAA（`docs/AntiAliasing.md`）。用 TAA 截图讲 GI 时，必须说明 AA 档位与是否触发回退。
9. **能量/单位**：v3/v5 的亮度数字是 8 位显示码值或 0–1 显示域；`indirectDiffuseIntensity` 5.78/3.61 是艺术增益，不能与物理辐亮度混用；GPU 毫秒是时间戳区间，不是帧率承诺。

### 6.3 文档漂移（发布前建议修，不要照抄）

| ID | 位置 | 问题 |
| --- | --- | --- |
| QD1 | `docs/RenderingDevelopment.md:108` | “全局光照”行仍写“当前仅 PathTracing 算法及 Disabled；实时模式有空间滤波，无运动重投影，其他算法和后端尚未实现”——与 HEAD 五种方法、temporal 降噪、ReSTIR、软件世界 GI 全冲突 |
| QD2 | `docs/HardwareRayTracing.md:37` | 项目格式仍列 `disabled/pathTracing/screenSpace/probeGrid` 四个 method 值，缺 `softwareWorld`；同页对 SSGI/DDGI 反射的描述已被 `cc76181` 扩展，需核对 |
| QD3 | `docs/GlobalIllumination.md:232–246` | JSON 示例的缩进有 4 行顶格（`screenSpaceQuality` 等），不影响语义但会被正文引用；建议顺手修 |
| QD4 | `docs/RenderBackends.md:66–69`、`docs/Architecture.md:44,57,71–72`、`docs/EngineDistribution.md:60` | 仍用 `Projects/RayTracing_Simple` 作复现示例，该工程已在 `86dab47` 删除（当前示例只有 `Sandbox` 与 `PathTracing_CornellBox`）；不是本轮引入，但写 GI/后端复现命令时不能照抄 |

### 6.4 已知边界（写进各节末尾）

- SSGI/DDGI/SoftwareWorld 只 Deferred；Forward/运行时 Forward 不可用；运行时主视图 HEAD 已支持（与旧审计不同）。
- SSGI：屏幕外信息缺失、无逐物体运动向量以外的历史键、与光栅基底一样在线性 HDR 中合成后再统一曝光、粗表面有采样颗粒。
- DDGI：首帧无有效 atlas（第二帧起贡献）；DXR 探针固定 Fibonacci/相位方向、有 Monte Carlo 噪声、无 probe relocation；屏幕探针看不到屏外；薄壁/狭缝漏光（六方向距离矩限制）。
- Software world GI：体素密度限制薄面/小物件精度；几何变化触发 CPU 重建；动态大网格未实测；仅一次表面反弹。
- 镜面：软件解析路径只覆盖 ≤12 个内置单材质 analytic 图元；混合网格走体素回退；只做一层、当前帧；粗糙金属用半分辨率缓冲。
- 通用：无透明/折射、无发光材质、无体积散射、无环境重要性采样、无神经网络降噪；Vulkan/OpenGL/Linux/macOS 无 GI 执行路径。

## 7. 阅读覆盖与限制

- 读了：`local/docs/audit-devlog03-gi.md`（481 行全文）、`local/docs/tasks/2026-11-23-gi-review/README.md` 与 v1–v15 全文、`local/docs/experience/RealtimeGiVerification.md`、`local/docs/DevelopmentStatus.md` 顶部 120 行（11-20～11-30 GI 记录与提交号）、`local/docs/DevelopmentChanges-DevLog03.md`（模块提案与升 A 计划，11-21 版）。
- 读了 `git show HEAD:` 的：`docs/GlobalIllumination.md`（301 行全文）、`docs/RenderingDevelopment.md`（GI/后端段）、`docs/Diagnostics.md`（前 50 行与验收段）、`docs/RenderPipeline.md`（GI 资源/Pass 段）、`include/.../GlobalIllumination.h`、`ProjectSettingsRules.h`、`RenderDiagnostics.h`、`src/Editor/ProjectSettings.cpp`（GI UI 段）、`src/Renderer/SceneRenderer.cpp`（1900–2085、2194–2360、2890–3070 段）、`Shaders/Private/{ProbeGridGi,ScreenSpaceGi,WorldProbeGi,ProbeLighting}.hlsli` 的函数清单与关键实现、`Shaders/Private/AntiAliasing.hlsli`（`a67a339` diff）、`scripts/Test-DdgiImageQuality.ps1` 与 `Test-SsgiCeilingImageQuality.ps1` 全文。
- 读了 `artifacts/gi-review/` 的目录清单、关键产物尺寸/时间戳与 `world-gi.json` 全文；未逐张打开大图（BMP 共 4522 张），未逐个读 v3–v15 引用的所有 JSON 日志。
- 未做：构建、运行引擎、截图、GIF、修改被跟踪文件、commit/reset。工作区未提交改动（构建系统 + Cornell/Sandbox 工程资产）已按 §0 排除；若用户提交新的 GI 修复，先更新本页再写正文。
- 结论以 `9aa4e87` 提交为准；所有历史数字是 B，正文里“现在能”必须先按 §6.1 重跑升 A。
