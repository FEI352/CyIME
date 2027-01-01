# 物理键盘候选窗 — 现状与接手（fork，2026-12-31）

> 状态：**用户已说效果符合需求，task-93 / task-97 暂缓**（2026-12-31 02:2x）。
> 本文记录已解决 / 未解决 / 复现验证手段，供下次从这里接着查。

## 已验证的结论（用户真机截图 + HWKBD 日志）

- **注释「隐藏」时右侧空白：已解决**（1.16.17）。
  `HardwareKeyboardCandidateBar` 的 `textWidth` 现在先看 `candidateCommentsVisible(maxWidth, fontScale, fontSize, commentMode)`，
  注释不画就不算注释宽度。用户确认：注释隐藏时条子约 595dp，三个候选（事实上 / 是是是 / 三十岁）全排得下。
- **注释「显示」时仍不正常**（未解决，暂缓）：
  条子约 855dp，但只排得下两个候选 `1 事实上 shi shi shang` / `2 是是是 shi shi shi`，第三个「三十岁」被挤出去，
  `>` / `v` 顶在 865 / 917。
- **自动检测认不出小米 Pad 5 Pro 的磁吸键盘**（已知，靠开关绕过）：
  `dumpsys input` 里有 `Device 48: Xiaomi Pad Keyboard`（Sources 0x2103、KeyboardType 2、Descriptor 2f1deeac…），
  但 App 的 `InputManager.inputDeviceIds` 列表里**没有它**（1.16.19 的 `HWKBD` 逐设备日志证实：只有 -1, 0, 2..10 那批内建设备）。
  → 已有开关：设置 → 物理键盘 →「强制硬件键盘模式」（prefs `hardware_keyboard_force_connected`），
  打开即 compact（悬浮工具栏 + 候选窗），不再依赖自动检测。

## 待回答的两个问题（带注释时）

1. 带注释时，第三个候选是被**宽度**挤掉（strip 的 `candidateWindow` 放不下完整候选），还是被**分页逻辑**（`step`）分掉？
2. `naturalW` 在带注释时是否仍 > 上限（640dp，被 `coerceIn(…, maxCardWidth)` 截断）？

需要的数据（`HWKBD` tag，`bar width:` 那一行）：

```
bar width: maxWidth=…dp safeHostW=… maxCardW=640.0 n=… shown=… textW=…px buttons=… naturalW=…dp contentW=…dp constraintsMax=2560px commentsShown=…
```

判读：

- 若 `n=5` 且 `naturalW=640`（被 clamp）→「按 5 个量、strip 只画得下 2 个」坐实 → 修法：让测量只算实际能排进去的数量 / 让 strip 可用宽度参与 naturalWidth（**不是去掉 clamp**）。
- 若 `n=2`（或 3）且 `naturalW` 正好 855dp → 是 textWidth 量大了。
- 若 `n=5/640 → n=2 → …` 交替 → 是 `reportShown` 自愈回路的瞬态（不是 bug）：
  `contentWidth >= maxCardWidth` 时 `reportFit` → `keyRouter.reportHardwareShown(words, visible.size)` →
  `hardwareWindowStep` 下一帧按可见数重新分组窗口（`HardwareCandidateNavigation.reportShown / step`）。
  若长期是 n=5/640 → 说明这条回路没生效，要查 `reportShown` 的 words 匹配条件、`visible` 是否为空。

> 注意：`>` 箭头不能证明候选多于两个：`onNext` 是 `moveHardwareCandidate(1)`，显示条件
> `hasNextPage || highlightIndex < candidates.lastIndex`，两个候选时 `0 < 1` 也成立。

## 复现 / 验证

1. 装 1.16.19（GitHub Release，Latest，5 个资产，sha256 与本地一致；arm64 `f2ac2b28cd22ae680d5917306195efd4080d19bc415ac15582e95a3046d51e7a`）：
   https://github.com/FEI352/CyIME/releases/tag/v1.16.19
   - `adb uninstall com.cyletix.cyime`（每次 CI 的 debug keystore 不同 → 必须先卸）
   - `adb install CyIME-1.16.19-debug-arm64-v8a.apk` → 6 秒 MIUI「USB 安装提示」里点「继续安装」
   - `adb shell ime enable com.cyletix.cyime/com.kingzcheung.xime.service.XimeInputMethodService` +
     `adb shell ime set …`
   - 卸载前可 `adb exec-out run-as com.cyletix.cyime cat shared_prefs/kime_settings.xml > …` 备份，装完写回
     （`adb push … /data/local/tmp/…` → `cat … | run-as com.cyletix.cyime sh -c 'cat > shared_prefs/kime_settings.xml'`）。
