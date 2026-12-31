# 构建加速试点：/MP、PCH、Unity 在 RestArtEngine 上的实测

**2026-12-31 核对。** 引擎 `9148bf0` 的 CMake Visual Studio 构建默认开启 `RA_MP`，PCH 与 Unity 只在显式启用时使用。下文为历史试点数据，现行构建入口和验收见[构建助手](../tasks/2026-11-30-build-assistant/v4.md)。

> 状态：**实验，未实现**。只用于给"是否值得做 UBA 式联编/分布式编译工具"提供数据。
> 工程目录、绝对路径一律用 `<repo>`、`<VS2022>` 等占位。
> 结论先行：**本机最便宜的杠杆是 `/MP`（Debug 6.4×），PCH 只有 1.1×，Unity 只有 1.2×；在当前 /MP 已开的前提下，
> 继续做分布式编译在 Debug 上收益上限很低，Release 才是唯一还值得量化的场景。**

## 1. 环境与工具链

| 项 | 值 |
| --- | --- |
| 机器 | Windows 10.0.26200，16 核 32 线程，61 GB 内存 |
| VS | Visual Studio 2022 Community 17.14，MSVC 19.38.33145.0，MSBuild 17.14.19 |
| CMake | 4.1.1（VS2022 生成器，`-A x64`） |
| SDK | Windows SDK 10.0.26100 |
| 工程 | premake5 的 `RestArtEngine.sln` 不动；全部实验走根目录 `CMakeLists.txt` 生成的 VS 解决方案 |
| 引擎目标 | `RestArtEngine`：41 个 `src/` TU + 17 个 `app/` TU + `ImGuizmo.cpp` = **59 个编译单元**（另有 `ufbx`、`DearImGui` 两个静态库目标） |

### 环境坑（重要，且比任务说明更广）

本机同时存在 `NO_PROXY` 和 `no_proxy`（大小写不同的重复键），MSBuild 的 .NET `ProcessStartInfo`
构造哈希表时抛异常，报 `MSB6001: "CL.exe" 的命令行开关无效 ... 关键字:"NO_PROXY" ... "no_proxy"`。

- 不仅 `msbuild` 构建，**CMake configure 也会触发**：CMake 4.1 的 VS 生成器在 configure 阶段要编译
  `CMakeCXXCompilerId.cpp` 探测编译器，同样调用 CL，同样报 MSB6001（表现为
  `The CXX compiler identification is unknown` / `No CMAKE_CXX_COMPILER could be found`）。
  → 因此 **configure 与 build 都经 `%TEMP%\ra-build\run.py` 包装器**（先剔除 `*_proxy` 变量再 `subprocess.run`）。
- 串行执行：构建前检查 `cl.exe` / 非 Rider 后台的 `msbuild.exe`。本机常驻的 3 个 `MSBuild.exe`
  是 Rider 的设计时 ControllerTask（临时 `.proj`），不是构建，不产生 CL，可忽略。

### /MP 现状（发现）

- premake 生成的工程开了 `/MP`；**根目录 CMake 生成的工程没有**（VS 生成器默认
  `MultiProcessorCompilation=false`）。
- 本实验给所有对比变体统一加 `/MP`（`RA_MP=ON`，16 核下 `/MP` 自动用 16 个 CL 并行），
  另外单独测了"CMake 现状无 /MP"的 baseline 作对照。
- 默认（不传任何新增选项）生成的 vcxproj 与试验前一致：无 `/MP`、`PrecompiledHeader=NotUsing`、
  无 UNITY，编译单元仍是 59 个 —— **默认构建行为未变**。

## 2. 补丁（全部默认 OFF）

| 文件 | 改动 |
| --- | --- |
| `CMakeLists.txt` | ① `include(cmake/BuildAcceleration.cmake)`；② `RA_UNITY_BUILD=ON` 时把 `app/*.cpp` 与 `ImGuizmo.cpp` 标为 `SKIP_UNITY_BUILD_INCLUSION`；③ 目标定义后调用 `ra_apply_build_acceleration(RestArtEngine)` |
| `cmake/BuildAcceleration.cmake`（新） | 三个 cache option `RA_MP` / `RA_PCH` / `RA_UNITY_BUILD`（均 OFF）+ `ra_apply_build_acceleration()`：`/MP`、`target_precompile_headers()`、`UNITY_BUILD ON + BATCH 模式 + BATCH_SIZE 8` |
| `cmake/ra_pch.h`（新） | PCH 头：STL（algorithm/array/atomic/cstdint/cstring/functional/map/memory/mutex/optional/set/span/string/string_view/thread/unordered_*/utility/variant/vector 等）+ `<windows.h>`（先 `#define NOMINMAX`）+ `<d3d11.h> <d3d12.h> <dxgi.h> <d3dcompiler.h> <wincodec.h>`。**不含引擎私有头和 nlohmann/json** |
| `local/docs/design/build-acceleration-pilot.md` | 本文档 |

