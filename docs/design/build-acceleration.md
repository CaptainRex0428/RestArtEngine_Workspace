# RestArtEngine 构建加速方案：UBA-lite 与分阶段路线（提案，未实现）

**2026-12-31 核对。** 引擎 `9148bf0` 已发布[统一构建脚本与 FASTBuild 接入](../tasks/2026-11-30-build-assistant/README.md)。本机对象缓存和依赖失效已验收，真实双机分发未验收。下文的自研执行器保留为早期提案。

> 状态：**提案，未实现**，不含实现授权。除实验补丁外未改引擎代码。
> 讨论记录：[2026-11-30 讨论](../conversations/2026-11-30-uba-style-build-acceleration.md)；
> 实测数据：[构建加速试点](build-acceleration-pilot.md)；
> UBA 与生态调研：[UBA 调研笔记](../learning/uba-and-distributed-cxx-builds.md)。
> 文中路径用 `<repo>` 等占位，不记录本机绝对路径。

## 0. 结论先行

1. **能做，但不建议做成"UBA 的仿制品"。** UBA 是 UE/Horde 的构建任务执行层（action 调度 + 编译器进程文件系统虚拟化 + 可选缓存/VFS），解决的问题是"几万 TU、上千核、多平台"的规模问题，且代码受 UE EULA 限制不能移植。对本工程真正可复用的设计只有三件事：**动作缓存、路径归一化、可选的远端执行器**。
2. **本工程当前不需要分布式编译。** 实测（16 核 32 线程）：Debug 干净重建 **16.5 s**（premake 已开的 `/MP` 下），Release **68.3 s**，链接只占 **0.5 s**；公共头增量扇出 28/59 TU 时 **11.1 s**。Debug 端到端固定成本（MSBuild 调度、依赖库、链接、后处理）已占约 6 s，4 台机器把编译再摊薄也最多到 ~9–10 s（**< 1.5×**）。唯一有明显想象空间的是 Release（编译 63 s，3–4 台机器可到 ~2–4×），但 Release 全量构建频率低。
3. **当前真正的浪费不在"算力"，在别处**（按性价比排序）：
   - CMake 路径**没有开 `/MP`**：106.2 s vs 16.5 s，**6.4×**，改一行就能拿；premake 路径已有。
   - 无改动构建固定开销约 **7 s**：premake 的 postbuild 每次都启动 PowerShell 复制 DXC 运行时。
   - `build/` 下 21 个历史实验目录约 **20.7 GB**，每次构建都在为磁盘/杀软 I/O 付钱。
   - 公共头扇出：touch `TraceProfiler.h` 要重编 **28/59 TU**；而单 TU 成本大头是 `nlohmann/json`（21 个 TU 直接包含）。
4. **PCH 和 Unity 都不值得进主构建。** 在 `/MP` 之后：PCH Debug 1.13×、Release 1.02×；Unity Debug 1.19×、Release 1.02×，且全量 Unity 会因 17 个 smoke 驱动的匿名命名空间重名而失败，必须永久维护排除清单（实测 68 行编译错误）。
5. **建议路线**：Phase 0「构建卫生 + 补齐 `/MP` + 头文件治理」（半天到 1 天，零风险）；Phase 1「本地/共享动作缓存」（1–2 周，若痛点是切分支/CI/重复全量）；Phase 2「LAN 分布式」**不建议自研**，等真有 ≥3 台常驻机器时优先评估 FASTBuild/Incredibuild；UBA 级自研不做。

## 1. 概念澄清：UBA、联编、缓存不是一回事

