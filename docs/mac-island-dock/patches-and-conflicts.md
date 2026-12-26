# Mac Island & Dock 自定义补丁与上游冲突指南

- **分支**：`my-custom`（跟踪 `origin/my-custom`，当前已 Rebase 至上游 `7a8bab6`，包含 `mac-island-dock` **v3.5.0** `50c6b8a`）
- **目标环境**：Windows 11 26H2（多屏、不同 DPI）、Windhawk `1.7.3`、透明任务栏 + 顶部灵动岛模式
- **统计基线**：截至虚拟桌面切换后复用图标的位移修复，共 **22 笔活跃补丁**（17 笔源码补丁 + 5 笔 CI 工作流，不计纯文档提交和已退役补丁），核心源码改动仅在 `mods/mac-island-dock.wh.cpp` 一处，保持薄补丁层以便自动 Rebase。

---

## 一、活跃自定义补丁台账

### 1. 顶部灵动岛与托盘交互（2 笔）

| Commit | 改动函数 / 行号区间 | 解决的问题与核心逻辑 |
| :--- | :--- | :--- |
| `61a7408` | `Island::AnimationFrame` (`L150454-L150456`) | CPU/内存使用率数字动画遵循 `AnimationSeconds`，关闭动画时不再空转 0.8s 定时器，降低空闲能耗。 |
| `0deb8a5` | `Island::WatchTrayAppWindows` (`L155812-L155819`)、`Island::ClickTrayIcon` (`L156908-L156936`) | 右键（`WM_RBUTTONDOWN` / `WM_RBUTTONUP`）托盘图标时同样挂载弹窗监听，并复用上游 v3.4.1 的 `TrayListPanel::CellOnScreen` 从展开托盘面板取锚点，修复微信右键“退出微信”自绘小窗跑到屏幕底部。 |

### 2. Win11 26H2 稳定性与多屏任务栏渲染（8 笔）