未改 premake `.lua`、未改引擎源码、未改 `CMakePresets.json`、未 git commit。

## 3. 方法与命令

每个变体 = 独立 build 目录 + 干净 configure + `msbuild /t:Rebuild`（Debug 与 Release 共用同一个多配置目录）。
墙钟由包装器打印的 `EXIT=.. WALL=..` 给出（含 vcvars + msbuild 全过程）；编译/链接时间取
`/clp:PerformanceSummary` 的 `ClCompile` / `Link` 任务累计时间（MSBuild 的 task 时间，单位 ms）。
所有构建 `/p:Platform=x64 /m:32 /v:m`。

```powershell
$py = '<bundled-python>\python.exe'
$cm = '<CMake>\bin\cmake.exe'

# configure（必须也过包装器，见 1.1）
& $py "$env:TEMP\ra-build\run.py" $cm -S <repo> -B <repo>\build\pilot-base `
    -G "Visual Studio 17 2022" -A x64 -DRA_MP=ON

# 干净重建（只构建 RestArtEngine 工程；依赖 ufbx/DearImGui 由工程引用一并重建）
& $py "$env:TEMP\ra-build\run.py" cmd /c `
  "call ""<VS2022>\VC\Auxiliary\Build\vcvars64.bat"" >nul && `
   msbuild ""<repo>\build\pilot-base\RestArtEngine.sln"" /t:RestArtEngine:Rebuild `
   /p:Configuration=Debug /p:Platform=x64 /m:32 /v:m /clp:PerformanceSummary /nologo"

# 增量：/t:RestArtEngine（不带 ":Build"，solution 目标不支持 Project:Build 写法）
```

变体目录：`build/pilot-nomp`（CMake 现状）、`build/pilot-base`（+`/MP`）、`build/pilot-pch`、
`build/pilot-unity`、`build/pilot-pch-unity`。Debug/Release 同目录不同配置。
注意 `/t:RestArtEngine:Rebuild` 会把两个 vendored 库也 `Rebuild`（`ClCompile` 任务 3 次调用），
这部分 ~1 s 固定开销在每个变体里都有，不影响相对比较。

## 4. 数字表

### 4.1 Debug 干净重建（`/t:Rebuild`，引擎目标 59 TU）

| 变体 | configure 墙钟 | 总墙钟 | 编译 (ClCompile) | 链接 (Link) | 相对 CMake 现状 | 相对 `/MP` baseline |
| --- | --- | --- | --- | --- | --- | --- |
| CMake 现状（无 `/MP`） | 7.3 s | **106.2 s**（两次：104.8 / 106.2） | 100.4 s | 0.62 s | 1.00× | — |
| baseline + `/MP` | 7.0 s | **16.5 s**（两次：16.1 / 16.5） | 10.73 s | 0.65 s | **6.44×** | 1.00× |
| PCH + `/MP` | 7.0 s | **14.6 s** | 8.85 s | 0.62 s | 7.27× | **1.13×** |
| Unity + `/MP` | 7.0 s | **13.9 s** | 8.26 s | 0.51 s | 7.64× | **1.19×** |
| PCH + Unity + `/MP` | 7.1 s | **13.9 s**（两次：13.8 / 13.9） | 8.13–8.22 s | 0.52–0.54 s | 7.64× | 1.19× |

编译单元数（Debug 目录 `.obj` 计数）：现状 59、`/MP` 59、PCH 59(+1 PCH obj)、Unity 24
（6 个 jumbo + 17 个 app + ImGuizmo）、PCH+Unity 24(+1 PCH obj)。
Unity 的 41 个 `src` TU 被合成 5×8 + 1×1 = 6 个 jumbo 单元。

### 4.2 Release 干净重建

| 变体 | 总墙钟 | 编译 | 链接 | 相对 `/MP` baseline |
| --- | --- | --- | --- | --- |
| baseline + `/MP` | **68.3 s** | 63.32 s | 0.47 s | 1.00× |
| PCH + Unity + `/MP` | **66.7 s** | 61.76 s | 0.41 s | **1.02×** |

