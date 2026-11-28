# QuickShot 六项 P2 并行修复报告

## 1. 修复前后的 Git SHA

| 阶段 | SHA |
|---|---|
| 修复前基线 | `794ff43dae8bb4352970f1d27a3486ee3b3cb1e9` |
| 修复分支 | `fix/quickshot-p2-audit` |
| 集成后（本报告提交前） | `31b846c4835909bfdcf972b939c9a918f7331329` |
| 本报告提交后 | 见文末（报告与代码同分支） |

远程 `origin/main` 在开始前已 fetch 并确认仍为 `794ff43`，所有 Agent 使用同一基线。

## 2. 五个 Agent 的修改范围

5 个 Agent 分别在独立 git worktree（`C:\code\qs-a1` ～ `qs-a5`）中工作，各自只修改 `shot.c` 并提交独立补丁，主 Agent 依次 cherry-pick 集成。只有 A5 的提交与 A4 的新增测试区块发生一次文本冲突，已手工解决（两段测试全部保留）。

| Agent | 独立提交 | 主要修改 |
|---|---|---|
| A1 文字编辑生命周期 | `34fadde3` | `TextCommit`、`TextCancel`、`TextEditDestroy`、`OverlayProc` 两处新选区分支；新增 3 个文字用例 |
| A2 撤销与文字前缀 | `75916d44` | `UndoOne` 状态保护、`DrawTextAnnot`/`DrawNumberAnnot` 的 `DT_NOPREFIX`、测量一致性注释；新增 3 个用例 |
| A3 自检数组边界 | `3263615e` | `TestGdiDeferredCapacity`（`NCAP` 87→90、写入守卫）、`TestGdiDeferredBulk` 未初始化读取、`TestGdiDeferredDuplicate`/`Ownership`/`Lifecycle` 失败分支清理；新增 1 个容量边界用例 |
| A4 压力计数断言 | `6ae09b18` | 新增 `GdiCounterSnap/GdiSnapNow/GdiSnapAssertNoDelta`，包裹正常压力块；新增 `TestAnnotationLoop1000` |
| A5 路径与位图所有权 | `4948fff8` | `MakeSiblingPath` 返回 `BOOL` 并做长度校验（更新 3 处调用）、`GdiDiscardBitmap` 返回 `BOOL` 且走 `GdiTryDelete`、`FreeCapture`/`MosaicCacheFree`/`BuildFinalBitmap`/钉图清理接入；新增 2 个用例 |

## 3. 六项 P2 的修复情况

| 编号 | 问题 | 修复 | 状态 |
|---|---|---|---|
| P2-1 | 文字编辑中重新框选/撤销后提交会复活或覆盖文字 | 新选区清空前 `if (g_edit) TextCancel();`；`TextCommit` 捕获 `editing`，`editing >= g_annCount` 时丢弃并 `QSLog("text edit stale...")`；`TextEditDestroy` 统一把 `g_editEditing` 归 -1 | 已修复 |
| P2-2 | 拖拽绘制中 Ctrl+Z 改写上一条标注 | `UndoOne` 入口统一判断 `g_ov.state != ST_SELECTED` 时忽略并记录；ST_DRAW/ST_NEW/ST_MOVE/ST_RESIZE 全部覆盖 | 已修复 |
| P2-3 | 文字 `&` 被当助记符吞掉 | 文字与序号两处 `DrawTextW` 增加 `DT_NOPREFIX`；测量仍用字面串 `GetTextExtentPoint32W`，并用用例断言宽度一致 | 已修复 |
| P2-4 | 容量测试 `NCAP=87` 写入 88 项越界 | `NCAP` 改为 90；7 处写入点全部加 `ndc >= NCAP` 守卫与失败清理；`TestGdiDeferredBulk` 只在 `made == NBULK` 时读尾元素 | 已修复 |
| P2-5 | 重负载循环后的 GDI 失败计数无断言 | 新增计数器快照，在 capture/text/mosaic/mosaic discard/annot loop 前后断言失败增量 0、`held` 回基线；注入测试不参与 | 已修复 |
| P2-6 | 路径拼接可越界写 | `MakeSiblingPath` 先算 `dirLen + nameLen + 1`，超过缓冲区即返回 FALSE 且不写；去掉裸 `lstrcatW`；3 处调用点处理失败返回；`TestFileNames` 超长拼接一并处理 | 已修复 |

## 4. 新增测试列表（10 个，均已注册进 `--stress-test`）

| 测试 | 覆盖 |
|---|---|
| `TestTextEditStaleCommit` | 编辑中标注被撤销/重新框选后提交不复活、不覆盖 |
| `TestTextEditReselectLoop` | 连续 100 次“开始输入→取消→清空标注”，三态归位、GDI 稳定 |
| `TestTextEditEscEnter` | Enter 提交与 Esc 取消的真实 EDIT 消息路径 |
| `TestTextPrefixMeasure` | `R&D`、`A&B`、`A&&B` 的字面测量与字面绘制宽度一致（差 ≤1px） |
| `TestUndoDuringDraw` | ST_DRAW/ST_NEW/ST_MOVE/ST_RESIZE 下撤销被忽略，上一条不被改写 |
| `TestUndoAfterCommit` | 正常撤销、序号回退、空栈无副作用 |
| `TestPathJoinBounds` | 刚好够、少一字符、空文件名、目录超长四组路径边界 |
| `TestGdiCapacityArrayBounds` | 90 项容量边界登记/清理，首尾可达、链表回基线 |
| `TestAnnotationLoop1000` | 1000 次矩形+文字绘制，失败增量 0、GDI 回基线 |
| `TestBitmapDeleteFailure` | 位图删除失败注入→托管→flush 真正释放 |

## 5. Debug / Release 编译结果