| 名字 | 实际含义 | 解决什么 | 我们的结论 |
| --- | --- | --- | --- |
| **UBA**（Unreal Build Accelerator） | UE/Horde 的构建执行层：UBT 出 action graph，本地/远端 helper 执行编译进程，对编译器进程做文件系统虚拟化；配套实验性 action 缓存与 VFS 路径归一化 | 上万 TU、多平台、上千核的调度与复用 | 设计可借鉴，代码不可用（UE EULA）；规模不匹配 |
| **联编（jumbo / unity build）** | 把多个 `.cpp` 合并成一个翻译单元再编译 | 减少重复头解析、减少 TU 数 | 实测 1.19×（`/MP` 之上），不值得 |
| **分布式编译** | 把编译动作分发到多台机器执行 | 借更多 CPU 核 | 单机场景无收益；多机场景用现成工具 |
| **编译缓存** | 复用"相同输入"的 `.obj`（内容寻址） | 重复构建、切分支、CI、clean 重建 | 唯一值得自己做的薄层（Phase 1） |
| **PCH** | 预编译稳定的公共头 | 减少每 TU 头解析 | 实测 1.13×，不值得进主构建 |

"UBA 式工具"的合理中文表述应是**构建加速层**，不是"联编工具"；如果用户说的"联编"是指 jumbo，那答案是"测过了，不值"。

## 2. 现状证据（全部为本机实测，方法见试点报告）

### 2.1 规模与入口

- 引擎目标 **59 个编译单元**：`src/` 41 + `app/` 17 + `ImGuizmo.cpp`；另有 `ufbx`、`DearImGui`（7 TU）两个静态库目标。
- 入口两条：premake5 → 根 `RestArtEngine.sln`（主路径，Rider/VS）；CMake → `build/cmake-vs2022`（README「方式二」）。
- 配置：Debug / Release / Dist；premake 已开 `MultiProcessorCompile`（`/MP`），**CMake 路径没有**。
- 单 TU 平均 13 个 `#include`；26 个 TU 直接包含 `windows.h`，21 个包含 `nlohmann/json`。

### 2.2 实测数字（Debug 干净重建，`/m:32`）

| 变体 | 总墙钟 | 编译 | 链接 | 相对 CMake 现状 | 相对 `/MP` |
| --- | --- | --- | --- | --- | --- |
| CMake 现状（无 `/MP`） | 106.2 s | 100.4 s | 0.62 s | 1.00× | — |
| 现状 + `/MP`（≈ premake 路径） | 16.5 s | 10.73 s | 0.65 s | **6.44×** | 1.00× |
| + PCH | 14.6 s | 8.85 s | 0.62 s | 7.27× | 1.13× |
| + Unity（排除 app 与 ImGuizmo） | 13.9 s | 8.26 s | 0.51 s | 7.64× | 1.19× |
| + PCH + Unity | 13.9 s | 8.13 s | 0.52 s | 7.64× | 1.19× |
| Release + `/MP` | 68.3 s | 63.32 s | 0.47 s | — | 1.00× |
| Release + PCH + Unity | 66.7 s | 61.76 s | 0.41 s | — | 1.02× |

增量（touch `include/RestArtEngine/Core/TraceProfiler.h`，28/59 TU 重编，Debug）：`/MP` baseline **11.1 s**，PCH **10.1 s**。
独立复核：Lead 用默认选项重建 CMake 解决方案得 106.1 s（与试点 106.2 s 一致）；premake 路径在 header 被 touch 后增量 13.4 s，退出码 0。

### 2.3 成本结构（Debug，`/MP`）

- 编译 10.7 s（59 TU / 32 线程，约两轮）。
- 链接 0.65 s（4%）。
- 固定开销约 5.5–6 s（MSBuild 评估/调度、CMake 自定义规则、两个静态库、后处理）。
- 无改动构建（premake）约 7 s，其中 postbuild 的 DXC 复制平均每次都要起一个 PowerShell。
- 结论：**Debug 已经接近"单机上限"**；想再快只能减少固定开销和头解析，而不是加机器。

## 3. 值不值得做：ROI 判断

### 3.1 分布式天花板

以 Debug 为例：编译 10.7 s、固定 6 s。4 台同规格机器理论上把编译摊到 ~3–4 s，端到端 ~9–10 s，即 **1.5–1.8×**，且对网络/工具链一致性/PDB 引入新风险。
Release：编译 63 s，4 台机器可能到 ~18–25 s（2.5–3.5×），但 Release 全量构建通常一天不超过几次，CI 才是它的主场。

### 3.2 缓存收益场景（更现实的收益）

