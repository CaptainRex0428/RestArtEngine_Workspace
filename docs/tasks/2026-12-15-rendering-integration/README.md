# 五项渲染改动的集成验收

基线为[整体核对](../../conversations/2026-12-15-engine-progress.md)时的 `a310493`。用户确认实现并提交五项改动。按同一提交、同一示例和明确的后端选择复核。各专项在开发中使用的程序和采样条件与最后一轮可能不同，集成结果以 [v4](v4.md) 为准。

| 目标 | 引擎提交 | 专项记录 |
| --- | --- | --- |
| 1. 设置联动与当前设备状态 | `dcbb162`、`e440f98` | [后端和 GI 的编辑顺序](../2026-12-15-project-settings/README.md) |
| 2. 光追命中使用图材质 | `5d754f9` | [主命中、镜中离屏物体与多槽绑定](../2026-12-15-dxr-graph-materials/README.md) |
| 3. 原生 D3D12 日常编辑效果 | `c995421`、`965043c`、`3a8791f` | [景深、选中描边、实时间接光与局部投影](../2026-12-15-native-camera-effects/README.md) |
| 4. 渲染图和原生帧检查 | `bd5b27b`、`e7b22f5` | [依赖、版本、现场绑定和离线包](../2026-12-15-inspector-graph/README.md) |
| 5. GI 稳定性、反射与成本 | `9de7764`、`ae4903d`、`69873e7`、`f5ca9ed` | [混合漫反射](../2026-12-15-hybrid-gi/README.md)、[低采样实时路径追踪](../2026-12-15-realtime-reconstruction/README.md)、[粗糙金属](../2026-12-15-metal-reflections/README.md) |

公开技术说明随引擎 `4226271` 更新。集成过程见 [v1 构建与结构对齐](v1.md)（`6290c58`）、[v2 窄面板与跨后端读回](v2.md)（`e7b22f5`、`a68b69f`）、[v3 AA 与 GC 回归](v3.md)（`887a233`、`e440f98`）、[v4 正式提交验收](v4.md)及 [v5 千万三角形对照](v5.md)。[讨论与取舍](../../conversations/2026-12-15-rendering-integration.md)说明为何同时检查运行路径和像素。另见[场景着色器编译与 GPU 成本](../2026-12-15-shader-build-cost/README.md)（`3eb61e6`）。

后续关注复杂场景的图材质成本、薄墙和运动中的亮点。整套编辑器跨窗拖放需要可用的交互桌面。外部 RenderDoc、命令重放与像素历史单独验收。复用[后端选择](../../experience/BackendSelection.md)、[图材质](../../experience/MaterialGraph.md)、[RHI 迁移](../../experience/RhiMigration.md)、[原生帧检查](../../experience/NativeDiagnostics.md)和[GI 验证](../../experience/RealtimeGiVerification.md)的判断方法。
