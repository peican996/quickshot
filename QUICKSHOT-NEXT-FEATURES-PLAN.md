# QuickShot 下一阶段功能规划与架构评估

> 本轮只做代码分析与技术设计，不修改生产代码、不提交代码。
> 审查基线：`main` @ `4f4a871c072f44334b3abc07a27af8ec76c953ee`（`shot.c` 6505 行，Release 产物 152,576 字节）。

## 1. 当前代码架构分析

### 1.1 总体结构

- 单文件纯 C / Win32 / GDI+，单线程 UI，无第三方运行时；全部状态为文件级全局变量。
- 窗口类共 4 个：`QS_MsgWnd`（隐藏消息窗）、`QS_Overlay`（截图遮罩）、`QS_Pin`（钉图）、`QS_Toast`（提示气泡），另有 EDIT 子控件；类注册集中在 `WinMain`（约 L6393-L6417）。
- 消息入口：`MsgProc`（托盘/热键/菜单，L3489）、`OverlayProc`（截图交互，L2912）、`PinProc`（L2659）、`ToastProc`（L1603）、`EditProc`（文字输入，L2387）。

### 1.2 全局状态与资源生命周期

| 资源 | 所有者 | 释放入口 |
|---|---|---|
| 截屏三缓冲 `hbmCap/hbmDim/hbmBack` + 三 DC + `pixCap` | `g_ov` | `FreeCapture`（L1029），`OverlayReleaseAll` 兜底 |
| 标注数组 `g_ann[MAX_ANNOT=32]`、`g_numberNext` | 全局 | `OverlayReleaseAll`、新选区清空 |
| 文字编辑 `g_edit/g_editFont/g_editEditing` | 全局 | `TextEditDestroy`（先销毁控件再删字体） |
| 12 个 UI 笔刷/画笔 | 全局 | `OverlayGdiFree` |
| 4 个全局字体 | 全局 | `FreeGlobalFonts`（生产与自检共用） |
| 马赛克缓存（按标注下标） | 全局数组 + scratch | `MosaicCacheFree/FreeAll` |
| 钉图 `PinData` + DIB + DC | 每个窗口 `GWLP_USERDATA` | `PinProc WM_DESTROY` |
| 临时笔/刷/字体 | 动态托管链表 `GdiHeldNode` | `GdiTrackAdd/GdiTrackForget/GdiFlushDeferred` |

关键约束：**同一时刻只允许一个截图会话**（`StartCapture` 用 `g_ov.hwnd` 守卫，L3293）；钉图窗口则天然支持多个（每个窗口独立 `PinData`），但没有全局钉图列表，退出只能依赖各窗口 `WM_DESTROY`。

### 1.3 托盘、热键与菜单

- 热键：`HotkeyTryApply`（L3364）先注册新 ID、成功后才注销旧 ID 并更新 `g_mods/g_vk`；`HotkeyRegisterOnStartup` 支持预设与回退；`WM_HOTKEY` 在 `MsgProc`（L3500）过滤 ID 后调用 `StartCapture`。
- 托盘：`ShowTrayMenu`（L3410）每次动态构建菜单；菜单 ID 为 `MENU_SHOT/SAVEFILE/AUTOSTART/OPENDIR/EXIT` 与 `MENU_HK_BASE+…`；`WM_COMMAND` 在 L3505。
- 设置：`LoadSettings` / `SaveSettingDword`（`REG_PATH=Software\QuickShot`），当前只有 `SaveFile/HotMods/HotVk` 三个键；**没有字符串设置写入 helper**，新增模板类配置需要补 `SaveSettingString`。

### 1.4 截图捕获与多显示器

- `CaptureVirtualScreen`（L985）按虚拟桌面整体抓取（`SM_XVIRTUALSCREEN` 等），三份 top-down 32bpp DIB：原图、变暗图、绘制后备图；`OvDimBuffers`（L933）逐像素变暗并补 alpha。
- 多显示器是“一个跨全虚拟屏的遮罩窗口”，不是每屏一个窗口；进程为 Per-Monitor V2 DPI aware，但混合 DPI 屏下仍以物理像素为主，坐标换算需谨慎。
- 内存：三缓冲约 `3 × W × H × 4`，1080p ≈ 24.9 MB，1440p ≈ 44 MB，4K ≈ 95 MB；这是当前最大常驻峰值，且只在截图会话内存在。