Release 的编译成本约为 Debug 的 6 倍（`/O2` 主导），且 PCH/Unity 在 Release 基本无效。
（时间所限未测 Release 无 `/MP` 版本；按 Debug 的比例估算会 > 6 分钟量级，对结论无影响。）

### 4.3 增量扇出（touch 公共头）

取被直接包含最多的公共头：`include/RestArtEngine/Core/TraceProfiler.h`（20 个 TU 直接包含，
传递闭包后 28/59 个 TU 需要重编）。只改 mtime、不改内容，构建目标 `/t:RestArtEngine`（Debug）。

| 变体 | 重编 TU | 总墙钟 | 编译 | 链接 | 相对 baseline |
| --- | --- | --- | --- | --- | --- |
| baseline + `/MP` | 28 / 59 | **11.1 s** | 5.79 s | 0.53 s | 1.00× |
| PCH + `/MP` | 28 / 59 | **10.1 s** | 4.47 s | 0.48 s | 1.10×（编译 1.30×） |

## 5. 正确性

- 所有变体 `EXIT=0`，无编译错误；警告集合**完全一致**，没有新增：
  - Debug：2 条 `C4459`（`app/NativeD3D12Smoke.cpp:535` 局部 `width/height` 遮蔽匿名命名空间同名变量）。
  - Release：上述 2 条 + 2 条 `C4324`（`src/Renderer/SceneRenderer.cpp` 对齐填充）。
- PCH 实际生效：`pilot-pch` 的 vcxproj 中 `PrecompiledHeader=Use`、`ForcedIncludeFiles=<...>/cmake_pch.hxx`，
  生成约 124 MB 的 `cmake_pch.pch`；`/MP` 同时出现 `MultiProcessorCompilation=true`。
- PCH + Unity 组合可用：vcxproj 对 unity 源同样注入了 `ForcedIncludeFiles` + `PrecompiledHeader=Use`，
  MSBuild 正常编译（41 个 `src` TU → 6 个 jumbo，每个 jumbo 一个 `.obj`）。
- Unity 的 `app/` 排除是必需的（见 6.1）。
- 默认无选项构建：59 个 TU、无 `/MP`、无 PCH，构建成功，行为与实验前一致。

## 6. 失败 / 风险记录

### 6.1 全量 Unity（含 `app/`）必然失败 —— 已实测

`app/*.cpp` 每个 smoke 驱动都在匿名命名空间里定义同名 helper：`require`、`savePixels`、
`readScene`、`width`/`height` 等。把它们合进一个 jumbo TU 会直接重定义。
用手工合并 `AntiAliasingSmoke.cpp` + `CameraSmoke.cpp` 的探针实测：**68 行 error**，典型：