2. 打开 设置 → 物理键盘 →「强制硬件键盘模式」（或 prefs `hardware_keyboard_force_connected=true`）。
3. 抓日志：`adb logcat -c && adb logcat -s HWKBD`；打 `sss`、切注释 显示/隐藏 各一遍。
4. 其他日志行（1.16.19 新增，逐层宽度）：
   `candidateCardBox=…` / `contentColumn=…` / `candidateRow=…` / `candidateRowBox=…` /
   `hardwareRow=…` / `strip=…` / `card measured=…` / `onConfigureWindow … lp=` / `decorView after layout=…`
   （逐层比：candidateCardBox 应 = contentW×2.25px，contentColumn 比它小 12dp 左右，再往内逐级变小；
   哪一层突然等于 2560 或不缩，就是撑满的那层。）

## 监视器（已停，勿再挂）

- HK 上曾挂 `/tmp/watch_hwkbd.sh`（pid 2403291，setsid）：每 15s ssh dragonfly →
  `adb logcat -d | grep HWKBD | tail -30`，见 `bar width` 就存
  `/root/hwkbd-barwidth-capture.txt`（tail -30）和 `/root/hwkbd-full-capture.txt`（tail -200）。
- **已 kill；这一轮没抓到东西：两个 capture 文件不存在**（用户打字时设备已离线）。
  重启时直接从设备 logcat 重取（缓冲区还在设备上）：`adb logcat -d | grep HWKBD`。
- 设备经常掉线（adb USB 反复断），轮询时要容忍 `device not found`。

## 2027-01-02 更新（1.16.20 / 1.16.21 之后）

### 允许逗号句号上屏（task-109，1.16.20）
- 设置 → 物理键盘 → **候选窗口** → 「允许逗号句号上屏」，文案：
  「按逗号或句号时先上屏高亮候选，再输入标点。关闭后只输入标点。」默认开启。
- prefs：`hardware_keyboard_commit_comma_period`（布尔，true 默认）。
- 行为（`ImeKeyRouter.commitHardwareCommaPeriod`）：`hasNoModifiers()` 的 `,`/`.` 进来时先看开关；开着就用
  `physicalCandidateDecision(HardwareCandidateKey.SPACE, ...)`（带 hardwareNavigation 当前高亮）取 `Confirm`，
  先 `selectCandidateAsync(windowStart + index)` 上屏高亮候选，再把标点（`keyboardLiteral(key, hardware = true)`，
  中文全角「，」「。」/ 英文半角）接到 1.16.20 的 `PendingCandidateCommit.trailingLiteral` 上或走
  `commitCompositionAndLiteral`。没在组词（没有 Confirm）时直接 `commitPreparedText(literal)` 出标点。
- Shift+, / Shift+. 仍然是翻页（`< >`）。
- 实现提交 `76a09c49e` → v1.16.20（Release v1.16.20，GitHub Actions 52826386566），后来 1.16.21 又加了平板竖屏分体键盘。
- 现在 GitHub Release Latest = v1.16.21（`b31120e24`）。

### 上一节里「注释显示时 ~855dp 只排得下 2 个」的后续
- 1.16.20 同时改了候选窗按可用宽度算候选组（候选数 + 注释宽度不够时 `visiblePrefix` 上报，少排的留在后续窗口；
  `bar width` 日志新增 `visiblePrefix`、`rawNaturalW`）。README 里记的已知问题：注释设「自动」时平板候选项可能仍留白，
  改成「显示」或「隐藏」即可。注释「隐藏」路径之前已验证正常。

## 相关提交 / 版本

- 1.16.16 `4d66b0a40`：组词宽度改成天然宽（去掉 heldWidth 只长不缩）；上屏后联想恢复 1-5 序号 + 数字可选。
- 1.16.17 `4407c5e1d`：注释隐藏时不预留注释宽度（**注释隐藏那条已解决**）。
- 1.16.18 `265327004`：HWKBD 键盘检测日志 + 强制硬件键盘模式 + `bar width` 日志。
- 1.16.19 `3cff8e8ec`：候选栏各层宽度日志（candidateCardBox / contentColumn / … / decorView）。
- 1.16.20 `76a09c49e`：允许逗号句号上屏（设置项 + `commitHardwareCommaPeriod`）+ 候选按可用宽度分组/排版裁切上报；
  磁吸键盘识别证据（Q 键 + 打字事件）也在这版改。
- 1.16.21 `b31120e24`：允许平板竖屏分体键盘。
- GitHub Release Latest = v1.16.21；1.16.19 是诊断版的 Release。
