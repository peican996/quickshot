# QuickShot 最终代码审查报告

## 1. 审查基线与提交 SHA

| 项目 | 值 |
|---|---|
| 仓库 | https://github.com/peican996/quickshot |
| 本地路径 | `C:\code\quickshot` |
| 审查基线 | `b3bcd2bdda8d3ee00f7373efa719385ef3b6e72e` |
| 远程 HEAD | `b3bcd2bdda8d3ee00f7373efa719385ef3b6e72e`（`git fetch` 后确认无变化） |
| 代码文件 | `shot.c`（5734 行） |
| 审查方式 | 5 个只读 Agent 并行审查 + 1 个独立复核 Agent，全部基于真实源码 |
| 审查日期 | 2026-11-29 |
| 代码改动 | 无（本轮只审查，不修改、不提交） |

## 2. 六个 Agent 的分工与审查范围

| Agent | 范围 | 主要检查对象 |
|---|---|---|
| Agent 1 | GDI 所有权与释放机制 | `GdiTrackAdd/Find/Forget`、`GdiHeldTake`、`GdiRelease*`、`GdiPaintRelease/Discard`、`GdiBatch*`、`GdiFlushDeferred`、`GdiDeferReleaseAll` |
| Agent 2 | GDI 对象创建与 Bitmap/DC 生命周期 | `CreatePen/Brush/Font`、`CreateDIBSection/DC`、`GdiDiscardBitmap`、`FreeCapture`、`MosaicCacheFree`、`BuildFinalBitmap`、`PinProc`、`OvAllocBuffers` |
| Agent 3 | 截图、标注与绘制正确性 | `CaptureVirtualScreen`、`Draw*`、`TextAnnotRect`、`DrawMosaicAnnot`、`RenderOverlayToDib`、`CopyDibToClipboard` |
| Agent 4 | 窗口消息、输入状态与资源并发 | `OverlayProc`、`PinProc`、`ToastProc`、`EditProc`、`TextStart/Commit/Cancel`、热键、`OverlayReleaseAll`、`WinMain` |
| Agent 5 | 测试体系与工程质量 | 全部 `Test*`、`RunStabilityTest`、`WarmUpAll`、注入开关、断言、入口解析 |
| Agent 6 | 独立交叉复核 | 逐条重新定位 30 条原始发现，判断真伪、去重、调整等级 |

## 3. 总体审查结论

- **P0 = 0，P1 = 0**。GDI 临时对象的所有权闭环成立：创建时预分配凭据、删除失败直接转托管、释放阶段不再分配；`GdiFlushDeferred` 不会碰 `held=FALSE` 的在用对象；退出顺序正确。
- 去重后确认 **27 个问题**：P2 = 6，P3 = 21。其中 6 个 P2 集中在**文字编辑状态收口、拖拽中撤销、文字 `&` 渲染、自检数组越界、回归断言缺口、路径拼接越界**。
- 自检“133 PASS”**不足以**单独证明资源生命周期完全正确：位图删除失败、凭据预分配 OOM、`DeleteDC` 失败三条分支没有注入；重负载循环后的失败计数没有断言。
- 结论：**暂不建议直接进入 Release 验收**。先修 6 个 P2（均为小改动），再补 3 类注入测试，可进入 Windows 实机验收；无需继续扩大 GDI 防御性代码。

## 4. P0 / P1 问题

无。

复核 Agent 曾把“文字编辑中重新框选”列为 P1，最终降为 P2：该问题会造成标注内容错误/文字“复活”，但无崩溃、无外部数据损坏，且可用 Esc/取消挽回。

## 5. P2 问题（6 个）

### P2-1 文字编辑会话未随标注数组变化收口

- 位置：`shot.c` L3044-L3058（新选区）、L2371-L2394（`TextCommit`）、工具条撤销分支 L3078
- 触发：文字工具输入中（未回车）→ 点选区外重新框选，或点工具条“撤销”→ 再按回车/点 ✓。
- 影响：`g_annCount` 已清零/删除，但 `g_edit` 与 `g_editEditing` 未复位；提交时走 `else` 分支，用旧坐标 `g_editX/g_editY` **重建已删除的文字**，或按旧下标覆盖无关标注。
- 证据：

```c
g_annCount  = 0;               /* 重新框选，清掉旧标注 */   // 前后无 TextCancel/TextCommit
...
} else if (buf[0] && g_annCount < MAX_ANNOT) {              // 旧坐标重建
    a->x = g_editX;  a->y = g_editY;
```

- 修复：两处 `g_annCount = 0` 之前调用 `TextCancel()`；`TextCommit` 在 `editing` 越界时直接丢弃本次编辑。

### P2-2 拖拽绘制过程中 Ctrl+Z 会改写上一条标注

