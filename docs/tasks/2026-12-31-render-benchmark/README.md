# P3 · 同场景比较三种启动模式

基线为 `9148bf0`，引擎提交 [`1efd367`](https://github.com/CaptainRex0428/RestArtEngine/commit/1efd367834ef3188e49da1dedcef2662c47ffbce) 已推送到 `master`。[首次短测](v1.md)暴露构建副本的时间戳问题。[重新编译与小步优化](v2.md)通过 Debug 验收。[第一轮完整数据](v3.md)发现 D3D11 等待异常。采用原生栅栏并复核后，以[最终三轮结果](v4.md)为准。90 个进程全部通过。

[运行命令与字段定义](../../../../docs/RenderScale.md) · [测量经验](../../experience/RenderBenchmark.md) · [原生帧对照](../2026-12-31-frame-comparison/README.md)

主设备、功能请求和派发计数分开验证。脚本用固定提交导出模板，在进程内生成相同的几何和纹理。没有使用开发机私有模型。不将同步场景帧延迟当作编辑器帧率。