### 1.5 钉图窗口

- `CreatePinWindow`（L2770）为每次钉图 `calloc` 一个 `PinData`，创建 `QS_Pin` 窗口；`WM_DESTROY` 释放 DIB/DC 并清 `GWLP_USERDATA`。
- 已支持拖动、右键菜单（复制/另存/关闭），**多图同时置顶已经可行**；缺的是缩放、透明度、锁定、点击穿透和统一管理。

### 1.6 剪贴板与 PNG

- `BuildFinalBitmap` 生成 bottom-up 32bpp DIB 并把标注烘焙进去；`CopyDibToClipboard`（L1506）以 `CF_DIB` 交付；`SaveBitmapToPng`（L1552）走 GDI+ 编码；`BuildUniqueShotPath`（L1571）用 `CREATE_NEW` 占位防覆盖。
- 提交路径 `OverlayFinish`（L2837）：`BuildFinalBitmap → CopyDibToClipboard → 可选 SaveBitmapToPng → Toast`，资源全部在函数内释放。

### 1.7 GDI 所有权

- 临时对象创建时 `GdiTrackAdd` 预分配凭据；删除失败转托管链表；绘制路径通过 `GdiPaintBatch` 交接；退出断言 `held/batch/tracked == 0`。
- 位图统一走 `GdiDiscardBitmap`（`GdiTryDelete` + `GdiHeldTake`）。**新增功能必须沿用这套模型**，不能引入“裸 DeleteObject 后置 NULL”的新路径。

### 1.8 自检体系

- `--stress-test` 当前 183 项断言：预热、捕获/文本/马赛克循环、贴图、热键、GDI 生命周期、容量/所有权、恢复失败绘制、位图删除失败、路径边界、文字编辑/撤销等；含计数器快照与故障注入。
- `--capture-test` / `--toolbar-test` / `--demo` 为独立入口；`isTest` 用 `wcsstr` 子串判断（新增入口前建议改为精确参数解析）。
- 现有测试全部是“进程内 + 消息驱动”，新增功能应复用同一模式，避免引入外部依赖。

## 2. 五个功能可行性分析

### 2.1 延迟截图（可行性：高）

- 计时器：`QS_MsgWnd`/Toast 已在用 `SetTimer`（`ToastProc` 使用 timer id 1）。可新增独立 timer id 2，或在 Toast 上扩展“倒计时模式”。
- 取消：再次按热键、托盘“取消倒计时”、Esc 均可取消；需要明确热键在倒计时中的语义（建议：取消本次倒计时，不立即截图）。
- 捕获自身 UI：`Toast` 是独立窗口，`CAPTUREBLT` 会把它拍进去。**倒计时结束抓屏前必须先销毁/隐藏 Toast**；这条与现有“提示气泡被冻结”的 P3 同源。
- 内存/体积：<1 KB 代码，无新增常驻资源。
- 风险：低。主要风险是重复触发与 Toast 生命周期。

### 2.2 屏幕取色器（可行性：高，交互细节中等）

- 需要一个置顶小窗口显示色块、HEX/RGB 与放大镜；`GetCursorPos` + 定时器采样，或 `WM_MOUSEMOVE`（窗口不抢焦点时用定时器更稳）。
- 放大镜：从屏幕 DC `BitBlt` 15×15 到内存 DIB，`StretchBlt` 放大 8×（`HALFTONE`/`COLORONCOLOR`），再画准星；无需 GDI+。
- 复制：`CF_UNICODETEXT`，与现有 `CF_DIB` 互不影响。
- 多显示器：直接用虚拟屏坐标 `GetDC(NULL)`；混合 DPI 下取的是物理像素，符合取色语义。
- 内存：约 60 KB（放大镜位图），只在取色器开启时存在。
- 风险：低-中。`GetPixel` 对屏幕 DC 较慢，必须限制为单像素、20-30 Hz；窗口需 `WS_EX_TOOLWINDOW` 且不抢焦点。

### 2.3 钉图增强（可行性：高）

