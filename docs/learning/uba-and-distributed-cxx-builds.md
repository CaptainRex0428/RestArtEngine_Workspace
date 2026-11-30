# UBA 与 C++ 分布式/加速构建调研（2026-11-30）

> 目的：为"本引擎要不要做 UBA（Unreal Build Accelerator）式的联编/分布式编译工具"提供事实基础。只做调研，未改构建文件与引擎代码。标注约定：**[事实]** 有官方/一手链接；**[未核实]** 未能在一手来源确认；**[建议]** 是本笔记的判断。

## 0 结论先行

1. **[事实] UBA 不是"分布式编译器"**，而是 UE/Horde 的构建任务执行层：把 UBT 产出的 action（编译进程）放到本机或 Horde agent 上执行，对编译器进程做文件系统虚拟化/重定向，并配套实验性的 action 缓存服务和 VFS 路径归一化。它解决的是"几万个 TU + 多平台 + 上千核"的规模问题，不是"把 90 个 TU 编译得更快"。
2. **[事实] UBA 的代码不能拿**：它是 UE 引擎源码/Horde 的一部分，按 Unreal Engine EULA 提供给许可用户（源码在 EpicGames 私有仓库），非开源、不可再分发，也不能移植进第三方引擎。能借鉴的是能力与取舍，不是实现。
3. **[建议] 现成方案优先顺序**：本引擎先做"零依赖的编译时间优化（PCH、Unity、/Z7、避免 LTCG 进日常构建）"；若还要缓存，选 **sccache**（Apache-2.0、MSVC 可用、云缓存后端齐全，但分布式服务端只支持 Linux）；若将来有局域网多机且必须 MSVC 分布式，**FASTBuild**（zlib 许可、缓存+分布式、对 MSVC 支持最直接）比自研划算得多；**Incredibuild** 最省事但商业授权、免费档限制 16 核且缓存要 Business 档。
4. **[建议] 自研边界**：分布式调度、远端文件虚拟化（VFS）、action graph、跨机共享缓存属于"看起来简单、正确性极难"的部分，自研投入以人月计；本引擎真正值得自研的只是"premake 层的构建入口/参数治理 + 一个薄封装"，而不是编译器虚拟化。
5. **[建议] 对本引擎（约 60 主 TU + 约 30 测试 TU，16C/32T 单机）**：单机做分布式没有收益，做本地缓存收益也有限；局域网/云端只有在"多人共享缓存或 CI 农场"场景才值得，且不值得自研。详见第 5 节。

## 1 UBA 是什么

### 1.1 定位与可用性

