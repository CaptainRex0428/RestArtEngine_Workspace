# 编辑器自测（--editor-self-test）经验

## 场景

在无前台窗口的自动化会话里跑 `--editor-self-test`，或给编辑器 UI 增加控件后维护这套端到端自测。

## 做法

1. **前台激活要显式争取**：测试进程若不是前台，Windows 会拒绝 `SetForegroundWindow`。用 `AttachThreadInput` 附加到当前前台线程，再 `ShowWindow` / `BringWindowToTop` / `SetForegroundWindow` / `SetFocus`，最后解除附加。先探测 `GetForegroundWindow` 的 pid，能快速判断是不是环境问题。
2. **夹具目录必须可重入**：固定写 `output/<Fixture>` 的测试，在写入前 `remove_all`。否则上一次失败运行的残留会让计数、扫描类断言以奇怪方式失败。
3. **滚动断言不要假设一次到位**：`SetScrollY(ScrollMax)` 后，新可见内容的布局可能继续增大 `ScrollMax`。重设并重新捕获，直到稳定；诊断时只读窗口字段，不要在 ImGui 上下文之外调用 `GetIO()` 等 API。
4. **ImGui disabled 作用域按“控件归属”管理，不按 UI 分组**：一个 UI 组可以包含多个 effect（例如 “Anti-aliasing” 同时有 FXAA 和 TAA）。每个 `enabled` 复选框应关闭上一个作用域、再按需开启自己的作用域；只按组切换关闭会留下未配对的 `BeginDisabled`。
5. **断言会挂住进程**：`IM_ASSERT` 在 Windows debug 构建里可能弹对话框等待输入，自动化会看起来“卡住”。把断言当失败处理，并在复现时先 `Stop-Process`。

## 验证

- `--editor-self-test` 退出码 0，日志中所有段为 PASS，`D3D11 validation errors: 0`。
- 失败时保留 `[focus]` / `[scroll]` / 窗口名诊断输出，下一次排查不用再猜。

## 边界

- `AttachThreadInput` 是测试侧兜底，不改变编辑器正常运行时的窗口激活行为。
- 自测依赖真实窗口与输入注入，适合在有交互桌面的 Windows 会话运行；纯 headless CI 需要额外的窗口站/桌面配置。

## 将实际前台与跨窗投递分开

窗口可见时，系统前台仍可能由锁屏或其他进程持有。先保存窗口归属、可见性与退出码。系统前台组受阻时单列 blocked，同进程错误窗口仍判失败。单独通过真实平台窗口和 ImGui 事件验证拾取、拖放、快捷键隔离与重新停靠，不能替代 Win32 前台验证。撤销后要等 Details 的下一帧焦点请求执行，再发起另一窗口操作。

设置重启应读保存按钮真正写出的清单，结合全新进程和命令行覆盖检查实际设备。布局重开在 ini 插入可识别的注释，退出后确认 ImGui 已重写并比较各面板 DockId，排除仅读取原文件的假通过。见[独立回归组](../tasks/2026-12-31-editor-regression/README.md)。

## 使用实际控件位置与有效绘制面积

显示器 DPI 决定系统标题栏的尺寸，测试中的 ImGui 字体与样式缩放是额外变量。拖出页签以实际页签中心和相对位移为准。工具浮在场景上方时先处理激活消息，再确认输入点确实落在场景窗口。需要四个视图时，保证除去工具栏和面板后的区域足够大。另测小尺寸时保留正常的单活动视图降级。

保存重开画面对照应在最后一次影响场景的操作之后、保存之前采集，避免把更早的导入、删物体或渲染模式变化混在同一断言里。见[高 DPI 验证](../tasks/2026-12-31-editor-regression/v5.md)。