- 多图置顶已具备；缩放/透明度/锁定/穿透都在 `PinProc` 内扩展即可。
- 透明度：`WS_EX_LAYERED` + `SetLayeredWindowAttributes(alpha)`；点击穿透：切换 `WS_EX_TRANSPARENT`。
- 缩放：基于原 DIB 重采样到新尺寸（`StretchBlt` + `HALFTONE`），缓存一份缩放位图，避免每帧重采样；缩放范围建议 25%–400%。
- 位置锁定：`PinData.locked` 控制 `WM_LBUTTONDOWN` 拖动。
- 管理：新增 `g_pinList`，支持“关闭全部/恢复全部”；点击穿透后无法右键，必须能从托盘操作。
- 内存：不缩放时不增加；缩放缓存最坏为全屏 4K ×4 ≈ 33 MB/图，需要上限与释放路径。
- 风险：中。主要风险是资源所有权（缩放位图必须走 `GdiDiscardBitmap`）与退出顺序（先销毁所有钉图，再 `GdiDeferReleaseAll`）。

### 2.4 截图历史（可行性：中，工程量最大）

- 持久化：`%LOCALAPPDATA%\QuickShot\history\` 下存索引（每行：时间、路径、宽高、缩略图路径）+ 缩略图 PNG；原子写（临时文件 + `MoveFileEx` 替换）。
- 100 条上限：按数量 + 年龄/大小清理；只删除自己生成的缩略图与截图文件，不碰用户其它文件。
- 展示：独立 `QS_History` 窗口（LISTBOX 或自绘列表）+ 双击打开/右键菜单（复制、另存、删除、定位文件）。
- 内存：索引 ≈ 30 KB；缩略图建议落盘（100 张 ≈ 2-4 MB 磁盘），列表只按需加载；若做内存缓存，20 张 160×90×4 ≈ 1.2 MB。
- 风险：中-高。涉及文件系统、并发（保存中/删除中）、旧文件缺失、索引损坏、隐私（截图内容落盘）。需要“历史目录可配置/可关闭”。

### 2.5 开发者模式（可行性：中）

- 组成：Bug 编号/时间戳水印、敏感信息遮挡（复用马赛克）、问题描述模板、自动命名。
- 水印：新增标注类型 `AN_STAMP` 或直接复用 `AN_TEXT` + 固定样式；建议新增类型，避免污染用户文字编辑逻辑。
- 遮挡：现有马赛克工具已满足，只需在 UI 上标注“开发者模式推荐用马赛克遮挡”。
- 命名：模板字符串（如 `bug-{id}-{yyyyMMdd-HHmmss}`），需要非法字符过滤与长度校验；`BuildUniqueShotPath` 增加模板分支。
- 描述模板：复制到剪贴板（`CF_UNICODETEXT`），不落盘。
- 内存/体积：可忽略；主要成本是输入 UI 与文案。
- 风险：低-中。模板注入/非法字符、文件名长度、隐私。

## 3. 难度与优先级

| 功能 | 复杂度 | 用户价值 | 风险 | 建议优先级 |
|---|---|---|---|---|
| 延迟截图 | S | 高（菜单/悬浮提示场景） | 低 | P0 |
| 屏幕取色器 | M | 高（独立工具属性） | 低-中 | P0 |
| 钉图增强 | M | 中-高 | 中 | P1 |
| 截图历史 | L | 中-高 | 中-高 | P1（先做 Lite） |
| 开发者模式 | M | 中（垂直场景） | 低-中 | P2 |

## 4. 推荐模块划分（V1 仍保持单文件）

不拆分 `shot.c`，用清晰的分节注释与统一前缀隔离新模块，避免与现有 6505 行代码交叉：

```text
/* ==== 延迟截图 ==== */      Delay*
/* ==== 取色器 ==== */        Picker*
/* ==== 钉图增强 ==== */      Pin*
/* ==== 截图历史 ==== */      History*
/* ==== 开发者模式 ==== */    Dev*
```

若后续超过 ~8000 行，再单独做一次“纯机械拆分”（core/capture/annot/pin/history），拆分提交不得混入功能改动。

## 5. 函数级改造方案

### 5.1 延迟截图

**修改**
- `MsgProc`（L3489）：新增 `WM_TIMER`（timer id 2）分支；`WM_HOTKEY`（L3500）在倒计时中改为“取消倒计时”。
- `ShowTrayMenu`（L3410）：新增“延迟截图”子菜单（2/5/10 秒）+“取消倒计时”（仅倒计时中可用）。
- `ToastShowAt/ToastProc`（L1603/L1682）：支持倒计时模式（每秒更新文案），或新增独立倒计时窗口；二选一，推荐复用 Toast 并加模式字段。
- `StartCapture`（L3290）：倒计时结束时调用；进入前确保 Toast 已销毁。
- `LoadSettings` / `SaveSettingDword`：新增 `DelaySec`（0=关闭，2/5/10）。

**新增**
- `StartDelayedCapture(int sec)`、`CancelDelayedCapture(void)`、`DelayTick(void)`、`ToastShowCountdown(int sec)`。
- 状态：`g_delaySec`、`g_delayRemain`、`g_delayActive`、`g_delayTimerId`。

**窗口/API/内存**：无新窗口；`SetTimer/KillTimer`；<1 KB。

**影响**：必须避免与现有 Toast 的 1.5s 自动关闭 timer 冲突（timer id 分离）；倒计时期间不允许再次启动截图。

**测试**：新增 `TestDelayedCapture`（1 秒延迟 + 消息泵）：断言只触发一次、取消路径不截图、Toast 在抓屏前已销毁、GDI 计数回基线；`TestDelayedCaptureDuplicate` 连续触发只保留一个 timer。

### 5.2 屏幕取色器

**修改**
- `WinMain`：注册 `QS_Picker` 类。
- `ShowTrayMenu` / `MsgProc WM_COMMAND`：新增“屏幕取色”菜单项与 ID。
- `LoadSettings`：`PickerZoom`（4/8/16）。

**新增**
- `PickerStart/PickerStop`、`PickerProc`、`PickerSample(POINT, COLORREF*)`、`PickerDraw(HDC)`、`PickerCopyText`、`ColorToHex(COLORREF, WCHAR*)`。
- 状态：`g_pickerHwnd`、`g_pickerColor`、`g_pickerZoom`、`g_pickerTimer`。
- 窗口：新增 `QS_Picker`（topmost + toolwindow，不抢焦点）。

**API**：`GetDC(NULL)`/`GetPixel`、`StretchBlt`、`SetTimer`、`OpenClipboard/SetClipboardData(CF_UNICODETEXT)`。

**内存**：约 60 KB（放大镜 DIB）。

**影响**：仅在取色器开启时轮询；不触碰截图/标注状态；Esc/右键退出。

**测试**：`ColorToHex` 纯函数用例；`PickerSampleFromDib`（注入测试 DIB，不读真实屏幕）；放大镜尺寸/边界；剪贴板文本 roundtrip；`PickerStart/Stop` 100 次 GDI 不增长。

### 5.3 钉图增强

**修改**
- `PinData`（约 L2595）：新增 `scale`、`alpha`、`locked`、`clickThrough`、`zoomBmp/zoomW/zoomH`、`next`。
- `PinProc`（L2659）：`WM_MOUSEWHEEL` 缩放；`WM_LBUTTONDOWN` 受 `locked` 约束；右键菜单增加“透明度/锁定/点击穿透/缩放复位/关闭全部”。
- `CreatePinWindow`（L2770）：创建后注册到 `g_pinList`，设置 `WS_EX_LAYERED` 与初始 alpha。
- `WinMain` 退出：`PinDestroyAll()` 放在 `OverlayReleaseAll` 之后、`GdiDeferReleaseAll` 之前。

**新增**
- `PinRegister/PinUnregister`、`PinDestroyAll`、`PinApplyAlpha`、`PinSetClickThrough`、`PinZoomBy`、`PinToggleLock`、`PinRebuildZoomBitmap`、`PinClampToVirtualScreen`。
- 状态：`g_pinList`、`g_pinCount`。

**API**：`SetLayeredWindowAttributes`、`SetWindowLongPtr`（`WS_EX_TRANSPARENT`）、`StretchBlt` + `SetStretchBltMode(HALFTONE)`。

**内存**：不缩放时 0 增量；每图缩放缓存最坏 4K ≈ 33 MB，需限制 25%-400% 并及时释放旧缓存。

**影响**：点击穿透后用户无法右键，必须提供托盘“关闭全部钉图”；退出顺序与 GDI 托管必须保持一致。

**测试**：`TestPinZoomMath`（尺寸/边界/夹取）；`TestPinListLifecycle`（创建 3 个离屏钉图→注册→全部销毁→GDI 回基线、重复销毁幂等）；`TestPinStyleToggle`（alpha 夹取、`WS_EX_TRANSPARENT` 置位/清除）。

### 5.4 截图历史

**修改**
- `OverlayFinish`（L2837）：保存成功后 `HistoryAdd(full, w, h)`；复制但未保存时可选择“历史副本”策略（建议 V1 只记录已保存文件）。
- `ShowTrayMenu` / `MsgProc`：新增“截图历史”与“打开历史目录”。
- `WinMain`：注册 `QS_History` 类。
- `LoadSettings`：`HistoryKeep`（0=关闭，默认 100）。

**新增**
- `HistoryInit/Load/Save`（原子写）、`HistoryAdd`、`HistoryRemove`、`HistoryClear`、`HistoryTrim`、`HistoryMakeThumb`、`HistoryWindowOpen`、`HistoryProc`、`HistoryRefresh`、`HistoryCopySelected`、`HistorySaveSelected`。
- 状态：`HISTORY_ITEM g_hist[100]`（`WCHAR path[MAX_PATH]`、`thumb[MAX_PATH]`、`FILETIME`、`w/h`）、`g_histCount`、`g_histDir[MAX_PATH]`。

**窗口**：新增 `QS_History`（列表 + 底部按钮；或 V1-lite 仅托盘子菜单最近 10 条）。

**API**：`GdipSaveImageToFile`（缩略图）、`CreateDirectoryW`、`MoveFileExW`（原子索引）、`DeleteFileW`、`ShellExecuteW`。

**内存/磁盘**：索引 ≈30 KB；缩略图 2-4 MB/100 张；列表按需加载。

**影响**：文件删除必须限定在历史目录内；索引损坏要能重建/跳过；保存失败不能写入历史。

**测试**：`TestHistoryRoundtrip`（临时目录：添加→保存→重新加载→删除→裁剪到 N）；`TestHistoryCorruptIndex`（写入坏行仍能加载其余条目）；`TestHistoryMissingFile`（文件被外部删除时跳过并清理）；`TestHistoryThumb`（GDI 计数回基线）。

### 5.5 开发者模式

**修改**
- `Annot` / `AN_*` 枚举 / `DrawAnnotations`：新增 `AN_STAMP`（Bug 编号 + 时间戳），独立绘制函数，复用 GDI 托管。
- `OverlayFinish` / `BuildUniqueShotPath`：按模板命名（非法字符替换、长度校验）。
- `ShowTrayMenu` / `LoadSettings`：`DevMode`、`DevNameTemplate`、`DevBugPrefix`。
- `CopyDibToClipboard` 之外的文本复制：新增 `CopyTextToClipboard`（CF_UNICODETEXT）用于问题描述模板。

**新增**
- `DevStampDraw`、`DevBuildFileName`、`DevCopyTemplate`、`DevSetBugId`、`DevPromptDialog`（可选小对话框）。
- 状态：`g_devMode`、`g_bugId[64]`、`g_devNote[512]`、`g_nameTemplate[128]`。

**窗口**：可选一个简单输入对话框；不新增主窗口。

**API**：`GetLocalTime`、剪贴板文本。

**影响**：水印必须进入导出/复制但不应破坏纯截图；模板命名不能产生非法文件名。

**测试**：`TestDevFileName`（空 Bug 号、非法字符、超长截断）；`TestDevStampPixels`（水印区域非背景色、GDI 回基线）；遮挡复用现有马赛克用例。

## 6. 预计内存与体积变化

| 项目 | 代码体积 | 运行时内存 |
|---|---|---|
| 当前 | 152,576 字节 | 截图峰值 24.9 MB（1080p）/ 95 MB（4K） |
| 延迟截图 | +1-2 KB | <1 KB |
| 取色器 | +3-5 KB | ≈60 KB（仅开启时） |
| 钉图增强 | +4-6 KB | 0（未缩放）；每图最多 +33 MB（4K 缩放缓存，可限制） |
| 截图历史 | +15-25 KB | 索引 30 KB；缩略图磁盘 2-4 MB/100 张；UI 缓存可选 1-2 MB |
| 开发者模式 | +5-8 KB | <10 KB |
| **V1 合计（延迟+取色+钉图）** | **约 +8-13 KB（≈165-170 KB）** | 常驻增量 <100 KB，峰值不变 |

## 7. 回归测试方案

1. **入口保持**：`--stress-test` 断言数只增不减；新增 `--delay-test`、`--picker-test`、`--pin-test`、`--history-test`，并改为精确参数解析（避免 `wcsstr` 误判）。
2. **资源不变量**：每个新功能用例结束时断言 `g_gdiHeldCount/g_gdiHeldTracked` 回基线、`GdiCount` 不增长；新增位图/缩放缓存必须走 `GdiTrackAdd`/`GdiDiscardBitmap`。
3. **消息级测试**：延迟截图用 `SetTimer` + 消息泵；钉图用离屏窗口与 `SendMessage`；历史用临时目录；取色器用注入 DIB 替代真实屏幕。
4. **故障注入**：新增位图删除失败（已有）、缩放位图创建失败、历史索引写入失败、剪贴板占用；不允许用日志代替断言。
5. **手工矩阵**：单屏/双屏/混合 DPI（100%/150%/200%）、点击穿透后从托盘恢复、10 个钉图同时存在、100 条历史、超长路径、长时间常驻空闲 CPU。
6. **性能基线**：空闲 CPU 0%、常驻内存不因历史/钉图线性增长；截图峰值不超过现有三缓冲。

## 8. 分阶段实施计划

| 阶段 | 内容 | 出口条件 |
|---|---|---|
| Phase 0 | 测试基础设施：精确参数解析、消息泵 helper、临时目录 helper、GDI 基线 helper | 现有 183 项全绿，新增 helper 有自检 |
| Phase 1（V1） | 延迟截图 + 取色器 + 钉图增强（透明度/缩放/锁定/点击穿透/关闭全部） | 新增用例全绿；退出 `held/batch/tracked=0`；手工矩阵通过 |
| Phase 1.1 | 历史 Lite：托盘最近 10 条 + 打开/删除/另存，无缩略图窗口 | 索引原子写、清理、损坏容忍测试通过 |
| Phase 2 | 完整历史窗口 + 缩略图 + 100 条上限 | 历史 UI 与文件操作测试通过 |
| Phase 3 | 开发者模式（水印/命名/模板/遮挡指引） | 命名与像素测试通过 |
| Phase 4（可选） | 纯机械拆分多文件 | 拆分前后测试结果逐项一致 |

## 9. 推荐 V1 功能组合

**V1 = 延迟截图 + 屏幕取色器 + 钉图增强（透明度/缩放/锁定/点击穿透/关闭全部）。**

理由：
- 三者都不引入持久化数据与文件生命周期，风险最低，且都能复用现有窗口/消息/GDI 托管模型。
- 延迟截图与取色器直接补齐“截图工具”的高频缺口；钉图增强把已有能力变成可日常使用的多图参考。
- 历史涉及磁盘索引、缩略图与隐私，开发者模式涉及命名模板与输入 UI，均适合在 V1 稳定后单独立项，避免一次引入过多新状态。

## 10. 结论

- 五个功能在纯 C / Win32 / GDI+ 约束下均可行，无需第三方依赖。
- 现有架构的主要扩展点清晰：`MsgProc` 菜单/热键、`OverlayProc` 会话、`PinProc` 窗口、`GdiTrack*` 所有权、`RunStabilityTest` 自检。
- 真正需要谨慎的是**新增资源的所有权与退出顺序**（尤其是缩放位图、历史缩略图、取色器放大镜），必须沿用现有托管与断言体系。
- 推荐先交付 V1 三项，再按 Phase 1.1 → 2 → 3 推进历史与开发者模式。
