# P1 · Frame Inspector 的同帧 Pass 对照

从 `9148bf0` 增加[资源匹配、差值与缓存](v1.md)，再加入[宽窄界面、离线包与峰值定位](v2.md)。引擎提交 [`202f70a`](https://github.com/CaptainRex0428/RestArtEngine/commit/202f70a98744afe5117bab6887ad4ed8daeb94fb) 已推送到 `master`。使用步骤见[公开说明](../../../../docs/Diagnostics.md)，后续吞吐测量见[性能基准](../2026-12-31-render-benchmark/README.md)。

入口在 Diagnostics 的 Frame Inspector。选择实际执行且两侧均有冻结图像的阶段，抓取下一场景帧后用 Compare pass 检查。缺任一侧时仍可单图浏览。不支持追溯任意 Draw 的实际历史或重放。经验见[原生诊断](../../experience/NativeDiagnostics.md)。