| Commit | 改动函数 / 行号区间 | 解决的问题与核心逻辑 |
| :--- | :--- | :--- |
| `bf17f6f` | `ApplyStyleUnscoped` (`L9593-L9596`) | 原生未修改 Windows 任务栏模式（`TaskbarMode::Windows`）跳过 `SetupDockBehavior`。 |
| `a6e5ea2` | `CSecondaryTray_InitModelAndHost_Hook` (`L9918-L9922`)、`TaskbarSubclassProc` (`L12597-L12609`) | 监听 `WM_POWERBROADCAST` 睡眠恢复并在副屏初始化后安排 500ms 延迟重绘，修复睡眠唤醒后副屏透明任务栏样式丢失退回原生样式。 |
| `c525640` | `DockIcon::templateReady` (`L5620`)、`FindDockButtons` / `SetupDockIconTemplate` / `RescanDockIcons` (`L7351-L7455`)、`CheckDockItems` (`L9206-L9234`) | 改为浅层骨架遍历发现嵌套在 `TaskbarItemHost`/`ContentPresenter` 中的按钮（跳过系统托盘与背景），并在按钮模板实际展开后再执行 `Icon`/隐藏原生高亮（适配 v3.4.1 `FindAllUnder` 与 `g_dock.*`）/`WatchRunningState`。 |
| `edd1ae5` | `DockIcon` (`L5605-L5611`)、`RescanDockIcons` (`L7433-L7443`)、`MakeDockIconMatrix`/`ApplyDockIconVisualTransform` (`L7675-L7738`)、`OnRenderingUnsafe` (`L7848-L7852`, `L8166-L8215`)、`RestoreDockIcon` (`L9185-L9191`) | 放弃通过 XAML `UIElement.RenderTransform` 间接驱动图标缩放/位移/弹跳（Win11 26H2 下部分 `Taskbar.TaskListButton` 子树不再经由 `HWWalk` 推送 `RenderTransform`，导致外层和内层 `IconPanel` 均会冻结），改为直接驱动外层按钮的 Composition `Visual.TransformMatrix`（Windows 原生 `DCompPropertyChangedListener` 自动同步命中测试与 `TransformToVisual`；不写 `UIElement.RenderTransform` 避免 XAML 回写覆盖，保留外层 `Clip` 避免 QQ 裁切，静止零侵入、离屏回收和卸载自动归零）。 |
| `fix(taskbar): reset slide state for recycled buttons` | `DockIcon::ResetSlide` (`L5670`)、`OnRenderingUnsafe` (`L7837-L7865`, `L8119-L8137`) | 按钮离屏、不可见、零宽、脱离父节点或换用其他应用 ID 时，清除旧中心位置、横移量和速度，避免单个图标从原槽位滑入。暂时读不到 ID 时保留上次有效 ID，同一应用正常重排仍有动画。 |
| `79d5f4f` | `OnRenderingUnsafe` (`L7826`)、`CheckDockItems` (`L9270`)、`RescanDockIcons` (`L7445`) | 只放大鼠标所在屏幕的图标，其他屏幕平滑缩回。按当前任务栏的按钮集合标记归属，跳过已移出或转到其他 XAML 根节点的按钮。保留存活按钮的事件监听，切回虚拟桌面时复用。 |
| `fix(taskbar): keep native app icons during animation and unload` | `OnRenderingUnsafe` (`L8181`)、`RestoreDockIcon` (`L9253`) | 主图标由 Windows 管理。渲染时不调用 `UseBigIcon`，按钮离开任务栏和卸载时不回写主图标。保留按钮缩放、弹跳、横移、跨屏隔离与独立角标处理。原生图片放大后可能略显模糊。 |
| `fix(taskbar): resync recycled app icons after layout` | `OnIconSlot` / `WatchIconSlots` / `ResyncReusedIcon` / `MeasureDockExtras` (`L7095-L7194`)、`OnRenderingUnsafe` (`L8012-L8015`、`L8288-L8302`) | 修复切换虚拟桌面后未固定应用图标偶尔空白、按钮仍可点击的问题。监听 WinUI 2 列表的回收与重新绑定事件，按钮返回可见布局后，核对所属任务栏和应用，再重置一次主图纵向位移。R2 试用期间暂未复现。正式版移除了候选版专用的图标事件记录与读取接口。 |

### 3. 自动隐藏、多屏遮挡与消息闪烁（7 笔）

| Commit | 改动函数 / 行号区间 | 解决的问题与核心逻辑 |
| :--- | :--- | :--- |
| `5a79b4b` | `TaskbarSubclassProc` (`L12593-L12596`)、`ExplorerModSettingsChanged` (`L160870`) | `UpdateAutoHide` 与 `TraySettings` 更新后及时刷新自动隐藏状态与 Dock 空间。 |
| `f64a5b7` | `CoversMonitor` (`L11422-L11430`) | 排除最大化自绘无边框窗口被误判为全屏，修复副屏最大化 ChatGPT App 挡住任务栏呼出。 |
| `68ce88e` | `kWindowEventRanges` (`L11234-L11235`)、`TaskbarWayEventProc` (`L13013-L13022`) | 对 `TaskbarWay` 检测增加尾随防抖，并监听窗口移动结束、最小化与桌面切换事件。 |
| `91d5288` | `g_hideDelayWnd` / `SetTimer_Hook` (`L11128-L11156`)、`ScheduleTaskbarHide` (`L11164-L11167`)、`TaskbarSubclassProc` (`L12779-L12781`)、`TaskbandSubclassProc` (`L12955-L12963`) | 保护 `hideDelay` 延迟隐藏定时器不被更短的 `TaskbarWay`/`Taskband` 调度覆盖。 |
| `79d7a64` | `OnDockPressed` (`L6611-L6617`)、`CheckTaskbarWay` (`L11328-L11334`) | 在 `CheckTaskbarWay` 中补齐剩余 `hideDelay`；将 `keepOpenOnLaunch` 限定为左键点击（保留上游 `StartBounce` 调用）。 |
| `e9f499b` | `AnyDockIconAsksAttention` (`L10854-L10864`) | 扩展上游 v3.4.1 的 `AnyDockIconAsksAttention()`，跨主副屏（`g_dock.icons` + `g_otherDocks`）检查图标闪烁状态，调用点零侵入。 |
| `750dfdd` | `CTaskListWnd_PermitAutoHide_Hook` (`L13339-L13361`) | 在闪烁放行逻辑中排除桌面（`Progman`/`WorkerW`）和文件资源管理器（`CabinetWClass`），修复 QQ 闪烁时鼠标移到副屏桌面导致主屏任务栏无法隐藏。 |

