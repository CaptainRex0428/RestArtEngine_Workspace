# DevLog03 审计：材质图（贴图＋节点＋逐材质 HLSL）与启动编译反馈

> 本页只保留本地，不提交引擎库。审计日期：2026-11-30。审计员：只读审计（`material-graph-audit`），共享任务 `task-6`。
> 审计对象：2026-11-30 的 5 个引擎提交（`4b38651`、`92f75dc`、`5c9ace6`、`093fc9e`、`9aa4e87`），区间 `26aaf1f..HEAD` 共 51 提交中的这 5 个。HEAD = `9aa4e87`。
> 本页是写作底稿的一部分，不是正文；正文落点建议见第 5 节。

## 0. 口径与方法

- **只读边界**：未构建、未运行引擎、未改任何被跟踪文件、未 commit／reset。所有源码引用取自 HEAD 工作树（`git show`/读取文件），运行证据取自仓库忽略目录 `artifacts/`。
- **工作区是 volatile 的**：审计开始时 `git status` 有 11 个已跟踪修改（构建助手与项目资产）＋未跟踪的构建脚本目录。其中 `Projects/Sandbox/Content/Materials/Copper.rasset`、`Red.rasset` 的字节变化（295→415、293→412）本轮抽字节核对为**新增 `cullMode`／`depthTest`／`depthWrite` 字段并把浮点数值换成完整精度打印（如 `0.04`→`0.03999999910593033`），不含 `graph` 载荷**；`Ground.rasset`、`Yellow.rasset` 同理无 graph。**这些未提交改动一律不计入本页结论。**
- **证据分级**（沿用《ZhihuSeries》§3.4）：A＝本轮跑过并观测（**本页 0 条**）；B1＝本轮直接读取当次运行留下的原始产物（日志／JSONL／截图／位图哈希）；B2＝只有任务记录或公开文档；C＝计划或仓库外不可复核。
- **产物时间线**决定了 B 的强度：材质图终态产物写在 `01:38:46`，HEAD 提交时间 `01:38:57`，即**同一次运行早于提交 11 秒**；启动反馈产物为 `00:16`–`00:26`，对应 `4b38651`（00:18:22）与 `92f75dc`（00:25:47）的验证窗口。因此这些产物是本审计对象代码树的直接证据，但仍不是本轮运行，故为 B1。
- **审计期间工作区仍在被并发任务改动**：审计进行中又出现 5 个新的已跟踪修改——`app/EditorSmoke.cpp`、`src/Editor/MaterialGraphEditor.inl`、`src/Editor/SceneEditor.cpp`、`docs/EditorGuide.md`、`docs/GuiDevelopment.md`（从 diff 看是在 Surface graph 里加「Examples…」代码示例菜单与语法着色断言）。这些**未提交**改动不属于本审计对象，未计入本页任何结论；本页描述的界面与行为以 `9aa4e87` 提交状态为准。若它们随后被提交，第 3 节的界面截图会与新 HEAD 不一致，需要重拍。
- **本页只读文件与文本／JSON／日志，并查看了 4 张 PNG（工作区截图两张、启动页截图一张、GIF 首帧）**；16 张 BMP 用文件头读尺寸、用 SHA-256 做相等性核对，未逐像素查看。

## 1. 逐提交表与最终行为

### 1.1 五个提交

