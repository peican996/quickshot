# QuickShot V1 功能实现与审核报告

## 1. 范围与基线

| 项目 | 值 |
|---|---|
| 基线 | `main` @ `4f4a871c072f44334b3abc07a27af8ec76c953ee` |
| 功能分支 | `feature/v1-delay-picker-pin` |
| 本轮范围 | 延迟截图、屏幕取色器、钉图增强（透明度/缩放/锁定/点击穿透/关闭全部） |
| 不在范围 | 截图历史、开发者模式、持久化设置 |
| 架构约束 | 纯 C / Win32 / GDI+，单文件，不引入第三方依赖 |

## 2. 三个 Agent 的分工与独立提交

| Agent | 独立提交 | 负责模块 |
|---|---|---|
| V1-A | `e74e4083` | 延迟截图 2/5/10 秒 + 取消 |
| V1-B | `5e5bc060` | 屏幕取色器 + 放大镜 + HEX/RGB + 复制 |
| V1-C | `ab81a363` | 钉图透明度/缩放/锁定/点击穿透/关闭全部 |

三个 Agent 均在独立 worktree（`qs-v1a/b/c`）中只修改 `shot.c`，编译检查后各自提交；主 Agent 依次 cherry-pick 集成，仅 V1-C 的自检代码区块与 V1-B 发生一次插入冲突，已手工拆分为两段（取色器用例、钉图用例全部保留）。

## 3. 主 Agent 的接线与审核修正

### 3.1 统一接线（Agent 按约定未改）

| 内容 | 位置 |
|---|---|
| 托盘“延迟截图”子菜单（2/5/10 秒 + 取消，倒计时中才可用） | `ShowTrayMenu` |
| 托盘“屏幕取色” | `ShowTrayMenu` + `WM_COMMAND` |
| 托盘“关闭全部钉图”（无钉图时置灰） | `ShowTrayMenu` + `WM_COMMAND` |
| 退出顺序：`PickerStop()` → `PinDestroyAll()` → `FreeGlobalFonts()` → `GdiDeferReleaseAll()` | `WinMain` |
| 自检退出兜底：`PickerStop()` / `PinDestroyAll()` | `RunStabilityTest` teardown |
| 8 个新增自检函数注册 | `RunStabilityTest` 正常路径段 |

### 3.2 审核中发现并修正的问题

| # | 问题 | 处理 |
|---|---|---|
| 1 | 延迟测试后 GDI 基线 `+5`：`StartCapture` 每次调用 `OverlayGdiInit()` 都会重新创建 12 个全局笔刷/画笔，覆盖旧句柄导致泄漏（此前审计的 P3 项被真实触发） | 把 `OverlayGdiInit` 改为幂等（`if (!g_xxx) g_xxx = Create...`），`TestOverlayEnsureGdi` 同时检查笔和刷；修复后 GDI 恢复 `27 -> 21` |
| 2 | 倒计时中从托盘/菜单直接“截图”会把倒计时气泡拍进图 | `StartCapture` 入口增加 `if (g_delayActive) CancelDelayedCapture();` |
| 3 | 取色器使用 `WS_EX_NOACTIVATE`，收不到 `WM_KEYDOWN`，Esc 实际无效 | 在 `WM_TIMER` 中轮询 `GetAsyncKeyState(VK_ESCAPE)`，命中即 `PickerStop()` |
| 4 | 自检未注册新用例、退出未兜底释放取色器/钉图 | 已补注册与 teardown 调用 |
| 5 | V1-A/V1-C 的测试函数未使用告警 | 由注册消除；编译 0 警告 |

## 4. 功能实现摘要

### 4.1 延迟截图

- `StartDelayedCapture(sec)` / `CancelDelayedCapture()` / `DelayOnTick()`（约 L3588-L3649）。
- 复用 `QS_Toast`：新增 `ToastShowInternal(..., countdown)` 与两个 timer ID；倒计时每秒更新文案，归零时**先 DestroyWindow 再 StartCapture**。
- 热键语义：倒计时中再按热键 = 取消；托盘菜单可取消；托盘/菜单直接截图会先撤掉倒计时。
- 无新增窗口类，无新增常驻 GDI。

### 4.2 屏幕取色器

