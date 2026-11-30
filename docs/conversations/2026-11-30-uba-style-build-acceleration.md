# UBA 式联编/构建加速工具讨论记录（2026-11-30）

状态：讨论记录／方案提案（**不含实现授权**）；引擎代码是否改动：**是（仅实验补丁，未提交，默认全部关闭）**。
参与：用户、主 agent（Lead）、uba-scout（调研）、build-pilot（实验）。
基线：引擎 `9aa4e87`（`master`），协作库 `fa5fb00`。

关联：[构建加速方案（提案）](../design/build-acceleration.md)、[PCH/Unity 实测](build-acceleration-pilot.md)、[UBA 调研笔记](../learning/uba-and-distributed-cxx-builds.md)、[构建加速经验](../experience/BuildAcceleration.md)。

## 背景

用户问："针对于我们的引擎编译，能不能也整一个像 UBA（Unreal Build Accelerator）那样的联编工具？"

需要回答三件事：① UBA 到底做什么、我们能不能/该不该仿；② 以 RestArtEngine 的规模，加速空间有多大；③ 如果要做，合理的形态和成本是什么。

## 问题与结论

### Q1：用户说的"联编"指什么？

- 结论：中文语境里"联编"常指 **jumbo/unity build**（合并翻译单元），但"像 UBA 那样"指的是**分布式编译/构建加速层**。两者是不同东西，本轮两条都测/判断了。
- 证据：UBA 官方定位是 Horde 的构建任务执行层，不是合并编译（[调研笔记](../learning/uba-and-distributed-cxx-builds.md) §1）。

### Q2：UBA 能直接拿来用吗？

- 结论：**不能**。UBA 是 UE/Horde 源码，受 Unreal Engine EULA 约束，非开源、不可再分发或移植进第三方引擎；能借鉴的只有"action graph → 执行器 → 可选缓存/VFS"的设计。
- 另外：UBA 是 UE 5.5 才 Windows 可用、5.5 默认关、5.6 默认开；社区有 5.6 默认开启后 90 s→15.5 min 的反例，需先度量。

### Q3：我们引擎现在编译有多慢？

- 结论：**在 `/MP` 下并不慢**：Debug 干净重建 16.5 s、Release 68.3 s、链接 0.5 s、公共头增量（28/59 TU）11.1 s；无改动构建约 7 s。
- 但 **CMake 路径缺 `/MP`**：同样是 Debug 干净重建要 106.2 s，差 6.4×。premake 主路径已开 `/MP`。

### Q4：做 UBA 式分布式编译值不值？

- 结论：**单人单机不值得**。Debug 编译只剩 10.7 s，端到端固定成本约 6 s；4 台机器理论最好也就 1.5–1.8×。Release（编译 63 s）有 2–4× 空间，但频率低，且要付出 3–6 周工程 + 工具链/PDB 一致性风险。
- 缓存（内容寻址复用 obj）比分布式更现实：救的是 clean/切分支/CI 的重复全量，不救日常单文件增量。

### Q5：那现在最值得做的是什么？

- 结论：Phase 0 构建卫生，按性价比：
  1. CMake 补 `/MP`（一行，6.4×）；
  2. 无改动构建去 PowerShell（7 s→1–2 s）；
  3. 清理 20.7 GB 陈旧 `build/*`；
  4. 公共头治理（`TraceProfiler.h` 扇出 28 TU；`nlohmann/json` 21 TU）；
  5. 统一 `/Z7` 为将来缓存铺路；
  6. （待定）17 个 `app/*Smoke.cpp` 是否移出默认构建。
- PCH/Unity 实测收益 1.13×/1.19×（Debug）、Release 1.02×，**不值得进主构建**；全量 Unity 还会因 smoke 驱动匿名命名空间重名而编译失败（实测 68 行错误）。

### Q6：如果就是想自己做一个，应该做成什么样？

- 结论：做 **RA-Build = `ra-cl` 包装器 + 本机/共享缓存 +（可选）LAN agent**，不碰进程虚拟化/远端链接/PDB 合并；用 `Directory.Build.props` 的 `ClToolPath` 集成，不改 premake/CMake 构建图；任何异常回退原生 `cl`。
- 工期（判断）：缓存 PoC 1–2 周、稳定 3–4 周；LAN 分布式 3–6 周；UBA 级不自研。
- 决策门：Phase 1 后若每月仍浪费 >1 人日再考虑 Phase 2。

## 方案与取舍

