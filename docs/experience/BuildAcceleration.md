# 构建加速：先量再改，别先造分布式

## 场景

引擎编译嫌慢，想"像 UBA 那样"做联编/分布式编译工具；或者想用 PCH/Unity 一把提速。适用：Windows + MSVC + premake/CMake + VS 解决方案的 C++ 工程。

## 原因

- UBA 是 UE/Horde 的构建执行层（action 调度 + 编译器进程文件系统虚拟化 + 缓存/VFS），面向几万 TU、多平台、上千核；代码受 UE EULA 限制不可移植。
- 小工程（几十个 TU）+ 多核开发机，`/MP` 已把编译压到秒级，瓶颈转向固定开销（MSBuild 调度、postbuild、磁盘/杀软）、头文件扇出和链接，而不是算力。
- PCH/Unity 的收益依赖"重复解析头文件在总时间里的占比"；`/MP` 之后并行粒度变粗，收益会大幅缩水。

## 做法

1. **先度量**：同一台机器、同一配置，串行测「无 `/MP` / 有 `/MP`」、「干净重建 / 无改动 / 改一个公共头」，用 MSBuild `/clp:PerformanceSummary` 拆出 `ClCompile`、`Link` 与固定开销。没有这组数字，任何"加速器"都可能变成负优化。
2. **先补 `/MP`**：CMake 的 VS 生成器默认不开（`MultiProcessorCompilation=false`），premake 的 `MultiProcessorCompile` 会开；本工程差距 6.4×。
3. **PCH/Unity 只当实验**：本工程 `/MP` 之后 PCH 1.13×、Unity 1.19×（Release 1.02×），不值得为它们维护头白名单/排除清单。
4. **缓存优先于分布式**：内容寻址缓存救重复全量（切分支、CI、clean），分布式才借新算力；单个开发机的增量构建两者都救不了。
5. **真要做分布式/缓存**：MSVC 下 `/Zi` 必须换 `/Z7`；用 `/sourceDependencies` 的 JSON 而不是本地化的 `/showIncludes`；`/MP` 一次 CL 调用多文件必须拆动作；集成用 `Directory.Build.props` 的 `ClToolPath`，不改构建图；任何异常回退原生 `cl`。
6. **多机/团队**：优先用现成（FASTBuild 缓存+分发、Incredibuild），自研分布式在 2–5 人规模投入产出为负。

## 验证

- 每档变体都要 `EXIT=0`、警告集合不新增、默认（无新增开关）构建行为不变。
- 缓存/分发的验收必须包含：断点与堆栈（`/Z7` PDB）、no-op、单文件改动、公共头改动、`__DATE__`/`__TIME__` 源、工具链升级后旧缓存不得命中。
- Unity 要验证匿名命名空间/静态符号重名：本工程 17 个 `app/*Smoke.cpp` 各自定义 `require`/`savePixels`/`width`/`height`，全量合并实测 68 行 C2374/C2084。

## 边界

- 结论绑定规模：59 TU、16C/32T、单机。TU 数涨到几百、或出现多机/CI 农场时，分布式与共享缓存的优先级会上升，届时重新度量。
- UBA/Horde 代码不可复用；可借鉴设计，不可复制实现。

## 本机构建助手第一版经验（2026-11-30）

- `/m` 控制 MSBuild 项目并发，`/MP` 控制一个项目内的编译并发；两者叠加会扩大内存需求。助手默认项目数 1，保留文件级并行，只向 VS 生成器注入 /MP。旧 CMake 缓存里的 OFF 仍有效，需要读实际缓存报告，不能仅凭新默认值宣称启用。
- MSBuild 的 CL/Link/LIB 任务累计时间可能重叠，不能直接相加推断端到端成本。VSLANG 不保证日志 UI 英文化；分离控制台简要输出和完整 PerformanceSummary 日志，解析英中任务表，未识别为 null。
- 缓存“选中了哪套 SDK”与跳过“部署输出”是不同动作。每次 Build 仍执行原生 SkipUnchangedFiles Copy，使删除输出 DLL 后可恢复；SDK 候选文件、所选版本和解析脚本变化需使选择缓存失效。
- 构建入口应验证缓存属于当前源码树，拒绝同树并发写产物，保留工具失败退出码；日志写入失败也必须 finally 释放锁。对子进程环境做大小写去重，避免修改调用者代理配置。
- Windows PowerShell 5.1 对无 BOM UTF-8 中文脚本的解码可能使“往返相等”测试假阳性，Unicode 测试数据用码点构造。
- 防回归：`scripts/Test-BuildAssistant.ps1` 与 `scripts/Test-DxcRuntime.ps1`；实构建和边界见[第一版任务](../tasks/2026-11-30-build-assistant/v1.md)。以上为 Windows/VS2022 本地工具经验，不证明远程执行或缓存正确性。

## 对象缓存的验收

用空缓存做一次冷编译，再强制重建，分别记录执行器耗时与整个助手耗时。还需删除对象、改依赖头、破坏编译并运行最终产物，验证复用与失效两个方向。分发请求和实质远端工作分开记录，后者要看具体远端任务或远端 CPU 统计。[实测](../tasks/2026-11-30-build-assistant/v2.md)

## 跨版本增量构建检查（2026-12-16）

同一份源码在 Windows PowerShell 5.1 和 PowerShell 7 下生成不同的工程输入记录时，先比较文件集合，再比较次序。默认文本排序随运行时变化，句点和下划线的位置就可能不同。构建助手将相对路径按 `StringComparer.Ordinal` 排序，配置文件仍按内容散列。回归测试用带句点和下划线的文件名，实构建时交替使用两种宿主，检查生成阶段和输入记录的更新时间。详见[复现](../tasks/2026-11-30-build-assistant/v3.md)与[回归](../tasks/2026-11-30-build-assistant/v4.md)。

从 Git 树构建时，另外按 gitlink 固定的提交还原子模块。让测试进程的 `TEMP`、`TMP` 与源码及输出目录并列，避免 MSBuild 对放在系统临时目录下的项目报告 MSB8029。这样可保留增量检查与编译器的全部警告。

## 历史来源

- [UBA 与分布式/加速构建调研](../learning/uba-and-distributed-cxx-builds.md)
- [PCH/Unity 实测](../design/build-acceleration-pilot.md)
- [构建加速方案提案](../design/build-acceleration.md)
- [2026-11-30 讨论](../conversations/2026-11-30-uba-style-build-acceleration.md)