| 场景 | 现状 | 全命中缓存后 | 频率 |
| --- | --- | --- | --- |
| Debug clean / 切分支 | 16.5 s | ~7 s（固定开销仍在） | 低（每天几次） |
| Release clean / CI | 68.3 s | ~12–20 s | 低–中（每次推送） |
| 单头增量（28 TU） | 11.1 s | 不适用（源码变了，缓存不命中） | 高 |

即：**缓存主要救"重复全量"，救不了日常单文件增量**；而本工程日常增量的瓶颈是头文件扇出和 7 s 固定开销。

### 3.3 工程成本（判断，非实测）

| 方案 | 工期 | 说明 |
| --- | --- | --- |
| Phase 0 构建卫生 | 0.5–1 天 | `/MP`、no-op、清理、头治理，无架构风险 |
| Phase 1 自研 `ra-cl` + 本地缓存 | 1–2 周 PoC，3–4 周稳定 | 缓存键、MSVC 调试信息、MSBuild FileTracker、灰度回退 |
| Phase 2 自研 LAN 分布式 | 3–6 周 | 调度、传输、工具链同步、沙箱、失败恢复 |
| UBA 级（虚拟化/远端链接/共享缓存服务） | 人月级 | 不建议 |
| 现成方案：sccache 试点 | 1–2 天（Ninja/CMake） | VS 生成器集成较绕，`/Z7` 前提 |
| 现成方案：FASTBuild | 1–2 周（需维护 `.bff`） | MSVC 缓存+分发最实用，但要脱离 VS 构建按钮 |
| 现成方案：Incredibuild | 0.5 天 + 授权费 | 最省事，商业；免费档限 16 核 |

### 3.4 判断

- **单人 + 单机（当前场景）**：不自研分布式；`/MP` + 构建卫生 + 头治理已经能拿到绝大部分收益。
- **多人 + 多机 / CI 农场**：先上现成（FASTBuild 或 Incredibuild）验证"值不值"，再决定要不要自研薄层；自研分布式在 2–5 人规模下投入产出为负。
- **把构建工具当长期基础设施**：如果引擎会增长到几百上千 TU、会有第二台机器、或者想对外分享这条工程实践，可以按第 4 节做 UBA-lite，但**只做缓存 + 薄调度**，不碰进程虚拟化。

## 4. 若要做：RA-Build（UBA-lite）设计

### 4.1 目标与非目标

目标：在不改 premake/CMake 构建图的前提下，给 MSVC 编译加一层"内容寻址缓存 + 可选远端执行"，让重复构建接近免费，并在有多机时线性加核。
非目标：编译器进程虚拟化、远端链接、PDB 合并、共享缓存服务高可用、跨平台——这些是 UBA 的地盘，不在我们范围内。

### 4.2 分层架构

```text
MSBuild / CMake(Visual Studio)  ← 构建图、依赖、增量判断仍归它们
        │  ClToolPath 指向 ra-cl.exe（Directory.Build.props 或命令行属性）
        ▼
   ra-cl.exe（每个 CL 调用一个客户端进程）
        │  argv 规范化 + /sourceDependencies 依赖集 / 预处理哈希
        ▼
   ra-buildd.exe（本机常驻守护进程）
        ├── 缓存：<cache>/objects/<2 位前缀>/<key>/{obj, d, log}
        ├── 命中 → 落盘 obj 并返回；未命中 → 本机编译或入远端队列
        └── 指标：命中率、节省秒数、失败回退记录
        ▼（Phase 2 可选）
   agent：LAN 内 Windows 进程/服务，校验工具链清单后执行动作并回传 obj
```

### 4.3 缓存键与正确性（决定成败的部分）

- **键** = H(规范化命令行 − 输出路径, `cl.exe` SHA, SDK/工具链清单, 预处理结果或"源码 + 依赖集哈希", 少量环境变量)。
  - 首选 `/sourceDependencies`（VS2019 16.7+ JSON，避免解析本地化的 `/showIncludes`）拿到依赖集，逐文件哈希；不追求第一版就做 `/P` 全预处理。
  - 命令行的 `/Fo`/`/Fd`/临时路径必须归一化，否则同一 TU 键永远不同。