| 方案 | 成本 | 收益 | 风险 | 结论 |
| --- | --- | --- | --- | --- |
| 什么都不做，只补 `/MP` | 1 行 + 回归 | CMake 路径 6.4× | 极低 | **必做** |
| PCH | 1–2 天 + 长期维护头白名单 | Debug 1.13× | `/FI` 顺序、124 MB 产物 | 不做（保留 opt-in） |
| Unity/jumbo | 1–2 天 + 排除清单 | Debug 1.19×、Release 1.02× | smoke 驱动重名、批内串行 | 不做 |
| sccache 本地/云缓存 | 1–2 天 | 重复全量接近免费 | VS 生成器集成绕、需 `/Z7` | 值得试点（Phase 1 首选） |
| 自研 `ra-cl` 缓存 | 1–2 周 PoC | 同上，可控性更好 | 缓存正确性、FileTracker | 若 sccache 不满足再上 |
| 自研 LAN 分布式 | 3–6 周 | Release 2–4×、Debug <1.5× | 工具链/PDB/网络 | 不推荐（先评估 FASTBuild/Incredibuild） |
| 仿 UBA 全功能 | 人月级 | 规模不匹配 | 许可+正确性 | 不做 |

## 未决问题

- 痛点排序：日常增量 / 切分支 / Release 全量 / CI，哪个最痛？
- 是否有第二台 Windows 机器或局域网构建机？没有则 Phase 2 不成立。
- 是否接受 `/Z7` 作为默认调试信息格式？
- CMake 的 `/MP` 修复是直接进默认还是先 opt-in？
- 自研动机中"效率"与"造轮子/写分享"的权重？
- `app/*Smoke.cpp` 能否部分移出默认构建？

## 证据与源码锚点

- 实验补丁（未提交）：`CMakeLists.txt`（引入 `cmake/BuildAcceleration.cmake`、Unity 排除 app/ImGuizmo、目标应用函数）、`cmake/BuildAcceleration.cmake`（`RA_MP`/`RA_PCH`/`RA_UNITY_BUILD` 默认 OFF）、`cmake/ra_pch.h`。
- 实测：`build-acceleration-pilot.md` §4（数字表）、§5（正确性）、§6（失败记录）。
- Lead 复核：默认 CMake 重建 106.1 s（与试点一致）；PCH+Unity 全解决方案重建 24.2 s（含两个静态库），退出码 0；premake 路径 header touch 后增量 13.4 s，退出码 0。
- 环境坑：本机 `NO_PROXY`/`no_proxy` 重复键会让 MSBuild/CMake 编译器探测报 MSB6001；所有构建与 configure 需经去代理变量的包装器启动。
- 命令与变体复现：见 `build-acceleration-pilot.md` §3、§8。

## 本轮续谈：工具形态与投入边界（2026-11-30）

- 用户再次询问是否能为引擎做类似 UBA 的联编工具。本轮为可行性讨论，没有新增实现授权，未修改引擎代码、运行构建或部署节点。
- 重新读取根构建配置与协作记录；引擎基线仍为 `9aa4e87`，工作区已有 CMake 加速实验及示例资产改动，全部保留。上文的 16.5 s / 68.3 s 等来自已有试点，不是本轮新测，也不能推广为其他机器的保证。
- 技术上可做。建议将工具设计成独立构建辅助程序：构建入口 → 本地/远端执行后端 → 编译产物回收 → 本地链接。初版限定 Windows/MSVC，跨平台通过后端接口预留；Shader 热编译另立任务，不与 C++ 分发混成同一实施范围。
- 若目标是尽快提速，先优化本地并行与无改动开销，再评估缓存；若目标包括工具研发和长期基础设施，可做自己的入口、节点管理、日志与统计，优先验证 FASTBuild 执行后端。FASTBuild 支持 MSVC、网络分发及缓存，但必须验证构建配置转换和 IDE 接入，不能假设当前 Premake/CMake 可直接无改动启用。
- 若坚持自研执行后端，首版只做明确输入的单个 C++ 编译动作：依赖快照、工具链身份、隔离工作目录、输出校验、取消/断线重试与本地回退。缓存键必须覆盖影响结果的输入；真实编译错误应原样报告，不用静默回退掩盖。完整进程/文件系统虚拟化是后续独立的大工程。
- 收益判断：多机更适合全量/大规模头文件变更；少数源文件增量可能被传输与调度开销抵消。历史数据只能帮助选试点，不能承诺线性加速；旧提案的工期、机器数量门槛和收益倍数均为估计。
- 后续若进入实现，先确定主要痛点（增量、Release、切分支或 CI）及可用节点，再以单机、缓存、多机三种模式比较耗时、结果与调试信息正确性。
- 本轮官方资料：[Epic UBA 远程编译介绍](https://dev.epicgames.com/documentation/en-us/unreal-engine/horde-unreal-build-accelerator-and-remote-compilation-tutorial-for-unreal-engine)、[FASTBuild 功能](https://www.fastbuild.org/docs/features.html)、[FASTBuild 分发要求](https://www.fastbuild.org/docs/features/distribution.html)。本轮未核验 UBA 授权条款，上文关于许可的绝对断言不作为本轮结论或采用依据；如考虑直接使用 UBA，需另行核验适用许可。

### 原记录同步信息

- 协作库提交：`d64ac3a`（本记录与相关文档的提交）
- 远端：`origin/main`（以 `git -C local status -sb` 确认无 ahead/behind）
