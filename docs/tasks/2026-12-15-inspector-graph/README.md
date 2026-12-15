# 主场景 Render Graph 与 Frame Inspector 资源追踪

引擎提交 `bd5b27b` 和 `e7b22f5`。[v1](v1.md) 记录编译图、捕获格式与面板交互，[v2](v2.md) 核对实际输出，[v3](v3.md) 修正窄面板的资源名和抓帧设置，[v4](v4.md) 验证跨后端加载和 v2 兼容。经验见[原生诊断](../../experience/NativeDiagnostics.md)。目前仅捕获选定边界的冻结资源，无逐 Draw 重放。