### 4. CI 自动化与预编译链路（5 笔）

| Commit | 文件 | 说明 |
| :--- | :--- | :--- |
| `2393256` | `.github/workflows/sync-upstream.yml` | 每周一 00:00 UTC 自动快进 `origin/main`，仅当上游修改了 `mods/mac-island-dock.wh.cpp` 时自动 rebase `my-custom` 并推回（使用 `SYNC_TOKEN` PAT，自动触发构建）。 |
| `b641529` / `c0815c8` / `0e945c6` / `cbce2f5` | `.github/workflows/build-release.yml` | 使用 Windhawk `1.7.3` 官方工具链在 `windows-latest` 并行编译 `x64`（`explorer.exe` 任务栏）+ `x86`（`windhawk.exe` 灵动岛）DLL，纯 PowerShell 校验 PE32/PE32+ 导入表，发布到固定 Release `mac-island-dock-fork-latest`。 |

---

## 二、已合入上游 / 已退役补丁归档

本节记录已被上游覆盖或由后续补丁替代的改动。前五项在同步上游 **v3.4.1**（`1dac2e4`, PR #8218）时移除。

| 原 Commit | 原功能说明 | 退役原因与备忘 |
| :--- | :--- | :--- |
| `7e2b8dd` | `PauseRepeaterAnimations` 不再将 `TaskbarFrameRepeater.Animator` 置空 | 上游 v3.4.1 已正式修复 **#8087**，彻底移除 `RepeaterAnimatorProperty` 与置空逻辑。 |
| `d3f291d` | `OnRunningStateChanged` 中 `MakeDots` 限定在 `dotIndicator && IsDock()` | 上游 v3.4.1 已合入完全一致的守卫并同步修复 `UpdateDots`。 |
| `4b83638` | `TrayListPanel::IconScreenRect` 发布展开托盘单元格坐标 | 上游 v3.4.1（**#8103**）已原生实现 `TrayListPanel::CellOnScreen` 并在 `PublishTrayPlaces`/`ClickTrayIcon` 发布；`0deb8a5` 已切换复用 `CellOnScreen`。 |
| `156593c` | `OnTrayAppWindow` 过滤 `WS_MINIMIZEBOX \| WS_MAXIMIZEBOX \| WS_THICKFRAME` 主窗口 | 上游 v3.4.1（**#8103**）已过滤 `WS_MINIMIZEBOX \| WS_MAXIMIZEBOX`，覆盖 QQ 等常规主窗口且不误伤可调大小托盘浮窗；若日后遇到无最小化/最大化按钮却被误吸的可缩放小窗，可再在上游掩码补 1 行 `WS_THICKFRAME`。 |
| `c27da42` | `RenderTransform`/`Clip` 被覆盖重挂与同数按钮替换（早期版本） | 演进中间态已退役；全部能力已完整保留在 `c525640`（嵌套发现与替换检测）与 `9c74ebb`（`CompositeTransform` + `Clip` 恢复 + 脱钩自愈）。 |
| `6d693de` | 高清图标查找、原生图回退与通用占位图（参考 [上游 #8797](https://github.com/ramensoftware/windhawk-mods/issues/8797)） | ALAS 和 MuMu 模拟器窗口持续显示通用图标，禁用 Mod 后变空白，重启资源管理器后原生图标恢复。后续提交撤销该补丁的源码改动，保留 Git 历史。 |
| `536ed20` | R1 在回收池内清理位移，复用后只纠正约 +50 DIP 的偏移（参考 [上游 #8702](https://github.com/ramensoftware/windhawk-mods/issues/8702)） | 实机仍然丢图。两帧之间可能完成回收和复用，静态位移也未必反映实际显示位置。R2 改为重新布局后处理，不再依赖测得特定偏移值。 |

---

## 三、上游 Rebase 冲突热点与处置指南

执行 `git rebase upstream/main`（或 `sync-upstream.yml` 报冲突需本地手动解决）时，按风险从高到低重点关注以下 **5 个热点区域**：

### 🔴 高冲突风险区

1. **任务栏图标发现与渲染变换链**（`DockIcon` / `FindDockButtons` / `SetupDockIconTemplate` / `RescanDockIcons` / `ApplyDockIconVisualTransform` / `OnRenderingUnsafe` / `RestoreDockIcon` / `CheckDockItems`，`L5605-L5625`、`L7351-L7450`、`L7675-L7738`、`L7848-L8215`、`L9185-L9247`）
   - **关联提交**：`c525640` → `edd1ae5` → `603e374` → `79d5f4f` → `a2f1907` → `fix(taskbar): resync recycled app icons after layout`（基于上游 `g_dock.*` 与 `FindAllUnder`）。
   - **为什么易冲突**：上游高频迭代 Dock 动画、图标排版和 `TaskbarFrameRepeater` 扫描逻辑；另外 `OnRenderingUnsafe` 上下文变化频繁（如 v3.4.1 的 `item.iconBottom`/`item.reach`）。
   - **处置建议**：
     - 如果上游仍使用 XAML `UIElement.RenderTransform`（`TransformGroup` / `CompositeTransform`）且仍只用 `count != g_dock.itemCount` 判断重扫：以我们的 `c525640` + `edd1ae5` 语义为准保留（浅层遍历 `FindDockButtons` + `templateReady` + 直接驱动外层按钮 Composition `Visual.TransformMatrix` + 离屏/卸载归零 + 外层 `Clip` 补挂）；
     - 切勿恢复在外层设置 `UIElement.RenderTransform`（会重新触发 `HWWalk` 推送失效导致单图标冻结），也切勿将变换下沉到内层 `Grid#IconPanel`（已实测既会同样冻结又会导致 QQ 被外层裁剪硬切）；
     - 保留屏幕坐标下的显示器判断和每块任务栏各自的按钮归属检查。上下排列时，隐藏窗口可能跨入邻屏，应使用 `TaskbarMonitor`。换屏后检查原屏图标能否正常缩回，以及同数量按钮替换后是否仍独立响应；
     - 保留按钮离开布局和直接换应用两条横移重置路径。渲染循环读取的应用 ID 仍用于横移重置和 `UseBigOverlay`；
     - 保留上游高清取图函数以减少同步冲突，但不要恢复 `UseBigIcon` 调用或在 `RestoreDockIcon` 中改写主图的 `Image.Source`。重放历史若遇到冲突，注意 `6d693de` 的修复已退役；
     - 每块任务栏分别订阅 WinUI 2 `ItemsRepeater.ElementClearing` 和 `ElementPrepared`，在样式重建及卸载时解除订阅。回调只更新复用标记。保留[回收池位置](https://github.com/microsoft/microsoft-ui-xaml/blob/main/controls/dev/Repeater/ItemsRepeater.cpp#L195-L203)、按钮重新挂接和应用 ID 更换的识别逻辑；
     - 按钮重新排入可见区域至少 0.5 秒后，在原有 `MeasureDockExtras` 中处理一次。核实任务栏、应用与图片仍有效后，用 1 ms 定值动画将当前 `Image#Icon` 的 `Translation.Y` 归零，即使静态读数已经为零。该操作可能打断恰好重叠的原生位移动画，勿扩展到每帧或所有图标；
     - 实机回归时将任务栏设为只显示当前桌面的窗口，关闭一个未固定应用，在另一虚拟桌面正常使用几分钟再切回，检查主副屏的未固定应用在点击前就能显示图标，同时检查新开应用入场、最小化还原和悬停缩放；
     - 在“始终合并”下打开 ALAS 和 MuMu 模拟器窗口，检查悬停、跨屏、切换虚拟桌面、最小化还原及禁用 Mod 后的原生图标，确认没有空白、串图或通用图标，且角标和动画正常；
     - 合并 `OnRenderingUnsafe` 时留意保留上游对 `item.*` 或周边计算的新改动，并确保不再引入已移除的旧全局名或 `FindAllByName`。

2. **自动隐藏与消息闪烁逻辑**（`AnyDockIconAsksAttention` / `SetTimer_Hook` / `ScheduleTaskbarHide` / `CheckTaskbarWay` / `CoversMonitor` / `TaskbarSubclassProc` / `TaskbandSubclassProc` / `CTaskListWnd_PermitAutoHide_Hook`，`L10854-L13361`）
   - **关联提交**：`5a79b4b`、`f64a5b7`、`68ce88e`、`91d5288`、`79d7a64`、`e9f499b`、`750dfdd`。
   - **为什么易冲突**：自动隐藏与防误隐藏是上游 issue 最密集的区域，作者可能调整 `CheckTaskbarWay`、`CoversMonitor` 或 `PermitAutoHide`。
   - **处置建议**：
     - 逐笔检查上游是否已实现相同修复：
       - 若上游已修复“最大化自绘窗口不被当成全屏” → 可 drop `f64a5b7`；
       - 若上游在 `AnyDockIconAsksAttention()` 中已遍历 `g_otherDocks` → 可 drop `e9f499b`；若 `PermitAutoHide` 已排除桌面/资源管理器 → 可 drop `750dfdd`；
       - 若上游改写了 `hideDelay` 定时器机制 → 先对比上游是否仍会被 `TaskbarWay`/`Taskband` 覆盖，再决定保留或微调 `91d5288`、`79d7a64`。

### 🟡 中冲突风险区

3. **睡眠唤醒与副屏延迟重绘**（`CSecondaryTray_InitModelAndHost_Hook` `L9918-L9922`、`TaskbarSubclassProc` `L12597-L12609`）
   - **关联提交**：`a6e5ea2`（依赖 `5a79b4b` 对 `colorsChanged` 的改动）。
   - **处置建议**：若上游在 `TaskbarSubclassProc` 新增了其他 `WM_*` 触发 `kDisplayRestyleTimerId` 的条件，合并保留双方的条件（尤其是 `WM_POWERBROADCAST` 恢复监听和 500ms/1000ms 延迟）。

4. **右键托盘弹窗监听**（`WatchTrayAppWindows` `L155812-L155819`、`ClickTrayIcon` `L156908-L156936`）
   - **关联提交**：`0deb8a5`。
   - **处置建议**：改动高度独立，重点关注两点：
     1. `WatchTrayAppWindows` 依赖上游的 `m_trayListPanel.CellOnScreen(icon.key, &panelRect)`（若上游改名或改签名，需同步适配，避免“无文本冲突但编译失败”）；
     2. `ClickTrayIcon` 的 `WM_RBUTTONDOWN` / `WM_RBUTTONUP` 分支是否仍触发 `WatchTrayAppWindows(*icon)`（若上游原生加入右键监听，可直接 drop）。

### 🟢 低冲突风险区

5. **模式守卫、空闲动画与 CI 工作流**（`bf17f6f`、`61a7408`、`.github/workflows/sync-upstream.yml`、`.github/workflows/build-release.yml`）
   - 源码补丁每笔仅 1~4 行，上下文单一；若上游已采用相同写法直接 drop。
   - 两个 CI 工作流为私有新增文件，理论上永不冲突；仅需在升级大版本时确认上游未修改源码头部 `@id` / `@name` / `@compilerOptions` 格式。

---

## 四、CI 与本机更新运维备忘

- **分支与 CI 触发架构**：
  - 两个私有工作流（`.github/workflows/sync-upstream.yml` 与 `.github/workflows/build-release.yml`）**仅存在于 `my-custom` 分支**，不放入 `main`，确保 `origin/main` 始终保持为 `upstream/main` 的纯净 fast-forward 镜像；
  - GitHub Actions 的 `on: schedule` 定时任务**只读取仓库默认分支**的 workflow，因此 GitHub 仓库的 `default_branch` 已设为 **`my-custom`**（切勿改回 `main`，否则每周一自动同步将停止触发）；
  - 由于两个 workflow 提交会随 `my-custom` 一起 rebase 回放，`SYNC_TOKEN` PAT 必须同时保持 `Contents` 与 `Workflows` 读写权限。
- **本地工作区配置**：
  - 使用 sparse-checkout（`.git/info/sparse-checkout` 检出 `mods/mac-island-dock.wh.cpp`、2 个 workflow 文件以及 `docs/`）；
  - 本 `docs/` 目录仅随 `my-custom` 分支提交备份（`build-release.yml` 限定了 `paths`，改文档不会触发云端重编译）。
- **Windows 本机更新脚本**：`%USERPROFILE%\Scripts\update-mac-island-dock.ps1`
  - 以管理员 PowerShell 运行，自动拉取 `mac-island-dock-fork-latest` 的 `x64`（`Engine\Mods\64\`）和 `x86`（`Engine\Mods\32\`）双架构 DLL 及源码，通过 `Disabled=1 → 等待 -tool-mod 退出 → 原子替换 → Disabled=0` 完成秒级热更新，保留注册表 `Settings` 下全部个性化设置。
- **Windhawk 升级提醒**：
  - 当前云端编译版本锁定在 `.github/workflows/build-release.yml` 中的 `WINDHAWK_VERSION: '1.7.3'`；
  - 以后本机升级 Windhawk 时，更新脚本开头会发出黄色警告，届时同步修改 `WINDHAWK_VERSION` 即可（若升级到 Windhawk 2.0，需额外确认 `windhawk.exe` 是否仍为 32 位 / `windhawk-mod.exe` 架构与官方 `compilerUtils` 参数变化）。
- **新增修复与提交推送规范**：
  - **改前先对齐远端**：每周一 `sync-upstream.yml` 可能在远端自动 rebase 并 force-push `origin/my-custom`；动手前先执行 `git fetch origin my-custom`（本地无未推改动时用 `git reset --hard origin/my-custom` 对齐，避免直接 `git pull` 产生 merge 提交）；
  - **严格限定分支**：只在 `my-custom` 分支提交与推送，绝不向 `main` 提交或推送，避免破坏 `origin/main` 的上游纯净镜像；
  - **原子提交与清理**：一个独立修复对应一笔原子 commit（Conventional Commits），便于日后上游合入同款修复时精确 `drop`；临时 `[DIAG]` 诊断提交验证后必须移除；
  - **不改源码头部元信息**：不要手动改动 `mods/mac-island-dock.wh.cpp` 顶部的 `@id` / `@name` / `@version`（由 `build-release.yml` 编译时自动改写为 `local@mac-island-dock-fork` 并拼接短 SHA）；
  - **推送与构建触发**：常规新增提交直接 `git push origin my-custom`（仅在 rebase/改写历史时用 `--force-with-lease`）；改动涉及 `mods/mac-island-dock.wh.cpp` 或 `build-release.yml` 时自动触发双架构编译与 Release 更新（约 2~3 分钟），仅改 `docs/` 不触发编译。
- **日常维护习惯**：
  - 每次手动新增、修改、drop 补丁或手动解完冲突后，同步更新本文件对应条目（每周一自动 rebase 导致的短 SHA/行号漂移无需逐次追改，按函数名与逻辑检索即可；公开仓库注意路径与用户名脱敏）；
  - 若某次上游同步发生冲突，建议先在本地执行 `git fetch upstream main && git log --oneline origin/main..upstream/main -- mods/mac-island-dock.wh.cpp` 和针对上述 5 个热点区域的 `git diff` 核对，再执行 `git rebase -i upstream/main`；
  - 本地手动完成 rebase 后，使用 `git push --force-with-lease origin my-custom` 推送，自动触发云端编译与 Release 更新。
