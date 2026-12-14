# 待办 / 想法（未排期）

真想做的时候再来这里挑，不做就不占 memory。条目按「值不值得」排，不是按时间。

---

## 计时上灵动岛（超级岛）— 等官方开渠道

**状态**：blocked（外部）· 调研日期 2026-11-03 · 结论：非 root 不可行，等官方

### 想做的事

番茄钟 / 正计时进行中时，把剩余时间显示在 HyperOS 的灵动岛（超级岛）上。

### 为什么现在做不了（实测，REDMI Turbo 5 Max · HyperOS 4.0.3.0.XPLCNXM · Android 17 / SDK 37）

岛只有一个数据源：小米私有的**焦点通知**（通知 extras 的 `miui.focus.param` JSON）。三段链路实测：

| 环节 | 结果 |
|---|---|
| `NotificationManagerService` 认不认这条通知 | 认：`focusType=PARAMS` |
| SystemUI `FocusPlugin` 解析 / inflate | 认：`onInflateFinish`，内容已经渲染出来了 |
| `AuthManager` 鉴权 | **挂**：`onAuthFailed` → `removeIslandDataByKey`，岛的内容被撤掉 |

鉴权实现（反汇编 `MIUISystemUIPlugin.apk` 得到）：`miui.systemui.notification.auth.AuthManager.auth(context, 包名, notificationKey, callback)` bind 到小米服务框架 `com.xiaomi.xmsf` 的 `com.xiaomi.xms.auth.IAuthService`，请求体是 `package_name` / `scope` / `notification_key`，回 `result_code`。代码里带 `NO_NETWORK_CODE`、`"Sync auth time > "` —— 这是**联网**问小米"这个包能不能发焦点通知"，名单在小米云（`settings secure focus_notifs` / `updatable_focus_notifs`，后者从云端下发）。

同时试过、全部无效：

- `settings put secure focus_notifs <pkg>` —— 仍在 `onAuthFailed`
- AOSP 官方 Live Updates（`Notification.ProgressStyle` + 请求 promoted）—— 能构造能发出，但这 ROM 没落地：`canPostPromotedNotifications()` 恒 false，`dumpsys notification` 里没有 promoted 记账，App 通知设置页也没有"实时动态"开关
- appops 强开 `POST_PROMOTED_NOTIFICATIONS` —— 被系统重置回 default

### 什么时候回来做（任一命中就动手）

1. **HyperOS 把 AOSP 的 Live Updates 打通** —— 最可能的入口。HyperOS 4 里已经有 `android.permission.POST_PROMOTED_NOTIFICATIONS`（中文文案"显示实时动态"）和 API 37 的 `Notification.MetricStyle` / `Metric.TimeDifference.forTimer`，只是没接线。打通那天不需要跟任何人谈。
2. 小米开放平台出现「焦点通知 / 超级岛」的第三方接入文档或 SDK。
3. 决定 root 上 LSPosed（FocusRestore 这类模块 hook 掉鉴权）—— 与"零权限、离线"的产品定位冲突，仅当整个方向都变了才考虑。

### 快速自测（30 秒，不用改代码）

```bash
# 入口还在不在、ROM 有没有变化
adb shell getprop ro.miui.ui.version.name
adb shell settings get global support_dynamic_island        # 1 = 岛是开的

# 关键判定：promoted 通道通不通 -> 需要一条实现了 ProgressStyle + setRequestPromotedOngoing 的通知
# canPostPromotedNotifications() 返回 true，就是通了，可以开工
```

判定标准就一条：`NotificationManager.canPostPromotedNotifications()` 变成 `true` 且状态栏真的出现 chip = 可以开工。

### 通了以后怎么实现（备忘录）

- 计时器起来时开一个前台服务（`FOREGROUND_SERVICE_SPECIAL_USE`），通知用 `Notification.ProgressStyle`（API 36+）；
  Android 17 再补 `Notification.MetricStyle` + `Metric.TimeDifference.forTimer(endAt, FORMAT_CHRONOMETER)` —— 官方文档里就是给计时器设计的
- `setRequestPromotedOngoing(true)` + `setShortCriticalText("24:59")`（≤7 字符，只有 chip 态显示）
- 暂停/结束时改成 `TimeDifference.forPausedTimer(...)` 或直接撤通知
- 记得 `canPostPromotedNotifications()` 为 false 时静默降级成普通常驻通知，别引导用户去设置里瞎找
- 只在计时存在时发；计时状态本来是 in-memory 的（进程死了就没了），服务生命周期跟着它走

### 已否决的替代方案

**自绘悬浮胶囊**（`TYPE_APPLICATION_OVERLAY` 画一颗黑胶囊贴在挖孔上，HyperBridge 那类做法）。做过 demo，视觉上确实像，但两个硬伤：不是系统岛（无毛玻璃、无系统动画手势）；而且 z 层级低（111000 vs 岛的 191000），用户听歌/看视频/打电话时会被真岛完整盖住。为一个"番茄钟"要"显示在其他应用上层"权限，不值。