- 新增 `QS_Picker` 窗口类（惰性注册），`PickerStart/Stop/PickerProc/PickerDraw/PickerSampleAt/PickerSampleFromDC/ColorToHex/PickerCopyCurrent`（约 L3580-L4160）。
- 15×15 源区域 8× 放大（`StretchBlt`，`COLORONCOLOR`），显示 HEX/RGB、色块与中心像素框；左键复制 HEX 并退出，右键或 Esc 退出。
- 资源：缓存的屏幕 DC + 一块 15×15×8 的内存 DIB，`WM_DESTROY` 统一释放，`PickerStop` 可重复调用。

### 4.3 钉图增强

- `PinData` 改为自引用结构，新增 `baseW/baseH/scalePct/alpha/locked/clickThrough/next`。
- `g_pinList` 注册表：`PinRegister/PinUnregister/PinDestroyAll`，退出与托盘“关闭全部钉图”使用。
- 缩放只改窗口尺寸，`WM_PAINT` 用 `StretchBlt(HALFTONE)` 从原 DIB 绘制，**不缓存缩放位图**，避免每图约 33 MB 的额外内存。
- 右键菜单：透明度 100/80/60/40%、缩放 50/100/150/200%、锁定、点击穿透、复制、另存、关闭、关闭全部。
- 窗口样式 `WS_EX_LAYERED`，`SetLayeredWindowAttributes` 控制透明度；点击穿透切换 `WS_EX_TRANSPARENT`。

## 5. 新增自检（8 个函数）

| 测试 | 覆盖 |
|---|---|
| `TestDelayedCaptureState` | 倒计时启动/取消状态、100 次循环 GDI 不增长 |
| `TestDelayedCaptureExpire` | 归零时气泡先销毁、截图启动、会话清理 |
| `TestColorToHex` | 大小写/补零/缓冲区不足不写入 |
| `TestPickerSampleDib` | 注入 DIB 像素采样、越界与空参数 |
| `TestPickerLifecycle` | 50 次启动/停止、重复调用、GDI 回基线 |
| `TestPinZoomMath` | 25/100/400%、最小 8px、越界夹取 |
| `TestPinListLifecycle` | 3 个钉图注册/销毁、幂等、GDI 回基线 |
| `TestPinStyleToggle` | alpha 夹取、`WS_EX_TRANSPARENT` 置位/清除、锁定 |

`--stress-test` 断言数：**183 → 226**。

## 6. 编译与测试结果

| 项目 | 结果 |
|---|---|
| Release `gcc -O2 -s -Wall` | 退出码 0，0 警告 |
| Debug `gcc -O0 -g -Wall` | 退出码 0，0 警告 |
| `--stress-test` | 226 PASS / 0 FAIL |
| `--capture-test` | 0，热键 ok、`png: ok` |
| `--toolbar-test` | 0，`cursor mismatches: 0` |
| `--demo` | 0，SHA256 `A8D9086C…28F2` 未变 |
| 连续稳定性 | 5/5 通过（每轮 226 PASS / 0 FAIL） |

## 7. GDI 资源

```text
gdi total: 27 (base) / 32 (with globals) -> 21
gdi failures: select=4 restore=109 release=6 | held=0 batch=0 tracked=0
```

- 正常路径失败计数增量为 0；注入失败计数与修复前一致。
- 延迟截图、取色器、钉图测试结束后托管结构与 GDI 均回基线。
- 取色器 50 次启停、钉图 3 窗口创建销毁、倒计时 100 次启停均无增长。

## 8. 已知限制

1. 延迟时长与取色器缩放倍数暂未持久化（菜单固定 2/5/10 秒、放大固定 8×）。
2. 点击穿透后窗口收不到右键，只能通过托盘“关闭全部钉图”恢复；未做“恢复全部交互”菜单。
3. 钉图缩放不重采样原图，超过 200% 会偏软（为避免每图 33 MB 缓存的有意取舍）。
4. 取色器放大镜固定 120px，不做 DPI 缩放；混合 DPI 下按物理像素取色。
5. 历史、开发者模式未实现（按 V1 范围）。

## 9. 结论

- V1 三项功能已完成并接入托盘/退出/自检。
- 8 个新测试全部注册，`--stress-test` 由 183 增至 226 项断言，5 次连续运行全绿。
- 新增资源均沿用现有 GDI 托管/`GdiDiscardBitmap` 规则，退出时 `held/batch/tracked = 0`。
- 建议在实机验证：双屏/混合 DPI 下延迟截图与取色、钉图透明度与穿透、倒计时取消路径。