| 提交 | 时间 | 规模 | 核实后的内容 | 证据／关系 |
| --- | --- | --- | --- | --- |
| `4b38651` | 00:18 | 3 文件 +83/−82 | **启动 Shader 进度改为按实际编译列表**。旧代码把 12 个条目写死在 `createPipeline` 里（`VSMain (1/12)`…），列表后来加了 GI／探针 Shader，于是加载页出现 `PSScreenSpaceGiSpecular 18/12`；管线总数硬编码 `227 graphics pipelines`，实际创建数已变。改为 `scenePixelEntries[]` 表驱动：2 VS + 20 PS（槽位 7 为 depth-only 空位跳过）+ 2 个探针调试出入口 = **24 项**，编号／总数／进度增量同源；管线总数改为 `graphicsPipelines.size() + 1`。 | B1：`artifacts/loading-counts/run-8cc…/results.json`、`strict-d3d11/specular-progress.png`；B2：[v4](../tasks/2026-11-18-loading-progress/v4.md) |
| `92f75dc` | 00:25 | 5 文件 +60/−14 | **单个场景 Shader 编译期间显示已用秒数**。`LoadProgress` 增加 `CpuTask`／`CpuTaskRunner`；可见启动窗把单条 Shader 的 CPU 编译丢给 `std::async`，主线程约每 100 ms 抽消息、重绘并显示 `  %.1f s`；`--loading-report` JSONL 增加 `activityFramesSinceLastEvent`。无启动窗的加载与编辑器热编译仍在调用线程执行。 | B1：`artifacts/loading-dynamic/run-54db4e…/strict-d3d11/loading.jsonl`（实测 8.3 s/76 帧）、`shader-progress.gif`；B2：[v5](../tasks/2026-11-18-loading-progress/v5.md) |
| `5c9ace6` | 01:32 | 8 文件 +295/−14 | **资产层：类型化材质图＋逐节点 HLSL**。新增 `include/RestArtEngine/Assets/MaterialGraph.h`（节点／图结构、上限常量）、`src/Assets/MaterialGraph.cpp`（校验、JSON 读写）、`.rasset` 的 `payload.graph`、`MaterialAsset::graph` 字段；`tests/MaterialPersistenceTests.cpp` 扩展 `graphPersistence()`。 | B1：`tests/MaterialPersistenceTests.cpp`、`src/Assets/*`；B2：[v2](../tasks/2026-11-30-material-graph/v2.md) |
| `093fc9e` | 01:34 | 20 文件 +618/−109 | **渲染层：在 DX11 与原生 D3D12 上求值图**。`Shaders/Private/MaterialGraph.hlsli`（b11 指令流 + t24–t27 采样 + s2 采样器 + 解释器）、`Scene.hlsl` 在 `PSForward`／`PSGBuffer` 调 `ApplyRasterMaterialGraph`；`Rhi.h` 增 `bindMaterialTextures`、`Format::RGBA8Srgb`、`uploadRgba8(..., srgb)`；D3D11 PS 槽 24 绑定／D3D12 根签名加 4 张描述符表＋静态采样器 s2；`MaterialGraph.inl`（常量打包、贴图缓存、绑定）、`MaterialGraphShaders.inl`（逐节点函数体生成 PS 候选）；`RenderFeatures` 增加 `hardwareMaterialGraph` 及 Blocked 原因；WIC 解码抽到 `src/Platform/Windows/WicImage.h` 供贴图复用。 | B1：`Shaders/Private/*`、`src/Renderer/*`、`tests/D3D12RhiTests.cpp`；B2：[v1](../tasks/2026-11-30-material-graph/v1.md)、[RenderingDevelopment](../../docs/RenderingDevelopment.md) §材质图 |
| `9aa4e87` | 01:38 | 10 文件 +903/−128 | **编辑器：Surface graph 页签**。独立材质窗加第三页签；`src/Editor/MaterialGraphEditor.inl`（313 行）实现 Add node、按依赖顺序的节点列表、输入／输出下拉连接、贴图选择与 `Content/Textures` 导入、sRGB 开关、UV 通道、Custom HLSL 多行输入（草稿独立于已编译代码）、Compile & preview／Revert code、图内 Undo/Redo；`app/EditorSmoke.cpp` 增加 308 行真实 UI 注入自测；`app/MaterialRenderStateSmoke.cpp` 增加 213 行 GPU 读回自测；`--material-graph-self-test` 入口。 | B2：[v2](../tasks/2026-11-30-material-graph/v2.md)、[EditorGuide](../../docs/EditorGuide.md#用贴图和节点定义材质)、[GuiDevelopment](../../docs/GuiDevelopment.md) |

合计 46 处文件改动、约 +1,959／−347 行。文档在同一批提交里更新（`AssetFormat`、`EditorGuide`、`GuiDevelopment`、`RenderingDevelopment`），但 **`README.md` 未同步**（见第 8 节漂移）。

### 1.2 一条材质图在运行时怎么走（核实自源码）

```
MaterialAsset.graph（节点按求值顺序、输出 = 节点索引或 -1）
  → validateMaterialGraph（16 节点 / 4 采样 / 16 KiB / UV0-3 / 输入只能引用更早节点）
  → bindMaterialGraph：打包 528 B 常量（b11：program + instructions[16] + values[16]）
     + 最多 4 张贴图绑定到 t24–t27（s2：双线性、Repeat）
  → 每个网格材质 Slot 绘制前绑定；绘制后解绑
  → HLSL：objectParameters.z==0 表示该 draw 无图，直接返回
         无 CustomHlsl 节点 → 全部由共享 MaterialGraph.hlsli 的解释器按 b11 指令循环
         有 CustomHlsl 节点 → 编译期把每段函数体生成为 RaeMaterialNodeN(float4 A,B,C)，
                              由 EvaluateGraphCustom(i, A, B, C) 派发；只为两个光栅 PS 重编
  → 覆盖：graphProgram.y/z/w 非 0 时改 surface.albedo / roughness / metallic；为 0 的字段沿用共享
          EvaluateMaterial 的结果（暖启动 = 旧材质行为不变）
```

- **共用**：`PSForward`（Forward 几何）与 `PSGBuffer`（Deferred 的 G-buffer）在共享表面函数之后各调一次 `ApplyRasterMaterialGraph`，所以拖参数时 Forward／Deferred 看到同一张图；160 px 材质球复用同一条 `drawGeometry`（预览把草稿材质当 `materialPreview` 传入），因此弹珠也走图求值——但**预览固定 `RenderPath::Forward`**（`renderMaterialPreview` 里 `settings.path = RenderPath::Forward`），Deferred 专属差异不会在球上出现。
- **命名输入**：每个节点有可编辑名称（截图里的 `Tint`／`Gain`／`Blend` 就是这类参数），连线下拉按 `序号. 名称` 显示；标量／颜色节点实际充当"命名参数"，名称随 `.rasset` 保存。Custom HLSL 的输入名固定为 A／B／C（未连接取零）。
- **贴图节点配置**：`Image` 下拉列出工程 Content 下的 png／jpg／bmp／tif，`Browse image...` 可导入工程外图片（复制进 `Content/Textures`）；`sRGB color` 开关决定线性／硬件 sRGB 解码；`UV channel` 选 UV0–UV3；`Coordinates` 可接前面节点的 xy（接了就替换自带 UV），未连接时用自己的 UV 选择。
- **不进图的位置**：阴影／深度只写深度、无像素阶段；描边 mask、全屏与后处理 Pass 都不求值图。
- **只有"输出已连接"才算图材质**：`hasGraphOutput()` 要求 `baseColor/roughness/metallic` 至少一个 ≥ 0。只有节点、没接输出的图是完全惰性草稿：不绘制、不触发回退。
- **有自定义代码才有额外管线**：无 CustomHlsl 的图不动共享 Shader、不建新 PSO；有代码时按"16 段代码字符串"为键缓存 `GraphProgram`，只候选编译 `PSForward`＋`PSGBuffer` 两个 PS，并各建图专属管线变体（深度状态变体仍按材质状态惰性创建）。两个材质写同样代码会共享同一份程序。
- **契约扩展**：`MaterialGraphConstants` 在 D3D 反射校验里被逐字段核对（`uint4 graphProgram`、`uint4 graphInstructions[16]`、`float4 graphValues[16]`，共 528 B），失败信息为 `incompatible material graph layout:`；Frame Inspector 的采样纹理列表会显示 t24–t27 的材质贴图。

### 1.3 双后端专项验证（本轮读到的原始产物）

| 产物 | 观察 |
| --- | --- |
| `artifacts/material-graph/dx11-final/application.log`（旧=`dx11`，同内容） | `requested: d3d11; effective: d3d11; fallback: no`、`Strict D3D11; D3D12 and the DXR bridge are not initialized.`、`D3D12 initialization attempted: no`、`D3D11 device created: yes`；两条 `PASS`：GPU 读回（UV 贴图、打包通道、图运算、实时输入、表面输出、丢弃、材质球、双材质独立 HLSL、共享 Shader 热编译、编译失败恢复，Forward/Deferred）与编辑器 UI（贴图选择、连线、逐材质 HLSL、持久化）。日志不单独打印 validation 计数，但自测内部断言 `validationErrorCount()==0`。 |
| `artifacts/material-graph/dx12-final/application.log` | `requested: d3d12; effective: d3d12; fallback: no`、`D3D11 device created: no`；多一条 `PASS: active DXR switched to raster for a graph and resumed after discard.` ——即原生 DXR 曾被激活，接上图材质后停用并转为光栅，丢弃图后自动恢复。 |
| `dx11-final｜dx12-final` 的 `material-graph-ui.json`（各 369 B，`passed: true`） | `checks` 8 项：Native material workspace／Create texture and math nodes／Choose project image／Connect output／Graph undo and redo／Draft isolation／HLSL edit, compile and failure recovery／Apply, discard, save and reload；`image` = `Textures/Graph UI sample.bmp`，`baseColor` = 2（编辑器把 Base color 接到第 3 个节点）。 |
| 16 张渲染读回 BMP（`dx11`、`dx11-final`、`dx12`、`dx12-final` 四份目录各 4 张，192×144） | 本轮算 SHA-256：`graph-forward`／`graph-deferred` 在四份目录中**同为 `0AC94EEE8BF4F41D…`**；`custom-forward`／`custom-deferred` **同为 `54C57F3A28C728B1…`**。即在该夹具（debug albedo、关闭阴影、无 GI）下，**Forward 与 Deferred、严格 D3D11 与原生 D3D12 的读回图像逐字节相同**（16 个文件只有 2 个不同哈希）。十六进制前缀为文件哈希前 16 位，可复核。 |
| `artifacts/material-graph/stock-dx11/application.log` + `capture_554956546.bmp`（2768×1191） | 标准 Sandbox 工程 `--no-ui --frames 3`：严格 DX11、`D3D11 debug layer: enabled; validation errors: 0`、`Completed 3 frames`、`RHI executed: … pipelines=238 …`。该工程不含图材质，只证明**新增 b11／贴图槽没有破坏严格 DX11 基线**。 |
| 失败迭代（有产物、无记录） | `artifacts/material-graph/dx12/application.log` 残留 `RestArtEngine error: Edited per-material source did not compile.`——对应 GUI 自测"第二次改写 HLSL 文本框"断言失败；`dx11/material-graph-workspace.png`（900×850）里成功编译后顶部仍显示上一次 Apply 的提示（`Compile or discard the pending HLSL edits…`）。修正状态文本并加断言后，`dx11-final`（1100×1010）同位置显示 `Material preview updated. Apply to confirm the draft.` 与 `Compilation succeeded.`。**这条"截图发现问题→改文案→加断言"的序列可写，但必须说明它来自提交前的过程产物。** |
| CTest | `final-ctest.log`：`100% tests passed, 0 tests failed out of 31`（`MaterialPersistenceTests` 含新增 `graphPersistence`，测试总数仍是 31）。 |

> 语言注意：日志里 `PASS:` 行可直接引用；`dx12-final` 那条 DXR 回退 PASS 是**原生 D3D12 + 原生 DXR** 的实跑结果，比"支持 DXR"的文档表述更硬。

### 1.4 DXR／GI 下的回退与边界

- **触发条件**：任一可见 Actor 的任一非空绘制分区所用材质有图输出（`hasGraphOutput`）。此时整帧硬件通道不再激活，`RenderFeatures` 把 `HardwareRayTracing` 置为 `BlockedByDependency`，原因原文 `A visible material graph requires raster shading.`；工程里的硬件请求**保留**（不是被关掉），状态栏／DXR 状态显示原因；移除图输出或隐藏使用该图的 Actor 后自动恢复（`dx12-final` 实跑 PASS 即验证了"恢复"）。
- **解析光追**：请求画面光追（`rayTracing`）时图材质会把它置为 `BlockedByDependency`，原因同句；但 `AnalyticRay` **阴影**模式不受这条门控（阴影路径仍可用），所以正文别说"开图材质后解析光追全部不可用"。
- **SSGI／屏幕空间反射**：屏幕命中读的是 Deferred 已写入的 G-buffer，因此**能用到贴图与自定义算法算出的颜色／粗糙度／金属度**；屏幕外交互用不了图。
- **画外间接光与反射**：软件世界体素／探针的体素命中仍用材质基础参数，**没有图结果**。可用的近似做法是把 Base color 设成接近贴图平均色——这是文档给的建议，也是当前真实边界。
- **深度状态门控独立存在**：`ZTest` 非 Less/LessEqual 或 `ZWrite Off` 仍会独立停用硬件通道，与图材质是两条并列原因。
- **未接入**：世界空间体素命中、Vulkan／OpenGL（这两个后端在仓库内还没有实现）、以及"图材质与硬件命中共存"。

## 2. 数据格式：材质图如何存进 `.rasset`

### 2.1 容器与字段（核实自 `src/Assets/AssetFile.cpp`、`src/Assets/MaterialGraph.cpp`）

材质仍是独立资产（`type: "material"`、`version: 1`），场景只引用 GUID；图是材质 **payload 的可选字段**，不引入新的资产类型、不改场景格式版本。文件是 `RAAS` 头 + JSON 清单：

```json
{
  "format": "RAEngine.Asset",
  "id": "0000000000000007",
  "name": "Paint",
  "type": "material",
  "version": 1,
  "payload": {
    "baseColor": [0.85, 0.28, 0.08], "roughness": 0.25, "metallic": 0.65,
    "grid": false, "twoSided": true, "cullMode": "off",
    "depthTest": "less", "depthWrite": true,
    "graph": {
      "version": 1,
      "nodes": [
        {"op": "textureSample", "name": "Texture sample", "value": [1,1,1,1],
         "a": -1, "b": -1, "c": -1, "uvSet": 0,
         "texture": "Textures/Graph UI sample.bmp", "srgb": true, "channel": 0},
        {"op": "customHlsl", "name": "Custom HLSL", "value": [1,1,1,1],
         "a": 0, "b": -1, "c": -1, "uvSet": 0, "texture": "", "srgb": true, "channel": 0,
         "code": "return float4(A.bgr, 1);"}
      ],
      "outputs": {"baseColor": 1, "roughness": -1, "metallic": -1}
    }
  }
}
```

- `nodes` 按**求值顺序**排列；`a`／`b`／`c` 只能引用排在**前面**的节点，`-1` 为断开（解释器把 0 号槽当零）。`outputs` 三个值是从 0 起算的节点索引，`-1` = 沿用材质固定参数。
- `op` 用**符号名**（`scalar/color/uv/textureSample/add/multiply/lerp/saturate/channel/customHlsl`）落盘，与内部枚举数值解耦，避免磁盘格式绑死 opcode 顺序。
- `texture` 是**相对工程 Content 的 UTF-8 路径、`/` 分隔**；绝对路径、反斜杠、冒号、`..`、空组件、以点或空格结尾的组件都拒绝。图片本身**不打包进 `.rasset`**，移动工程必须连同图片与相对路径一起搬。
- 只有 `customHlsl` 节点写 `code`（函数体，`float4 A,B,C → float4`）；空代码不写字段。
- **只在图非默认时写**：`if (material.graph != MaterialGraph{}) file.manifest["payload"]["graph"] = …`；旧材质即便被重新保存也不会凭空长出 `graph` 字段（文件不变长）。

### 2.2 校验与失败语义

`validateMaterialGraph` 在**读盘与写盘两侧**都会跑，规则如下（全部有对应拒绝用例）：节点数 ≤ 16；纹理采样节点 ≤ 4；支持 UV 集合 0–3；`channel` 0–3；`value` 四个有限数；自定义代码 ≤ 16 KiB 且不含 NUL、不得只有空白；输入必须是 `-1` 或更早节点；Add／Multiply 必须接 A、B，Lerp 还要接 factor，Saturate／Channel 必须接 A；输出必须是 `-1` 或已有节点。

- **失败是事务式的**：`readMaterialAssetFile` 先把内容读进临时对象，全部校验通过才 `material = std::move(loaded)`；JSON 解析异常、未知 `op`、不支持的 `version`（≠1）、越界整数、错误类型都导致加载失败并**保留原内存资产**。
- `tests/MaterialPersistenceTests.cpp::graphPersistence()` 用 12 个节点（含中文纹理路径 `Textures/涂层/paint.png`、含 CRLF＋LF 混排的代码、两个自定义节点）、`cloneMaterial` 独立性、以及 **22 种坏载荷**（version=2、未知 op、uvSet=4、三种非法路径、自引用／前向引用、Lerp 缺 factor、channel=4、Channel 缺 A、三／五分量 value、1e100、删代码、空白代码、NUL、16 KiB+1、输出越界／小数／uint64 溢出、17 节点、5 个采样）验证"整体拒绝、不部分发布"；并断言无效保存**不改动磁盘上已有文件**。

### 2.3 兼容旧材质

| 输入 | 行为 |
| --- | --- |
| 旧 `.ramat`（`RAEngine.Material`，无 graph） | 继续可读，`graph` 为空；编辑器保存时写 `.rasset` |
| 无 `payload.graph` 的 `.rasset` | 同上；保存时不会新增空 graph（测试断言 `!oldFile.manifest.at("payload").contains("graph")`） |
| `payload.graph.version ≠ 1` | 拒绝加载该材质（不猜测） |
| 复制材质 | 复制完整图（含 `code`），数值与源码归副本所有；纹理仍引用原工程图片 |
| 场景 v1 内嵌材质快照 | `materialJson()` 同样按需写 `graph`，读取路径一致 |

### 2.4 "重开验证"到底走到哪一步（重要边界）

- **CPU 级**：写盘 → 新建 `AssetLibrary` 读回 → `graph == graph` 逐字段相等（含代码与中文纹理路径）。
- **UI 级**：`Save material asset` 之后，自测用**同一进程**里新建的 `assets::AssetLibrary` 调 `loadMaterials(project.contentRoot / "Materials")`，断言 `findMaterial(id)->graph == expected`。覆盖了"磁盘格式能往返"，**没有覆盖"退出编辑器、重开工程、在 UI 里看到节点与代码"**。
- 因此正文若写"保存后重开恢复"，建议写"保存后用新的资产库读回节点、连线与代码"，或补一次整进程重启的 GUI 复核（见第 7 节）。

## 3. 截图／GIF 候选

`artifacts/` 全部是仓库忽略目录（不入库、不进正文），发布素材需复制到外部栏目根的 `_assets/` 并重命名。GIF 上限按 2026-11-30 收紧后的 **4,000,000 字节**（十进制）执行。表内界面截图对应 HEAD `9aa4e87`；若并发未提交的「Examples…」菜单随后入库，需按新界面重拍。

| 文件 | 尺寸／字节 | 内容 | 能否直接用作 DevLog03 配图 | 处置建议 |
| --- | --- | --- | --- | --- |
| `artifacts/material-graph/dx11-final/material-graph-workspace.png` | 1100×1010／39,749 B（源 BMP 4,444,054 B） | 材质窗口 Surface graph 页签终态：3 节点（1 纹理采样 → 2 乘法 → 3 Custom HLSL）、A 接 2、函数体 `return float4(A.bgr, 1);`、`Compilation succeeded.`、Live preview 球；Base color 接第 3 节点，Roughness/Metallic 未接 | **可以，首选**。同一运行（严格 DX11、8 项 UI 断言全过）产出的终态截图，无隐私内容 | 复制并改名（如 `xx-material-graph.png`）；可裁掉右侧空白（窗口内右侧约 1/3 是空的），或保留以显示"宽窗并排"布局 |
| `artifacts/loading-counts/run-8cc…/strict-d3d11/specular-progress.png` | 963×542／726,690 B | 完整加载页：`Compiling scene shader`、`PSScreenSpaceGiSpecular (18/24)`、整体 34% | **谨慎可用**：它是全窗口、真实加载美术的截图，但**产生在 `4b38651` 基线（无秒数）**，图注不能提"已用秒数" | 若正文要写"显示单项耗时"，**重拍** 963×542 或 1440 宽的同机位截图（代码已在 HEAD，成本低） |
| `artifacts/loading-dynamic/shader-progress.gif` | 878×73／2,371,020 B／51 帧／总时长 9.18 s（每帧 0.18 s ≈ 5.6 fps） | 加载页进度条区域的连续录屏：`Compiling scene shader`／`PSScreenSpaceGiSpecular (18/24)  0.4 s`／34% 的动态刷新 | **谨慎可用**：字节数在新上限内、内容真实；但只有 73 px 高的窄条、帧率低于规范起步值（10–12 fps），且需完整播放＋逐帧隐私检查 | 若要用动态演示，建议重录**全窗口**（963×542 或 800–960 宽）并提到 10–12 fps 再压；否则一张静态 PNG 更省事 |
| `artifacts/loading-dynamic/shader-progress.png` | 878×73／77,092 B | 上 GIF 的静帧，含 `0.4 s` | 可作为"带秒数"的**局部**图，但过窄 | 只作证据；配图优先全窗口 |
| `artifacts/material-graph/*-final/{graph,custom}-{forward,deferred}.bmp` | 192×144×4 张 | 合成夹具读回：双色条纹贴图＋Gain 乘法；两块表面各用不同 HLSL 同屏 | **不能**当配图（尺寸太小、画面是纯色条纹，没有任何物体/光照语境） | 只作证据；若要"贴图在物体上生效"的画面，必须在真实工程重拍（见缺口） |
| `artifacts/material-graph/stock-dx11/capture_554956546.bmp` | 2768×1191／13 MB | 标准 Sandbox 编辑器整窗（无图材质） | 与图材质无关 | 可留作"严格 DX11 三帧"证据，不入正文 |
| `docs/images/material-editor.png` | 27 KB | 旧版参数式材质编辑器 | 只适用于"材质窗口存在"的旧叙事，**不能用来证明 Surface graph** | 需要就重拍，不要拿旧图配新功能 |

**缺口（都不在现有产物里，必须重拍／重录）**：

1. **场景内贴图效果**：给 Sandbox 里的球／地面接一张真实纹理 + Custom HLSL，主窗口与材质窗口同屏（1440×900 PNG）。
2. **双材质同屏独立 HLSL**：现在只有 192×144 夹具读回；要上图就得在真实场景里摆两块不同代码的材质。
3. **重启后恢复**：退出编辑器→重开工程→Surface graph 里节点与代码仍在（"重开"口径见 2.4）。
4. 启动页带秒数的完整窗口截图（或用现有 GIF，但按第 3 节口径降级）。

## 4. 启动反馈（`4b38651`、`92f75dc`）

### 4.1 修的是什么

- 现象：加载页对一个 GI 镜面 Shader 显示 `18/12`。原因是**分母仍是早期 12 项的硬编码预算**，而实际编译列表已扩到 24 项；外层进度又只增不减，于是项数越界、后续阶段停在过早到达的百分比上，最后两个探针调试 Shader 完全没有反馈。
- 修法（`4b38651`）：把"编译什么、第几项、共几项、每项占多少进度"统一到同一张 `scenePixelEntries` 表；depth-only 槽位跳过；失败的编译不发"完成"事件；管线总数用实际缓存数计算，不再写死 227。
- 第二层（`92f75dc`）：单项 Shader 编译仍会阻塞窗口，慢的条目在两次事件之间没有任何新画面。于是把**单条编译移到后台任务**，主线程每 ~100 ms 抽消息并重绘，在明细行追加该项已用秒数；总进度仍在该项完成后才推进。启动报告新增 `activityFramesSinceLastEvent`，回归脚本据此断言"长编译期间确实呈现过帧"。

### 4.2 数字（B1，来自本轮读到的原始 JSONL）

`artifacts/loading-dynamic/run-54db4e…/strict-d3d11/loading.jsonl`（严格 DX11、隔离工程、963×542）：

| 项 | 耗时 | 期间呈现帧数 |
| --- | --- | --- |
| `PSForward (3/24)` | 7,462 ms | 68 |
| `PSDeferred (5/24)` | 7,606 ms | 69 |
| `PSScreenSpaceGiComposite (15/24)` | 6,480 ms | 59 |
| `PSProbeComposite (16/24)` | 5,861 ms | 53 |
| `PSScreenSpaceGiSpecular (18/24)` | **8,302 ms** | **76** |
| `PSProbeLinear (17/24)` | 3,703 ms | 33 |
| 其余 18 项 | 约 20–230 ms／项 | 0–2 |

24 项合计约 40.4 s，整次启动（strict-d3d11）42.58 s——**启动时间几乎全在这 6 个重 Shader 上**（合计约 39.4 s），这也是"给单项加计时"值得写的原因。`window-check/events.jsonl` 是另一次同机形运行（用于最小化/恢复/关闭用例），数值同量级（最大 `PSScreenSpaceGiComposite` 8,976 ms／82 帧），说明数字可复现、不是单次偶然。回归矩阵：`results.json` 三个后端各 `passed:true`（strict-d3d11 42.58 s、native-d3d12 47.35 s、hybrid-d3d11Dxr 55.31 s，最大进度跳变 0.0435／0.104），缺材质 Shader 的隔离工程按预期 `exitCode:1`、无 Ready；`visualCapture` 字段明确写着"**未做像素捕获**"，presented 只证明加载窗成功提交过帧——不要用 `results.json` 冒充截图证据。

### 4.3 对读者意味着什么、值不值得一句

- 读者能感知的只有两件事：**加载页不再报错误的分母**（18/12 → 18/24）和**慢 Shader 时窗口不再假死、能看到"这一项已经跑了 8 秒"**。这属于"把加载页从装饰变成诊断工具"的小案例，规模不大但结论具体。
- **建议：值得 1–2 句**，不单独成节。可引用的硬数字：24 项、`18/24`、单项 8.3 s 且期间呈现 76 帧、启动总时长 42.6 s。不要写"启动变快了"——本轮没有任何优化提速的证据，这只是**反馈**修好。

## 5. 建议：在 DevLog03 放哪里、给多少字、配什么图

### 5.1 落点

现状：DevLog03 已计划 6 个技术模块（RHI／原生 DXR／GI 两条／AA 与阴影／诊断），其余进"其他变化"一段话；且那份底稿的"其他变化"边界句写着"**无纹理载荷／压缩／节点材质**"。

- **主建议（推荐）：一段话 + 一张图。** 理由：① 用户已定的重点是 GI／RHI／AA／硬件光追，材质图与主线正交；② 现有可用视觉证据只有工具窗截图，没有场景内画面，撑不起 600–1000 字的"每模块一图"规格；③ 这段工作真正的看点是"限制清楚"（只光栅、只三个表面输出、DXR 让位），正好适合压成 180–250 字。位置放在「其他变化」，紧随其后用两句话收启动反馈（或并入同一段）。
- **备选：独立一节 600–800 字。** 仅当同时满足：终点确定扩到 `9aa4e87`、愿意补拍场景内贴图／双材质同屏、且接受正文变成 7 个模块。结构可直接用：旧限制（参数式材质、无贴图采样）→ 设计选择（资产存图＋无代码走解释器／有代码才生成 PS）→ 共用与回退（Forward/Deferred/球共用；图材质让 DXR 让位并自动恢复）→ 证据（16 张位图跨 API 逐字节一致、UI 8 项断言、保存重开）→ 边界。
- **必须同步修正的既有文字**（否则正文自相矛盾）：DevLog03 底稿 §3「其他变化」的"无节点材质"边界句；公开 `README.md` 的 L585 "尚无…纹理采样"、L590 "材质编辑器是参数式，没有节点图"、L427 "材质唯一开放入口是 Standard.hlsli"（见第 8 节）。

### 5.2 最小可发布图与图注要点

**图 1（推荐直接发布）**：`material-graph-workspace.png`（1100×1010）。
图注要点：材质窗口的 **Surface graph** 页签；节点按求值顺序列出（1 贴图采样 → 2 乘法 → 3 Custom HLSL）；自定义函数体 `return float4(A.bgr, 1);`，A 接乘法结果；下方 `Compilation succeeded.` 与 Live preview 球；**Base color 接了第 3 节点，Roughness／Metallic 未连接、仍沿用材质原参数**；严格 D3D11、隔离 Sandbox 工程副本、产物早于 `9aa4e87` 提交 11 秒的同一代码树。不要在图注里说"模型已经贴上纹理"——图里没有场景视角。

**图 2（可选，启动反馈）**：优先新拍 963×542 全窗口且明细带 `x.x s` 的加载页；若用现成产物，只能用 `shader-progress.gif`（如实注明"局部录屏、51 帧／9.18 s／约 5.6 fps"），或 `specular-progress.png`（963×542，但**不含秒数**，图注只写 `18/24` 与 34%）。

## 6. 边界（写作时不能越线）

**纹理与采样**
- 单 mip、LOD 0、双线性过滤、Repeat 寻址；无 mipmap／各向异性／压缩纹理／图集。
- 上传格式 RGBA8；颜色贴图可开硬件 sRGB 解码（`DXGI_FORMAT_R8G8B8A8_UNORM_SRGB`），数据贴图走线性。图像解码用 Windows Imaging Component（PNG／JPEG／BMP／TIFF）。
- 图片必须位于工程 Content 内、以 `/` 分隔的相对路径引用；工程外图片由编辑器复制到 `Content/Textures`。**图片不打包进资产**，搬工程必须带图片。
- 找不到／解码失败 → 1×1 品红占位 + Runtime 警告，画面不崩；同一路径按 mtime 每 500 ms 检查一次热更新。
- 四套 UV 里，内置网格（球／平面／立方体）没有 UV0 流时，UV 节点会**按物体空间程序化生成**（球面经纬／平面 xz／立方体三向），这是为兼容老网格做的取舍，不是通用三平面贴图。

**节点与输出**
- 只有 10 种节点（Scalar／Color／UV／TextureSample／Add／Multiply／Lerp／Saturate／Channel／CustomHlsl）、3 个表面输出（Base color／Roughness／Metallic）；**没有** Normal、Emissive、Opacity、AO、位移，也没有节点画布（是"有序列表 + 下拉连线"，不是可自由摆放的图）。
- 上限 16 节点、4 次纹理采样、每段自定义代码 16 KiB；没有材质继承／实例／子图复用；复制材质会复制整张图。
- 自定义节点只有 `float4 A,B,C → float4`，不能在代码里新增贴图、采样器或常量；编译错误映射到 `Material node N` 行号，画面保留最近有效代码。

**性能**
- 每像素按 b11 指令循环求值（最多 16 步），无自定义代码时**不额外编译 Shader**；有自定义代码时只多编 2 个 PS 与图专属 PSO，按代码集合缓存。
- 常量 528 B／材质，绘制前上传并绑定 4 个 SRV。**本轮没有任何图材质的耗时／帧率测量**——正文不得写性能结论，除非补测。

**DXR／GI 兼容**
- 图材质存在即**整帧**停用硬件 DXR／GI 与解析光追画面（原因文案见 1.4），请求保留、恢复后自动重新启用；软件世界体素／探针的画外命中用基础参数，屏内 SSGI／SSR 能用到图结果。
- Vulkan／OpenGL 未接入（仓库里这两个后端本身尚未实现），不能写"未来可直接复用"当作已支持。

**编辑期与持久化**
- 图编辑在草稿层：图内 Undo/Redo 只管当前草稿；`Compile & preview` 通过后才进预览，有未编译代码时 `Apply` 直接拒绝；`Discard`／切换材质会丢草稿；材质级 Undo 不含图编辑。
- 校验与保存是事务式的：坏图拒绝加载／保存并保留上一份；"重开"目前只到"新资产库读盘往返 + 同进程 UI 断言"，**没有整进程重启后的 GUI 复核**。
- 材质球预览固定 Forward 路径，不能用来展示 Deferred 特有差异。

**证据边界**
- 本页所有运行结论是 B1（当次产物，本轮未跑）；`artifacts/material-graph/dx12/` 的失败日志、`dx11/` 的旧截图是**提交前过程产物**，只能写成"过程中发现并修掉"，不能写成"当前仍存在"。
- `loading-dynamic` 的 `results.json` 明示未做像素捕获；不要用 presented 计数当截图证据。
- 逐提交表里的 `dx12-final` DXR 回退 PASS 只在 DXR 可用的设备上执行（本机 RTX 5060）；换机器不能假设打印同一行。

## 7. 升 A 的最小重跑建议

前提：工作区干净、HEAD = 最终终点、用隔离工程副本、记录 exe SHA256 与 `git rev-parse HEAD`。`--material-graph-self-test` 自身会把 `--project` 指向的工程整份复制到 `%TEMP%/RAEngineSelfTest-<pid>` 再跑、退出时删除（`MinimalApp.cpp`），所以真实工程不会被写。

| 优先级 | 命令 | 验收 |
| --- | --- | --- |
| P0 | `RestArtEngine.exe --project <Sandbox 隔离副本> --backend d3d11 --no-backend-fallback --material-graph-self-test --capture-dir artifacts/devlog03-material-graph/dx11` | 两条 PASS；`material-graph-ui.json` `passed:true`；记录 validation 计数 |
| P0 | 同上换 `--backend d3d12` | 三条 PASS（含 DXR 让位／恢复） |
| P0 | `ctest --test-dir build/cmake-vs2022 -C Debug --output-on-failure` | 全过并记录实际总数（本轮产物是 31/31，不能沿用到别的 HEAD） |
| P1 | 场景内实拍：Sandbox 球／地面接纹理 + Custom HLSL，主窗＋材质窗同屏 1440×900 | 图上能看到贴图生效与节点；图注写明材质、UV 通道、sRGB 开关 |
| P1 | 重启复核：保存→退出→重开工程→Surface graph 显示节点与代码 | 这是把 2.4 的"重开"补成完整口径的唯一方法 |
| P2 | `scripts/Test-LoadingProgress.ps1 -Executable <exe>` + 带秒数的加载页截图 | 24 项开始／完成成对、单项耗时可见 |

## 8. 本轮核到的文档漂移

> 行号取自本轮工作区的 `README.md`（该文件另有未提交的构建助手改动，提交后行号可能移位，按文字检索）。

| 位置 | 现状 | 应改为 |
| --- | --- | --- |
| `README.md:590` | "材质编辑器是参数式，没有节点图 / 材质继承" | 已有逐材质 Surface graph（贴图采样、10 种节点、自定义 HLSL）；仍**没有**材质继承 |
| `README.md:585` | "尚无切线、顶点色、纹理采样、MTL／DCC 材质图转换…" | 顶点属性部分仍成立，但"纹理采样"要限定为**顶点级／导入侧**仍无，否则与运行时图材质矛盾 |
| `README.md:427` | "材质唯一开放入口是 `Standard.hlsli` 的 `EvaluateMaterial`" | 逐材质图输出会覆盖其 albedo／roughness／metallic；共享入口仍是公共表面逻辑的入口 |
| `README.md:519-566` 自测表 | 没有 `--material-graph-self-test` | 补一行（与 `--material-render-state-self-test` 并列） |
| `README.md:579` | "原生 D3D12 … 尚无 DXR／GI" | 与 `docs/RenderBackends.md` 和 `dx12-final` 实跑冲突（原生 DXR 已可激活）；至少应改为指向后端矩阵 |
| `local/docs/DevelopmentChanges-DevLog03.md` §3「其他变化」 | 边界写"无节点材质" | 该期终点若含 `9aa4e87`，这句必须删改 |
| `docs/RenderingDevelopment.md` 材质图表 | 已由 `093fc9e` 更新，口径正确 | 可直接引用 |

已正确更新、可放心引用的公开文档：`docs/AssetFormat.md`（`payload.graph` 与 `customHlsl` 两段）、`docs/EditorGuide.md#用贴图和节点定义材质`、`docs/GuiDevelopment.md`（三页签）、`docs/RenderingDevelopment.md`（图的使用位置表 + 采样限制）。任务记录 `local/docs/tasks/2026-11-30-material-graph/{README,v1,v2}.md`、`2026-11-18-loading-progress/{v4,v5}.md` 与讨论记录、经验也按 B2 引用即可。

## 9. 一页速查（给正文/事实卡的硬事实）

- 5 个提交、+1,959／−347；资产 `5c9ace6`、渲染 `093fc9e`、编辑器 `9aa4e87`、启动反馈 `4b38651`＋`92f75dc`。
- 图存在 `.rasset` 的 `payload.graph`（version 1，节点按求值顺序，输出 -1 表示沿用原参数），不打包图片。
- 上限：16 节点／4 采样／16 KiB 代码／UV0–3／3 个表面输出。
- 无自定义代码 → 共享解释器，不重编 Shader；有代码 → 只候选编译 2 个光栅 PS，按代码集合缓存。
- Forward、Deferred 与 160 px 材质球共用同一张图（球固定 Forward）；阴影／描边／后处理不求值。
- 图材质可见 → 硬件 DXR／GI／解析光追整帧让位（原因原文 `A visible material graph requires raster shading.`），请求保留，取消后自动恢复。
- 严格 D3D11 与原生 D3D12 的同夹具读回**逐字节相同**（16 张 BMP 只有两个不同哈希）。
- 保存重开：CPU 逐字段往返 + 同进程新资产库加载；**未做整进程重启 GUI 复核**。
- 启动页：24 项真实列表（2 VS + 20 PS + 2 调试），单项 8.3 s 期间呈现 76 帧，启动总时长约 42.6 s。
- 可直接发布图：`dx11-final/material-graph-workspace.png`（1100×1010）；启动反馈图需重拍或按窄条 GIF 降级使用。