- **必须 `/Z7`**：`/Zi` 写共享 PDB 并把 PDB 签名嵌进 obj，缓存命中后链接会拿到不一致的调试信息；`/Z7` 把调试信息放进 obj，链接时 `/DEBUG` 生成 PDB。
- **确定性**：统一工作目录布局；对 `__DATE__`/`__TIME__`/`__TIMESTAMP__` 做源码+依赖集扫描，命中则跳过缓存；`/GL` 只在 Dist 开（它需要 `/LTCG`，且 obj 不可缓存复用）。
- **`/MP` 批处理**：MSBuild 一次 CL 调用会带多个源文件；`ra-cl` 必须拆成逐文件动作，否则缓存粒度和远端分发都无从谈起（UBA 也是这么做的）。
- **FileTracker**：MSBuild 的文件访问跟踪与包装器会打架，构建时需 `/p:TrackFileAccess=false`（或改用 `/sourceDependencies` 驱动的依赖），增量正确性要单独回归。
- **命中率目标**：稳态 >80%；每命中 1 s 编译时间约等于 1 s 节省，需在指标里可见。

### 4.4 集成点（不改构建图）

- 在 `<repo>/Directory.Build.props` 里按环境变量切换 `ClToolPath` / `ClToolExe`，premake 与 CMake 生成的解决方案都会自动继承；用户无感，失败时 `RA_BUILD=0` 回退原生 `cl`。
- 命令行入口 `ra-build.ps1`（封装 msbuild/CMake 调用），VS/Rider 里则靠 `Directory.Build.props` 生效。
- CMake 路径的 `UNITY_BUILD`/PCH 实验开关保留为可选，不进默认。

### 4.5 组件与工作量（判断）

| 组件 | 内容 | 估算 |
| --- | --- | --- |
| `ra-cl` | argv 解析、动作拆分、键计算、缓存读写、回退 | 3–5 天 |
| `ra-buildd` | 缓存目录、LRU 淘汰、并发控制、指标、IPC | 3–5 天 |
| 正确性回归 | `/Z7` 调试、PDB、增量、缓存污染、`__DATE__` 扫描 | 3–5 天 |
| 集成/灰度 | `Directory.Build.props`、`ra-build.ps1`、失败回退、文档 | 2–3 天 |
| Phase 2 agent | 协议、工具链清单、沙箱、重试、带宽 | 3–6 周 |

### 4.6 观测与回退

每次构建输出一行摘要（命中/未命中/回退、节省秒数、缓存大小），并提供 `ra-build stats`；任何异常（包装器崩溃、缓存写失败、键计算失败）都必须**回退到原生编译**，不能阻断构建。

## 5. 分阶段路线与决策门

| 阶段 | 内容 | 工期 | 收益（预期） | 触发条件 | 回退 |
| --- | --- | --- | --- | --- | --- |
| **Phase 0** | 构建卫生：CMake 补 `/MP`；去掉 no-op 里无谓的 PowerShell；清理 20.7 GB 陈旧 build 目录；公共头治理；`/Z7` 统一（为缓存铺路）；smoke 驱动是否拆出默认构建待定 | 0.5–1 天 | CMake 路径 6.4×；no-op 7 s→1–2 s；增量扇出可降到 10 TU 量级 | 立即 | 全部是开关/配置级 |
| **Phase 1** | 先评估 sccache（1–2 天）；若集成成本高或需要 MSVC 细节控制，再做 `ra-cl` + 本地缓存 | 1–2 周 PoC | clean/切分支 Debug 16.5→~7 s；Release 68→~15 s；CI 显著受益 | "重复全量构建"仍是痛点的证据 | 环境变量回退原生 cl |
| **Phase 2** | LAN 分布式：优先 FASTBuild/Incredibuild 评估；只有确定要长期自研才做 RA-Build agent | 先 1–2 周评估，自研 3–6 周 | Release 2–4×；Debug <1.5× | ≥3 台常驻 Windows 机器 + 多人/CI 共享 | 单机模式继续可用 |
| **Phase 3** | UBA 级虚拟化/远端链接/共享缓存服务 | 不建议 | 规模不匹配 | 不触发 | — |

