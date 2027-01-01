# P2 · 编辑器的独立回归组

**四组通过**。最后一次以同一份 Debug 程序运行 `-Group all`。常规编辑、设置重启、跨窗输入、Win32 真实前台逐组通过。引擎提交 [`8554be9`](https://github.com/CaptainRex0428/RestArtEngine/commit/8554be94b46a8eb4b5410e2d1c9135fe0fac0957) 已推送到 `master`。

- [拆分与重启](v1.md) · [注入与前台边界](v2.md) · [撤销后的聚焦](v3.md)
- [Win32 实际前台](v4.md) · [高 DPI 与紧凑工具栏](v5.md) · [四视图空间](v6.md) · [保存重开与最终结果](v7.md)

解锁后保持测试窗口可用，在引擎根运行 `./scripts/Test-EditorRegression.ps1 -Group windows`。可指定 Debug 可执行文件。保留完整的 full 入口。见[回归经验](../../experience/EditorSmoke.md)与[使用说明](../../../../docs/EditorGuide.md)。