```text
app/CameraSmoke.cpp(23): error C2374: "`anonymous-namespace'::width": 重定义；多次初始化
app/CameraSmoke.cpp(24): error C2084: 函数 "void `anonymous-namespace'::require(...)" 已有主体
```

→ 方案：`app/*.cpp` 全部 `SKIP_UNITY_BUILD_INCLUSION`，`ImGuizmo.cpp` 同样排除。这与任务说明的
"vendor 保持独立 / 只对部分目录开 unity"一致。**代价**：17 个 app TU（占 29%）没有享受 jumbo，
而这 17 个恰好包含各自独立的测试 harness，本来也不该合并。

### 6.2 为什么 PCH/Unity 收益远小于直觉

- `/MP` 已经在 16 核上把 59 个 TU 铺满，Debug 编译时间从 100 s 压到 10.7 s；
  此时再减少 TU 数（Unity）会让并行粒度变粗：6 个 jumbo 的**批内串行关键路径** ≈ 批内 7 个 TU 的编译时间之和，
  所以 Unity 只能到 8.3 s，而不是"41→6 就该快 6 倍"。Release 同理，Unity 甚至只平手（1.02×）。
- PCH 的收益被两件事吃掉：① PCH 头本身要串行先编译（124 MB，~1–2 s，无法与 TU 编译重叠）；
  ② PCH 只覆盖 STL + Win32/D3D，**不含 nlohmann/json**，而 21 个 TU 直接包含
  `nlohmann/json.hpp`（重度模板头，是单 TU 成本的大头），这部分完全没被 PCH 命中。
- 链接不是瓶颈：Debug 0.5–0.65 s（占 4%），Release 0.4 s（占 0.6%）。分布式/联编工具想靠缩链接拿收益不可能。

### 6.3 其他风险 / 限制

- PCH 用 `/FI` 强注入 `<windows.h>`/D3D 头：本次未与现有代码冲突（引擎各 TU 都用 `#ifndef NOMINMAX` 守卫，
  重复定义无警告，且无 TU 依赖"在自己代码之后才引入 windows.h"的顺序）。但**新增 TU 若在包含
  windows.h 前依赖某些 Win32 宏（如 `WIN32_LEAN_AND_MEAN`）语义，可能被 PCH 静默改变**——这正是
  不把引擎私有头塞进 PCH 的原因，扩 PCH 头集合时必须逐项验证。
- Unity 的批内组合由 CMake 按 target 源文件顺序决定（当前按目录分组、batch=8）。
  增删源文件会改变批次组合，同名匿名命名空间 helper 可能**在不相关的后续提交里突然撞车**；
  若进主构建，需要长期维护"排除清单"或改成固定分组。
- Unity 会放大编译内存/PDB 体积（jumbo TU 同时持有多个文件的模板实例化），本机 61 GB 无压力，
  但低内存 CI 需复核。
- 单次测量噪声：Debug 变体重复测两次差异 ≤0.5 s（约 3%）；Release/Unity 部分为单次。
- PCH 构建产物 124 MB，会显著增加 build 目录体积（每个配置各一份）。

## 7. 结论与建议（针对"是否值得做 UBA 式工具"）

1. **最便宜的杠杆是 `/MP`，而且 CMake 路径目前缺它**：Debug 106 s → 16.5 s（6.4×）。
   这一条应该优先补进根 CMakeLists（或至少写进默认 preset），比任何 PCH/Unity/分布式方案都便宜。
   premake 路径已有 `/MP`，所以 premake 用户不受此影响。
2. **PCH：不推荐进 premake 主构建**。Debug 只快 13%，Release 只快 2%，还带来
   "头集合白名单长期维护 + /FI 顺序风险 + 124 MB 产物 + 每配置一份"的成本。可作为本补丁留下的
   可选实验开关。若将来要挖，正确方向是 **PCH 纳入 `nlohmann/json.hpp`**（21 TU 重度依赖）而不是 Unity。
3. **Unity：不推荐**。Debug 1.19×（在 `/MP` 之上），Release 1.02×，且必须永久排除 17 个 app TU；
   收益/维护成本比最差。若目标是"让 CI 单机更快"，`/MP` 的 6.4× 已经把大头拿走了。
4. **分布式编译（UBA 式）在本工程上的天花板很低**：Debug 最优组合已到 13.9 s，其中固定成本
   （configure 7 s、依赖库重建 ~1 s、msbuild 调度 ~2 s、链接 0.5 s）占了一半以上；
   即使把 8 s 编译时间分布式化到 4 台机器，端到端也只能从 13.9 s 降到 ~10 s（<1.5×）。
   **唯一还值得量化的是 Release**（62 s 编译、单机 16C）：那里才有 2–3× 的想象空间，
   但需要 Release 的 TU 级成本分布（哪些 TU 占大头）与机器池成本一起算，属于另一个实验。
5. **建议顺序**：先补 `/MP`（零风险）→ 再决定是否做"Release TU 级剖析"→ 最后才谈分布式工具。
   在拿到 Release TU 分布之前，不值得开始 UBA 式工具的工程投入。

## 8. 复现与清理

- 补丁默认 OFF，现有构建不受影响；删除 `build/pilot-*` 即可回到干净状态。
- 复现：按第 3 节命令，变体参数：`-DRA_MP=ON` / `+ -DRA_PCH=ON` / `+ -DRA_UNITY_BUILD=ON`。
- 未做：Release 无 `/MP` baseline、PCH+json 变体、`CMakePresets.json` 实验 preset（命令已足够复现）。
- Lead 复核（本轮补充）：默认选项 CMake 全解决方案重建 106.1 s，与 baseline 两次测量一致（默认行为未变）；`RA_MP+RA_PCH+RA_UNITY_BUILD` 全解决方案重建 24.2 s（含 `ufbx`/`DearImGui` 重新编译，故高于只重建引擎目标的 13.9 s），退出码 0；premake 主路径在 `TraceProfiler.h` 被 touch 后增量构建 13.4 s、0 错误。
