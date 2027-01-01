# P0 · 干净检出下验证启动与回退

从 `9148bf0` 的 Sandbox 生成隔离样例。已通过[六案与画面检查](v1.md)，并在隔离构建中[模拟原生目标失效](v2.md)。正式启动接口未包含故障注入。引擎提交 [`dec65d6`](https://github.com/CaptainRex0428/RestArtEngine/commit/dec65d60588c6129a1145dff6abbece61cd28e06) 已推送到 `master`。

正常硬件上两种原生策略都应使用 D3D12。受控失效验证启动阶段策略，实际运行时设备移除和热切换另行设计。参照[后端选择经验](../../experience/BackendSelection.md)。