- 位置：L3179-L3181（快捷键）、L2883（`WM_MOUSEMOVE` 取 `g_ann[g_annCount-1]`）、L3093-L3104（`WM_LBUTTONUP`）
- 触发：按住左键绘制中 → 按 Ctrl+Z → 继续移动 → 松开。
- 影响：撤销删掉当前标注后，后续 mousemove 把**上一条已完成标注**当成当前对象改写（画笔续点、矩形改框），松手还可能把上一条丢弃。
- 证据：

```c
if ((GetKeyState(VK_CONTROL) & 0x8000) && wp == 'Z') { UndoOne(); return 0; }  // 无 state 保护
Annot *a = &g_ann[g_annCount - 1];                                            // 仅判 count>0
```

- 修复：`UndoOne` 在 `g_ov.state != ST_SELECTED`（或存在 mouse capture）时直接返回。

### P2-3 文字绘制缺少 `DT_NOPREFIX`

- 位置：L1349（`DrawTextAnnot`）、L1323（`DrawNumberAnnot`）、L2427（`TextAnnotRect` 测量）
- 触发：标注内容包含 `&`。
- 影响：`&` 被当作助记符前缀吞掉（`R&D` 画成 `RD`），导出图与用户输入不符；测量仍按含 `&` 的原串计宽，命中框偏大。
- 证据：

```c
DrawTextW(hdc, a->text, -1, &r, DT_LEFT | DT_TOP | DT_NOCLIP | DT_SINGLELINE);
```

- 修复：两处 `DrawTextW` 增加 `DT_NOPREFIX`。

### P2-4 容量测试数组越界写（自检 UB）

- 位置：`TestGdiDeferredCapacity` L5038-L5040 及写入点 L5050/L5110/L5148/L5179/L5206
- 触发：正常执行 `--stress-test`。
- 影响：`NCAP = 76+1+8+2 = 87`，实际写入 `76+1+8+1+1+1 = 88` 项，`dcs[87]/pens[87]` 越界；两数组相邻，会踩坏 `pens[0]`，属未定义行为。
- 证据：

```c
enum { NPRIOR = 76, NEXTRA = 8, NCAP = NPRIOR + 1 + NEXTRA + 2 };   // 87
static HDC  dcs[NCAP];
static HPEN pens[NCAP];                                             // 写入 88 项
```

- 修复：`NCAP` 改为 `+3`，并在每次写入前加 `if (ndc >= NCAP) break;` 守卫；`TestGdiDeferredBulk` 的 `pens[NBULK-1]` 读取前先判 `made == NBULK`。

### P2-5 重负载循环后的 GDI 失败计数没有断言

- 位置：`RunStabilityTest` L5490-L5500（断言位于 `TestCaptureLoop` 之前）
- 触发：1000 次抓屏、1000 次文本、300 次马赛克、1000+1000 次笔/字体循环中真实出现 `GdiSelect/GdiRestore/GdiRelease` 失败。
- 影响：这些失败只在末尾 printf，不参与 PASS/FAIL；“零失败”结论只覆盖预热阶段。
- 修复：在首次注入测试（`TestGdiLifecycle`）之前，对三个计数器做快照并断言增量全为 0；末尾再用快照断言。

### P2-6 路径拼接可越界写

- 位置：`MakeSiblingPath` L231-L239；自检 `TestFileNames` L4428、L4458
- 触发：exe 安装路径或 `%TEMP%` 路径接近 `MAX_PATH`。
- 影响：`lstrcpynW(out, exe, n)` 之后 `lstrcatW` 继续追加，`out[MAX_PATH]` 越界；`wsprintfW(missing, L"%s\\no_such_sub_dir", dir)` 同样可能越界。
- 证据：

```c
lstrcpynW(out, exe, n);
lstrcatW(out, outName);
```

- 修复：拼接前用 `lstrlenW` 校验总长，不足则失败返回；`missing` 扩为 `MAX_PATH * 2`。

## 6. P3 问题（21 个）