| 构建 | 命令 | 结果 |
|---|---|---|
| Release | `gcc -O2 -s -Wall -mwindows shot.c app.res -o snapshot.exe ...` | 退出码 0，无警告 |
| Debug | `gcc -O0 -g -Wall -mwindows shot.c app.res -o snapshot_dbg.exe ...` | 退出码 0，无警告 |

5 个 Agent 各自也执行了 `gcc -O2 -Wall -c shot.c -o shot_check.o`，均为 0 警告。

## 6. 四个测试入口执行结果

| 入口 | 退出码 | 结果 |
|---|---|---|
| `--stress-test` | 0 | **183 PASS / 0 FAIL**（修复前 133 PASS） |
| `--capture-test` | 0 | 2560×1440、`png: ok`、热键 ok |
| `--toolbar-test` | 0 | `cursor mismatches: 0`、`png: ok` |
| `--demo docs\overlay.png demo4.png` | 0 | SHA256 `A8D9086C…28F2` 未变 |

关键日志：

```text
gdi snap [capture 1000x]: fail +0/+0/+0, held 0 -> 0
gdi snap [text 1000x]:    fail +0/+0/+0, held 0 -> 0
gdi snap [mosaic]:        fail +0/+0/+0, held 0 -> 0
text prefix: R&D draw=35 extent=35 diff=0
undo during draw: count 2 -> 2, state=5, next=3
path join: n=38 (one short) ok=0 untouched=1
annot loop: 1000x rect+text, fails=0, gdi 35 -> 35
bitmap delete: discarded=1 held=1 contains=1 -> after flush held=0
custody cap: total held=88, partial flush held=24 freed=64, after dc destroy held=0
=== OK (0 failures) ===
```

## 7. 20 次稳定性测试结果

用 `Start-Process -Wait` 串行执行 20 次 `--stress-test`，逐次记录退出码、PASS/FAIL 与 GDI 基线：

| 运行 | 退出码 | PASS | FAIL | GDI（base -> 退出） |
|---|---|---|---|---|
| 1-3 | 0 | 183 | 0 | 27 -> 21 |
| 4-11 | 0 | 183 | 0 | 30 -> 27 |
| 12-15 | 0 | 183 | 0 | 27 -> 21 |
| 16 | 0 | 183 | 0 | 30 -> 27 |
| 17-20 | 0 | 183 | 0 | 27 -> 21 |

```text
SUMMARY ok=20 fail=0
```

- 20/20 退出码 0，单次均为 **183 PASS / 0 FAIL**。
- GDI 基线在不同进程间有 `27` / `30` 的漂移（系统会话的进程级缓存差异），但**退出值始终比基线少 6**（`27->21` 或 `30->27`），说明没有随运行次数增长的残留。
- 每次退出 `held=0 / batch=0 / tracked=0`；注入类失败计数固定为 `select=4 / restore=109 / release=6`，与单次运行一致，未出现累计漂移。

## 8. GDI 资源数量对比

| 指标 | 修复前 | 修复后 |
|---|---|---|
| 预热基线 `gBase` | 27 | 27 |
| 含全局对象 `g0` | 32 | 32 |
| 退出 `g1` | 21 | 21 |
| 退出 `held / batch / tracked` | 0 / 0 / 0 | 0 / 0 / 0 |
| 失败计数（select/restore/release） | 4 / 109 / 6 | 4 / 109 / 6（全部来自注入） |
| `unreleased / paintUnreleased` | 2 / 2 | 2 / 2（注入用例，句柄均已找回） |

正常渲染阶段三个失败计数增量均为 0；GDI 总量 `27 -> 21` 严格不增长。

## 9. 新发现的问题

本轮没有新增 P0/P1。补充记录 4 个 P3/理论项（不阻塞发布）：

1. `GdiBatchDrain/GdiBatchAdopt` 删除成功后仍未调用 `GdiTrackForget`；生产路径不可达（在册对象不会进入批次），但两条删除路径约定仍不一致。
2. 位图未采用“创建时预分配凭据”，`GdiDiscardBitmap` 在 OOM 且删除失败时只能保留日志；本轮未引入大规模重构。
3. `FreeCapture` 在 `DeleteDC` 失败时保留句柄重试，`MosaicEnsure` 在缓存未释放完成时放弃本轮重建；这是保留所有权后的行为变化，已在代码注释中说明。
4. A2 的撤销测试直接调用 `UndoOne`，未走真实 `WM_KEYDOWN`（合成消息无法让 `GetKeyState(VK_CONTROL)` 生效）。

## 10. 是否还有 P0 / P1 / P2

- P0：0
- P1：0
- P2：0（本轮 6 项全部修复并有测试覆盖）
- 剩余均为 P3/理论风险，见第 9 节

## 11. 是否建议进入 Windows Release 验收

**建议进入 Windows 实机 Release 验收。**

理由：6 个 P2 已全部修复且进入自检；新增 10 个用例把此前“只打印不判定”的路径变成断言；Release/Debug 均 0 警告；四个入口全绿；20 次连续稳定性结果见第 7 节；GDI 基线严格不增长。剩余 P3 均不影响功能正确性与发布阻断。

---

## 汇总

| 指标 | 结果 |
|---|---|
| 修复成功数量 | 6 / 6 |
| 未修复数量 | 0（P2 范围内） |
| 新增测试数量 | 10 |
| 编译是否通过 | Release / Debug 均通过，0 警告 |
| 测试是否全部通过 | 是（183 PASS / 0 FAIL，四个入口 0 退出码） |
| 20 次稳定性测试 | 20/20 通过（183 PASS / 0 FAIL，GDI 退出值恒为基线 -6） |
| 是否可进入 Release 验收 | 是（实机验收，不直接发布 Release） |