**决策门**：Phase 1 完成后，若"每月因重复全量构建浪费的时间"仍超过 1 人日，再谈 Phase 2；否则停在 Phase 1。

## 6. Phase 0 具体清单

1. **根 `CMakeLists.txt` 补 `/MP`**（`if(MSVC) add_compile_options(/MP) endif()`，或放进 preset），并跑一次 CTest 31/31。这是全项目最便宜的一项改进（6.4×），premake 用户不受影响。
2. **`no-op` 提速**：premake 的 postbuild 每次构建都启动 PowerShell 复制 DXC；改成"仅当目标 dll 不存在/不一致时复制"（脚本内判断），或移到显式的 setup 步骤。目标：无改动构建 <2 s。
3. **清理 `build/`**：21 个历史目录约 20.7 GB，保留最近 2–3 个即可；同时在 README/脚本里约定实验目录命名与清理方式。
4. **头文件治理**：优先处理被 20+ TU 包含的公共头（如 `TraceProfiler.h`）；把 `nlohmann/json`、D3D、ImGui 头从公共头前移到实现文件；用前置声明降低传递闭包。
5. **`/Z7` 统一**（Debug/Release）：为将来缓存/分发铺路；需验证断点、堆栈、PDB 体积与链接时间。
6. **（待确认）smoke 驱动拆分**：17 个 `app/*Smoke.cpp` 占 29% TU 且运行时只用一个入口；是否把其中一部分移到独立测试/开发目标，需要用户确认测试覆盖边界。
7. **不动 PCH/Unity 默认值**：保留 `cmake/BuildAcceleration.cmake` 作为可选实验开关，不进入 premake 主构建。

## 7. 风险与边界

- **许可证**：UBA/Horde 是 UE 源码，按 EULA 不能移植；自研时只借鉴"action graph + 执行器 + 缓存 + 路径归一化"的设计。
- **MSVC 调试信息**：任何缓存/分发都必须以 `/Z7` 为前提；PDB 可用性要作为验收项，不能只看"能编过"。
- **增量构建**：包装器与 MSBuild FileTracker 的交互是最大隐藏风险，必须回归 no-op、单文件改动、头改动三种场景。
- **维护成本**：Unity/PCH 的排除清单、缓存键的失效策略、工具链升级，都是长期成本；不值得为 1–2 天的收益引入。
- **收益不确定性**：UBA 在 UE 5.6 默认开启后社区出现过 90 s→15.5 min 的反例；任何"加速器"都必须先度量再默认开启（见调研笔记）。
- **规模变化**：TU 数从 59 涨到 300+ 时，结论会变；本方案把 Phase 1 设计成与构建图解耦，便于那时再启用。

## 8. 未决问题（需要用户决定）

1. 痛点是哪一类：日常单文件增量、切分支/clean 重建、Release 全量、还是 CI？不同答案对应不同阶段。
2. 有没有第二台 Windows 机器/局域网构建机？没有就不存在 Phase 2。
3. 是否接受 `/Z7`（obj 变大、链接略慢，但调试信息可缓存/可分发）？
4. 是否接受"CMake 路径补 `/MP`"这类默认构建行为变化？还是只保留 opt-in 开关？
5. 自研的动机里，"工程效率"和"想自己造一套/写分享"各占多少？后者会把 Phase 1 的优先级提前。
6. `app/*Smoke.cpp` 是否可以部分移出默认构建？

## 9. 关联证据

- 实测数据与命令：[build-acceleration-pilot.md](build-acceleration-pilot.md)（含环境坑、数字表、失败记录）。
- UBA/生态事实与链接：[uba-and-distributed-cxx-builds.md](../learning/uba-and-distributed-cxx-builds.md)。
- 讨论过程与取舍：[2026-11-30-uba-style-build-acceleration.md](../conversations/2026-11-30-uba-style-build-acceleration.md)。
- 实验补丁（未提交，默认 OFF）：`CMakeLists.txt`、`cmake/BuildAcceleration.cmake`、`cmake/ra_pch.h`。