| # | 位置 | 问题 | 影响 |
|---|---|---|---|
| 1 | `GdiBatchDrain/Adopt` L508-L543 | 删除成功未调用 `GdiTrackForget` | 批次路径与 `GdiRelease` 约定不一致；当前不可达，潜在节点残留 |
| 2 | `Draw*` 的 `GdiTrackAdd` 失败分支（9 处） | 直接 `DeleteObject` 忽略结果并返回 `GdiRelFreed` | OOM 且删除失败时句柄丢失；实际删除基本必成功 |
| 3 | `GdiFlushDeferred` L561-L574 / `GdiRelease` L704 | `gone` 分支与直接删除成功不计 `g_gdiHeldDone` | 退出 `freed` 统计偏小，仅影响诊断 |
| 4 | `GdiRelease` L690-L699 | stock 顶出只判断返回值有效，未校验 `r == obj` | 日志可能张冠李戴，无功能影响 |
| 5 | `OverlayGdiInit/TestOverlayEnsureGdi` L1634-L1655 | 创建结果不检查；部分失败后重进会覆盖旧句柄 | 极端情况下泄漏全局笔刷/画笔 |
| 6 | `FreeCapture` L1000-L1020 | `DeleteDC/DeleteObject` 返回值全忽略并置 NULL | 失败即永久丢失、无重试/无计数；实际私有 DC 后位图必可删 |
| 7 | `GdiDiscardBitmap` L468-L476 | 不走 `GdiTryDelete`、无预分配凭据、返回 `void` | 位图删除失败无法注入/无法感知，OOM 时只剩日志 |
| 8 | `PinProc WM_DESTROY` / `CreatePinWindow` / `OverlayFinish` / `BuildFinalBitmap` | 多处裸 `DeleteObject` 丢返回值 | 与 #6/#7 合并为“销毁出口未统一” |
| 9 | `OverlayDraw` L2272-L2281 | `haveBr==FALSE` 时仍 `GdiRestore(NULL)` | 虚增 `g_gdiRestoreFailures`，污染自检计数 |
| 10 | `DrawMosaicAnnot` L1269-L1286 | 马赛克 `rc` 未钳在选区内 | 跨选区边界的马赛克块取到变暗像素，边界偏暗 |
| 11 | 新选区 L3045-L3057 | `g_annCount=0` 但 `g_numberNext` 未复位 | 同一会话重开选区后序号从旧值继续 |
| 12 | 多处绘制/测量 API | `BitBlt/GetTextExtentPoint32` 等返回值未检查 | 失败静默，马赛克缺失或命中框退化为 0 |
| 13 | `OverlayDraw` L2264-L2267 | `SaveDC` 失败时 `RestoreDC` 无效 | 裁剪区可能残留在复用的后备 DC 上 |
| 14 | 工具条按下 L2934-L2939 | 不 `SetCapture` | up 被别家窗口吃掉时 `g_pressBtn`/捕获状态卡死 |
| 15 | `StartCapture` L3212-L3220 | 抓屏前不销毁提示气泡 | 1.5s 内再次截图会把自家气泡冻结进图 |
| 16 | `ShowTrayMenu` L3341-L3345 | 热键未生效时菜单仍打勾 | 与托盘“快捷键未生效”提示矛盾 |
| 17 | 自检 | 位图删除失败/`GdiTrackAdd` OOM/`DeleteDC` 失败无注入 | 三条失败分支永远不被测试 |
| 18 | `TestTextAnnotSelectFailure` | 提前失败时断言空转 PASS；注入是否被消费未校验 | 测试有效性不足 |
| 19 | `TestClipboardBusy` 等 | `[SKIP]` 不计失败；`calloc` 未判空导致断言恒真 | 覆盖静默缩水 |
| 20 | 循环断言 | `g1 <= g0 + 2/+4` 容差 | 可能掩盖每次 1~2 个的持续泄漏 |
| 21 | 自检入口 L5570-L5573 | `wcsstr` 子串匹配 | 路径含 `--demo` 等会误进自检并跳过单实例锁 |

## 7. 已经修复且通过复核的问题

以下问题在前几轮已修复，本轮复核确认闭环：

1. 固定三级数组容量耗尽（64+8+4）→ 动态托管链表 + 创建时预分配凭据（`GdiTrackAdd`），释放阶段不再分配。
2. `GdiReleaseInPaint` `void` 掩盖失败 → 返回 `GdiReleaseStatus`，绘制函数逐层上报。
3. `TextAnnotRect` `void` 无法交接 → 返回状态并写入调用方批次。
4. 批次满/OOM 丢弃句柄 → 在册对象 `GdiHeldTake` 必定复用节点，生产路径不再产生 `Unreleased`。
5. 自检退出漏删 4 个全局字体、终局 `g1 <= g0` 有 12 个对象松弛 → `FreeGlobalFonts()` + 无松弛基线（实测 `27 -> 21`）。
6. 容量测试失败分支漏 DC → 已补 `ndc++`。
7. 位图删除失败静默 → `GdiDiscardBitmap` 转交托管（仍缺注入与预分配，见 P3 #7）。

## 8. 尚未闭环的资源所有权路径

| 路径 | 状态 | 说明 |
|---|---|---|
| 位图（`hbmCap/hbmDim/hbmBack`、马赛克、钉图、导出） | 半闭环 | 删除失败只走 `GdiDiscardBitmap`，未预分配凭据、无法注入、OOM 时只剩日志 |
| `FreeCapture` 的三组 DC/位图 | 未闭环 | 返回值全忽略、指针立即置 NULL，失败即永久丢失 |
| 未在册句柄（仅测试/遗留调用） | 依赖批次 | 持续 OOM 时批次满仍会丢弃并计数 |
| `OverlayGdiInit` 的 12 个全局对象 | 未闭环 | 创建失败不检查，重复初始化会覆盖旧句柄 |