- **[事实]** Epic 文档把 UBA 描述为"包含在 Horde 中、对第三方程序（如 C++ 编译器）做轻量虚拟化"的工具：远端执行的进程表现得像在发起机器本地执行，看到同样的文件系统视图，文件按需在机器间传输；UBT 用它与 Horde 把编译任务分摊到多个 agent。见 [Horde UBA 与远程编译教程](https://dev.epicgames.com/documentation/en-us/unreal-engine/horde-unreal-build-accelerator-and-remote-compilation-tutorial-for-unreal-engine)；Horde 的远程执行能力见 [Horde 文档](https://dev.epicgames.com/documentation/en-us/unreal-engine/horde-in-unreal-engine)。
- **[事实]** 该文档写明：UE 5.5 中 UBA 只支持 Windows，Mac/Linux 计划后续版本。
- **[事实] 版本与默认值**：社区记录显示 UE 5.5 默认关闭 UBA executor、5.6 默认开启；Epic 工程师在帖中说明内部从 5.4 起默认启用，且"仅用 UBA 本地模式、无远端 helper"就能改善编译时间。见 [UE 论坛：5.5→5.6 编译时间变化](https://forums.unrealengine.com/t/build-time-increased-10x-when-migrating-from-5-5-to-5-6/2571374)。同一帖也说明它**不保证更快**：该用户 5.6 默认开启后从 ~90s 变成 ~15.5min，只能用 `<bAllowUBAExecutor>false</bAllowUBAExecutor>` 关掉；排查看 `.ubatrace` + `UbaVisualizer`（引擎 `Binaries/UnrealBuildAccelerator/<平台>` 下）。
- **[建议]** 这条反例很重要：编译器加速器对 I/O、内存、杀软、PDB、机器负载非常敏感，"开关一开就快"不成立，必须先有度量。

### 1.2 架构（只列可核实的对外行为）

- **[事实]** 客户端（UBT）生成编译 action；通过 Horde 计算集群/agent 池调度到远端；远端进程用文件系统虚拟化按需读源文件、写产物；日志形如 `Compile [x64] ... [RemoteExecutor: AGENT-1]`。开关包括 `bAllowUBAExecutor`、`bForceBuildAllRemote`、命令行 `-UBAForceRemote`（见上节教程链接）。
- **[事实]** UBA 有"本地模式"（无远端 helper）和"远端模式"（Horde agent/helper），也支持远端链接（`bLinkRemote`）与 obj 压缩（见 [UBA Cache Server 讨论帖](https://forums.unrealengine.com/t/uba-cache-server-experimental/2688677) 中的 Epic 工程师回复）。
- **[未核实]** UBA 内部模块划分（coordinator/agent/detours/CAS 等）与调度细节没有系统化的公开文档，需读 UE 源码；本笔记不据此下结论。
- **[事实] VFS 是它缓存能跨机命中的关键**：Epic 工程师在同一帖说明 `-vfs`/`bUseVFS` 让 UBT 用 `z:\uevfs\...` 形式的虚拟路径生成 `.rsp`，编译器只见虚拟路径，于是不同机器、不同同步目录的输入输出一致，缓存才能真正命中；代价是首次调试要手动定位源文件。
- **[事实] 缓存是独立实验性组件**：`UbaCacheService.exe`；写入用 `-UBAWriteCache`/`-BuildMachine` 或配置项，5.6 需命令行、5.7 起 XML 配置生效；多人共享缓存需开 VFS 且 SDK 版本一致（同上帖）。即"分布式执行"和"缓存"是两套东西，缓存服务至今仍是 Experimental。

### 1.3 许可证边界

- **[事实]** UE 源码（含 UBA 与 Horde）只对绑定 Epic 账号的许可用户开放（[UE on GitHub](https://www.unrealengine.com/ue-on-github)），受 Unreal Engine EULA 约束；Horde 文档强调"源码可自建部署"但并非开源项目（[Horde 文档](https://dev.epicgames.com/documentation/en-us/unreal-engine/horde-in-unreal-engine)）。
- **[建议]** 因此本项目不能复制 UBA 代码/资源，也不应把"兼容 UBA 协议"当成目标；可复用的是"action graph + 执行器 + 可选远端 + 缓存 + 路径归一化"这套设计思路，而每一块都有更轻的现成替代（见第 4 节）。

## 2 现成生态逐项对比

> 表格中"MSVC 支持"指能否在 Windows/MSVC 工具链下实际用于缓存/分发；"本引擎收益"是对 16C/32T、约 90 TU 的判断。

| 方案 | 许可证 | 成熟度 | 分布式 | MSVC 支持 | 接入成本 | 本引擎预期收益 |
| --- | --- | --- | --- | --- | --- | --- |
| [sccache](https://github.com/mozilla/sccache) | Apache-2.0 | 高（Mozilla/社区活跃） | 有 `sccache-dist`，但 **server 仅 Linux/FreeBSD**，Windows 客户端需预置交叉工具链 | 好：支持 cl.exe；`/Zi` 需换 `/Z7`（或每 TU 独立 `/Fd`） | 低（编译器 wrapper）；云端后端 S3/GCS/Azure/Redis 等齐全 | 中低：clean/切分支后命中才有意义；本地缓存对 90 TU 收益有限 |
| [BuildCache](https://gitlab.com/bits-n-bites/buildcache) | 未核实（README 未列） | 中（0.x，作者称生产使用多年） | 无编译分发；有可选的远程二级缓存服务器 | 好：内置 MSVC/clang-cl 支持 | 低 | 低：小众，生态与云端后端不如 sccache |
| [ccache](https://github.com/ccache/ccache) | GPL-3.x（以仓库 LICENSE 为准） | 很高 | 无 | 有限：以 GCC/Clang/clang-cl 为主，cl.exe 支持弱、坑多 | 低 | 低：Windows/MSVC 下不如 sccache |
| distcc | GPL-2.0 | 高（Linux 场景） | 有 | **无**（面向 GCC/Clang 类编译器） | — | 不适用 |
| icecc/icecream | GPL-2.0 | 中 | 有 | **无** | — | 不适用 |
| [FASTBuild](https://www.fastbuild.org/) | zlib 风格（宽松，[许可页](https://www.fastbuild.org/docs/license.html)） | 高（游戏团队长期使用） | 有（brokerage 目录发现 worker，`-dist`） | 好：分布式支持 MSVC，但 **PCH 本身不能分发**（用 PCH 的 obj 可分发给有 PCH 的机器）、`/ZW`、`/clr`、`/analyze` 不能分发；缓存要求 **/Z7**、不支持 `/clr`（[缓存](https://www.fastbuild.org/docs/features/caching.html)/[分发](https://www.fastbuild.org/docs/features/distribution.html)） | 中：要维护 `.bff` 构建描述（与 premake 并行维护是一笔成本，社区有 premake→FASTBuild 脚本但非官方） | 局域网多机时最优性价比；单机无用 |
| [Incredibuild](https://www.incredibuild.com/) | 商业（免费档见下） | 很高 | 有（核心卖点） | 很好（VS 集成成熟） | 低-中（装 agent、许可证） | 单机也无收益；免费档 1-2 人、最多 16 核，Build Cache 属 Business 档（[定价文档](https://docs.incredibuild.com/windows/10.20.1/pricing-plans)，以官网当前价格为准） |
| Bazel REAPI + [Buildbarn](https://github.com/buildbarn/bb-remote-execution) | REAPI 规范 Apache-2.0；Buildbarn Apache-2.0 | 中高（大型组织自建） | 有（真正的远程执行协议） | 需自建工具链封装与沙箱；Windows 侧成熟度低于 Linux | 很高（部署、CAS、action cache、工具链封闭化） | 不划算：为 90 TU 建 RE 集群没有意义 |
| clang-cl | Apache-2.0 with LLVM exception | 很高 | 取决于外层工具 | 好（MSVC 兼容驱动 + 更好的缓存/确定性支持） | 中高（本引擎大量 MSVC 专有行为/警告/PDB 依赖需评估） | 可选中期项：换编译器比自研分布式更值，但风险在兼容性与调试体验 |
| MSVC `/MP` | 随 MSVC | 很高 | 无（仅本机多进程） | 原生 | 零（本引擎已开 `MultiProcessorCompile`） | 已是现状；90 TU 下 `/MP` 基本吃满 32T |
| PCH（`/Yc`/`/Yu`） | 随 MSVC | 很高 | 无 | 原生，但 PCH 文件本身不能分发（FASTBuild 限制） | 低-中（需要稳定的公共头边界） | **最高性价比**：减少每 TU 重复解析头文件 |
| Unity/jumbo build | 随工具链（premake `enableunitybuild`、CMake `UNITY_BUILD`） | 很高 | 无 | 原生 | 低（premake 有 [`enableunitybuild`](https://premake.github.io/docs/Project-API/) 与 `pchheader`/`pchsource`） | 高：对测试/小 TU 明显；需处理匿名 namespace、静态符号、宏冲突 |
| `/GL` + LTCG | 随 MSVC | 很高 | 无 | 原生；`/GL` 与 `/ZI` 不兼容、obj 不适用 EDITBIN/DUMPBIN、必须 `/LTCG` 链接（[文档](https://learn.microsoft.com/en-us/cpp/build/reference/gl-whole-program-optimization?view=msvc-170)） | 低（Release 配置） | 与"快编译"目标相反（链接期变慢），只应留在 Dist/发布配置 |

## 3 MSVC 分布式/缓存编译的正确性坑（逐条）

1. **`/Zi` vs `/Z7`（最核心）**：`/Zi` 让编译器把调试信息写进**共享 PDB**，并在每个 obj 里嵌 PDB 名与签名；`/Z7` 把完整调试信息嵌进 **obj**，编译器不产 PDB，链接时加 `/DEBUG` 才生成 PDB（[MSVC 文档](https://learn.microsoft.com/en-us/cpp/build/reference/z7-zi-zi-debug-information-format?view=msvc-170)）。**[事实]** 因此缓存/分发工具普遍要求 `/Z7`：sccache 文档明确 MSVC 场景用 `/Z7`（或每 obj 独立 `/Fd`）；FASTBuild 缓存同样要求 `/Z7`。**[建议]** 本引擎若要缓存，Debug/Release 都应统一 `/Z7`（PDB 由链接器合并），并按配置验证可调试性。
2. **`/FS`**：只在 `/Zi`/`/ZI` 下有意义，用于把 PDB 写入串行化（经 MSPDBSRV），避免多个 cl.exe 抢同一 PDB；**`/MP` 会默认打开 `/FS`**，且 `/FS` 可能显著拖慢构建（[MSVC 文档](https://learn.microsoft.com/en-us/cpp/build/reference/fs-force-synchronous-pdb-writes?view=msvc-170)）。**[建议]** 用 `/Z7` 后这条基本绕开，不必专门优化 `/FS`。
3. **依赖扫描**：`/showIncludes` 输出人类可读的 `Note: including file:`（可本地化！），是 ccache/sccache 推断头依赖的传统方式（[MSVC 文档](https://learn.microsoft.com/en-us/cpp/build/reference/showincludes-list-include-files?view=msvc-170)）；VS2019 16.7+ 可用 `/sourceDependencies <dir>` 输出 **JSON**（绝对路径，`/MP` 下推荐传目录）（[MSVC 文档](https://learn.microsoft.com/en-us/cpp/build/reference/sourcedependencies?view=msvc-170)）。**[建议]** 自研任何依赖扫描时优先 `/sourceDependencies`，不要解析本地化文本。
4. **`/MP` 与这些选项互斥**：`/MP` 与 `/showIncludes`、`/Yc`、`/Gm`、`/E`/`/EP`、`#import` 不兼容，命中时编译器会警告 D9030 并忽略 `/MP`（[MSVC 文档](https://learn.microsoft.com/en-us/cpp/build/reference/mp-build-with-multiple-processes?view=msvc-170)）。**[建议]** 不要把"生成依赖"和"多进程编译"塞进同一次 cl 调用。
5. **非确定性宏**：`__DATE__`/`__TIME__`/`__TIMESTAMP__` 会让同一源码每次预处理结果不同，缓存工具一般要么禁用该 TU 的缓存，要么需要显式放宽（sloppiness）。`__COUNTER__` 还依赖 TU 内上下文，跨 TU/跨机器缓存需谨慎。**[未核实]** 各工具对这三个宏的具体策略版本差异较大，落地前逐项测。
6. **绝对路径与 PDB 可复现**：`/Zi` 会把 PDB 名/签名嵌进 obj，路径不同会导致产物不可比；`/Z7` 缓解但 obj 内仍有源码绝对路径。**[建议]** 若要跨机共享缓存：统一工作目录布局 + 开 `/Brepro`（**[未核实]** 官方文档页本次未定位，需在目标 VS 版本上实测）+ 关闭"每次构建写入时间戳/版本资源"的步骤。
7. **`/Gm` 已弃用**：最小重建（`/Gm`）在现代 MSVC 中已弃用，且与 `/Z7` 互斥（[`/Z7` 文档](https://learn.microsoft.com/en-us/cpp/build/reference/z7-zi-zi-debug-information-format?view=msvc-170)提到该点）。不要把它当"增量编译"方案。
8. **响应文件**：sccache/ccache 都支持 MSVC 响应文件（sccache 有专门文档），但响应文件里的路径、顺序、引号转义都会进入缓存键；**[建议]** 由构建系统统一生成，不要手工维护。
9. **环境/宏依赖**：`INCLUDE`/`LIB`/`PATH`、`cl.exe` 版本、SDK 版本、`/D` 宏、`WINDIR` 等都影响产物；缓存工具会哈希部分环境但不可能全覆盖。**[建议]** 用"工具链版本 + 主要宏集合 + 编译参数"三者做 cache buster，例如 sccache 的 `SCCACHE_C_CUSTOM_CACHE_BUSTER`。
10. **`/GL`/LTCG**：`/GL` 与 `/ZI` 不兼容、obj 不能给 EDITBIN/DUMPBIN 用、必须 `/LTCG` 链接，且 `/GL` obj + PCH 不适合做可再分发的 lib（[文档](https://learn.microsoft.com/en-us/cpp/build/reference/gl-whole-program-optimization?view=msvc-170)）。**[建议]** 只在发布构建开，日常/CI 快速构建不开。

## 4 "UBA 做的事" → 现成方案 → 必须自研

| UBA 做的事 | 可直接采用的现成方案 | 必须自研/不可照搬的部分 |
| --- | --- | --- |
| 从构建系统拿到 action graph 并按依赖调度 | 交给 MSBuild/CMake/Ninja（现有构建图已够用） | 若换成自研调度器，要自己实现依赖图、失败重试、取消、日志聚合 |
| 本机多进程/低开销执行编译进程 | MSVC `/MP`、Ninja `-j`、FASTBuild、sccache 本地缓存 | "进程虚拟化/减少 syscall"级别的优化（UBA 的 detours 路线）不值得自研 |
| 远端执行编译进程 + 文件按需传输 | FASTBuild `-dist`；Incredibuild；Bazel REAPI | 远端文件虚拟化协议、沙箱、凭据/租约、网络失败恢复——自研量最大的一块 |
| 跨机共享 action 缓存 | sccache + S3/GCS/Azure/Redis/WebDAV；BuildCache 远程二级缓存；FASTBuild 共享缓存目录 | 缓存服务高可用、淘汰、审计；注意 sccache-dist 服务端不支持 Windows |
| 路径归一化（VFS）让不同机器输入一致 | 统一目录布局 + `/Brepro` + sccache `SCCACHE_BASEDIRS` | 完整 VFS 重定向（UBT 的 `z:\uevfs` 方案）需要改构建系统和调试体验，不建议 |
| 缓存命中统计/可视化 | sccache `--show-stats`；MSBuild binlog；UBA 的 `.ubatrace` 思路 | 自研 trace/可视化只有在大团队排障时才有回报 |
| MSVC PDB/调试信息合并 | 统一 `/Z7` + 链接器 `/DEBUG` 生成 PDB | 自研 PDB 合并/分发（UBA 的 remote link 等价物）风险极高 |
| CI 农场弹性扩容 | GitHub Actions/自建 runner + sccache 云缓存 | 自研分布式 CI 调度——已有成熟产品 |

## 5 对本引擎的适用性判断

**现状（本次快速核对）**：主工程约 58 个 `app/`+`src/` 下 `.cpp`，另有 ImGuizmo/ufbx 等少数第三方 TU；测试目标约 30 TU 量级；premake 已开 `MultiProcessorCompile`（即 `/MP`），未开 PCH/Unity；三套配置 Debug/Release/Dist。

- **单机（16C/32T，当前场景）**：**不建分布式**。90 TU 在 `/MP` 下已被 32 线程覆盖，瓶颈通常是头文件解析、PDB 写入、链接和杀软 I/O，而不是"算力不够"。真正有效的顺序是：① PCH（把最重的公共头做成稳定 PCH）→ ② 测试目标开 Unity（premake `enableunitybuild`）→ ③ `/Z7` 统一 + 仅发布配置开 LTCG → ④ 若仍嫌 clean build 慢，再接 sccache 本地缓存（主要收益在切分支/clean 重建，而不是日常增量）。分布式在本机没有第二台机器可分发，收益为 0。
- **局域网（若将来有多台机器/多人）**：**可以考虑，但用现成的**。MSVC 分布式下 sccache-dist 不可行（服务端仅 Linux），现实选项是 FASTBuild（免费、缓存+分发、对 MSVC 有明确限制文档）或 Incredibuild（省事、商业）。自研分布式协议在 2-5 人规模下投入产出为负。
- **云端/CI 农场**：**目前不值得**。REAPI/Buildbarn 类方案要先做工具链封闭化（hermetic toolchain），对 premake + VS2022 + Windows SDK 的组合改造成本远超节省的时间；等到"多平台 + 多人 + 每日多次全量构建"再评估。

## 6 建议路线（分阶段，均为建议）

1. **先度量**：记录三套配置的 clean build / 增量构建 / 单 TU 时间（MSVC `/Bt+`、MSBuild binlog、或简单计时脚本），确认瓶颈在编译、链接还是 I/O。没有这一步，"加速器"很容易变成 5.6 论坛帖那样的负优化。
2. **零依赖优化**：PCH + 测试目标 Unity + 统一 `/Z7`；保持响应文件由 premake/MSBuild 生成。
3. **缓存（可选）**：premake 生成 VS 工程后，用 MSBuild 属性/自定义 props 把 `cl.exe` 换成 sccache 包装，先只开本地磁盘缓存观察命中率与错误率，再考虑云后端。
4. **分发/自研（暂缓）**：只有在"≥2 台常驻 Windows 构建机 + 多人共享"成为事实后再评估 FASTBuild/Incredibuild；自研仅限"premake 集成层 + 缓存键策略"，不碰远端执行协议。

## 7 来源与未核实清单

**一手/官方来源**

- Epic：Horde 总览 <https://dev.epicgames.com/documentation/en-us/unreal-engine/horde-in-unreal-engine>；UBA 与远程编译教程 <https://dev.epicgames.com/documentation/en-us/unreal-engine/horde-unreal-build-accelerator-and-remote-compilation-tutorial-for-unreal-engine>；UE 源码获取（许可证边界）<https://www.unrealengine.com/ue-on-github>。
- 社区一手：UE 5.5→5.6 默认值/变慢案例 <https://forums.unrealengine.com/t/build-time-increased-10x-when-migrating-from-5-5-to-5-6/2571374>；UBA Cache Service/VFS/remote link 讨论 <https://forums.unrealengine.com/t/uba-cache-server-experimental/2688677>。
- sccache：README（支持编译器/存储后端/`/Z7` 说明）<https://github.com/mozilla/sccache>；分布式文档（server 仅 Linux/FreeBSD）<https://github.com/mozilla/sccache/blob/main/docs/Distributed.md>。
- FASTBuild：缓存 <https://www.fastbuild.org/docs/features/caching.html>；分发 <https://www.fastbuild.org/docs/features/distribution.html>；许可 <https://www.fastbuild.org/docs/license.html>。
- BuildCache：<https://gitlab.com/bits-n-bites/buildcache>。
- ccache：<https://github.com/ccache/ccache>；distcc：<https://github.com/distcc/distcc>；icecream：<https://github.com/icecc/icecream>。
- Incredibuild 定价/档位：<https://docs.incredibuild.com/windows/10.20.1/pricing-plans>。
- REAPI：<https://github.com/bazelbuild/remote-apis>；Buildbarn：<https://github.com/buildbarn/bb-remote-execution>。
- MSVC：`/Z7`/`/Zi` <https://learn.microsoft.com/en-us/cpp/build/reference/z7-zi-zi-debug-information-format?view=msvc-170>；`/FS` <https://learn.microsoft.com/en-us/cpp/build/reference/fs-force-synchronous-pdb-writes?view=msvc-170>；`/MP` <https://learn.microsoft.com/en-us/cpp/build/reference/mp-build-with-multiple-processes?view=msvc-170>；`/showIncludes` <https://learn.microsoft.com/en-us/cpp/build/reference/showincludes-list-include-files?view=msvc-170>；`/sourceDependencies` <https://learn.microsoft.com/en-us/cpp/build/reference/sourcedependencies?view=msvc-170>；`/GL` <https://learn.microsoft.com/en-us/cpp/build/reference/gl-whole-program-optimization?view=msvc-170>。
- premake：`enableunitybuild`/`pchheader`/`pchsource` 等 API 列表 <https://premake.github.io/docs/Project-API/>。

**未核实**

- UBA 内部模块、调度与 CAS 细节（需 UE 源码）。
- `/Brepro` 的适用范围与官方文档页（本次未定位到，落地前按目标 VS 版本实测）。
- ccache 对 MSVC 的具体支持边界、BuildCache 的许可证。
- 各缓存工具对 `__DATE__`/`__TIME__`/`__COUNTER__` 的逐版本策略。
- Incredibuild 当前价格（文档快照与非当前版本，须以官网为准）。