结论：**生产路径的标注临时对象已闭环**；位图/DC 销毁路径靠系统语义背书，尚缺统一托管与注入验证。

## 9. 自检体系的可信度分析

**可信的部分：**
- 故障注入统一走 `GdiTryDelete`，Select/Restore/Delete/节点分配四类失败可注入。
- 容量测试验证了具体句柄可达（`GdiHeldContains`），不是只看计数。
- 终局断言已收紧为 `held/batch/tracked == 0` 与无松弛 GDI 基线。
- `TestSurface`、`WarmUpAll`、马赛克缓存的 teardown 基本对称。

**不足：**
- 位图删除失败、`GdiTrackAdd` OOM、`DeleteDC` 失败无注入。
- 重负载循环后的失败计数无断言。
- 多处 `[SKIP]` 不计失败，PASS 数随环境浮动。
- 容量测试自身存在数组越界（P2-4），说明测试内存安全尚未验证。
- 部分断言在 API 提前失败时仍会通过（空转 PASS）。

因此“133 PASS”能证明常规路径稳定，**不能单独证明异常路径闭环**。

## 10. 建议新增的测试

1. 位图删除失败：让 `GdiDiscardBitmap` 接入 `g_gdiDeleteFailInject`，断言 `GdiHeldContains(hbm)` 为真、DC 销毁后回基线。
2. 凭据预分配 OOM：新增 `g_gdiTrackFailInject`，断言 `DrawRectAnnot/TextAnnotRect` 返回 `GdiRelFreed`、`g_gdiTrackAllocFailures+1`、GDI 不增长。
3. 每个 `Test*` 结束断言 `g_gdiHeldTracked/g_gdiHeldCount` 回到入测基线，把 teardown 变成逐测试契约。
4. `TestGdiDeferredBulk/Duplicate` flush 后用 `GetObjectW(...) == 0` 验证真实句柄失效，补充计数值断言。
5. 入口解析改用 `CommandLineToArgvW` 精确匹配，并测试“路径含 `--demo` 不进入自检、单实例锁生效”。

## 11. 修复优先级与推荐执行顺序

| 顺序 | 任务 | 对应问题 | 说明 |
|---|---|---|---|
| 1 | 修 `TestGdiDeferredCapacity` 越界 + bulk 未初始化读取 | P2-4 | 自检 UB，改动 2 行，必须先修 |
| 2 | 文字编辑收口（新选区/撤销前 `TextCancel`） | P2-1 | 用户可见的数据错误 |
| 3 | 拖拽中禁用撤销 | P2-2 | 用户可见的数据错乱 |
| 4 | `DT_NOPREFIX` | P2-3 | 用户可见的内容错误 |
| 5 | 路径拼接长度校验 | P2-6 | 内存安全，环境相关 |
| 6 | 重负载循环失败计数断言（快照） | P2-5 | 回归保护 |
| 7 | 位图统一 `GdiTryDelete` + 预分配凭据 + 注入测试 | P3 #6/#7/#17 | 补全所有权闭环 |
| 8 | `FreeCapture` 保留失败句柄并计数 | P3 #6 | 契约一致性 |
| 9 | 其余 P3（日志/计数/托盘/提示气泡/消息捕获） | P3 #1-#5、#8-#16、#18-#21 | 可分批，不阻塞发布 |

原则：**先修 6 个 P2 与其测试，再评估是否继续 P3**；不要为理论风险继续扩大防御代码。

## 12. 是否达到 Windows Release 验收条件

**当前结论：暂不满足，但差距很小。**

- 满足：无 P0/P1；正常截图、标注、导出、热键、消息生命周期均通过；GDI 总量不增长；退出时托管结构为空。
- 不满足：6 个 P2 中 3 个是用户可见问题（文字状态、拖拽撤销、`&` 渲染），1 个是自检 UB，1 个是内存越界写，1 个是回归保护缺口；位图/DC 销毁路径缺少注入验证。
- 建议：完成第 11 节第 1-6 项后，进入 Windows 实机 Release 验收（多显示器、100%/150% DPI、长时间常驻、快速连续截图）；第 7-9 项可作为发布后补强。

---

## 汇总

| 指标 | 数量 |
|---|---|
| 确认 Bug | **27** |
| P0 | **0** |
| P1 | **0** |
| P2 | **6** |
| P3 | **21** |
| 待验证风险 | **0** |
| 排除（证据不足） | 1（句柄复用误删） |
| 非缺陷（设计冗余） | 1（批次在产线为死代码） |
| 是否建议继续修改 | **是**，先修 6 个 P2 |
| 是否可以进入 Release 验收 | **修完 P2 后可以**；当前不建议直接发布 |
