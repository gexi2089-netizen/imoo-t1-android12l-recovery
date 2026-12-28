# 2026-12-27～28：Android 12L 恢复与日常优化实录

> 延续 [首次移植记录](../README.md)。本次针对已经刷入 PHH AOSP 12.1 v416 的小天才 T1 实机，完成时间为北京时间 2026-12-28 凌晨。并非 Android 14 移植，也不是新的刷机包。以下优化未重新刷写任何系统分区。

## 1. 黑屏、局部显示与桌面闪烁

**现象：** 开机时短暂显示时间或桌面，随后黑屏、闪烁，看似反复重启；ADB 仍能连接。

**诊断依据：** Android 12L，sys.boot_completed=1；物理分辨率 1600×2176，密度 320 dpi，60Hz，无分辨率覆盖。设备处于 Awake，用户 0 RUNNING_UNLOCKED，CE 存储可访问，设备与用户初始化均完成。SystemUI / Keyguard 启动日志出现 NullPointerException，堆栈涉及 RunningTasks.getTasks、Task.getAdjacentTaskFragment() 与 PhoneStateMonitor；窗口焦点为空，HOME/Settings 启动命令返回成功但未正常绘制。采样时内核 uptime 很长，persist 仍挂载，SystemUI 进程反复变化，未发现 system_server_crash 的 DropBox 记录。这些证据指向用户空间及窗口任务状态异常，不能据此判定屏幕硬件损坏或认定 GPU 驱动为根因。

只读排查（已有 ADB 授权；仅连接目标设备，多设备时添加 -s <目标序列号>）：

~~~sh
adb devices -l
adb shell getprop ro.build.version.release
adb shell getprop sys.boot_completed
adb shell cat /proc/uptime
adb shell wm size
adb shell wm density
adb shell dumpsys display
adb shell dumpsys power
adb shell dumpsys window
adb shell am get-started-user-state 0
adb shell getprop sys.user.0.ce_available
adb shell settings get global device_provisioned
adb shell settings --user 0 get secure user_setup_complete
adb shell pidof com.android.systemui
adb logcat -b crash -d -t 30
adb shell dumpsys dropbox --print system_server_crash
~~~

**本机恢复顺序：** 核实 Launcher3 组件存在后重新指定 HOME，结束卡住的 Settings 进程并启动 HOME，随后一次正常完整重启。重启前保存正在编辑的内容。以下组件仅适用于本次已核实的 ROM：

~~~sh
adb shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
adb shell cmd package set-home-activity --user 0 com.android.launcher3/.uioverrides.QuickstepLauncher
adb shell am force-stop --user 0 com.android.settings
adb shell am start -S --user 0 -a android.intent.action.MAIN -c android.intent.category.HOME -n com.android.launcher3/.uioverrides.QuickstepLauncher
adb reboot
~~~

**结果：** 重启后 ADB 恢复、sys.boot_completed=1、SystemUI 运行，用户实测屏幕恢复正常，后续桌面调整期间 SystemUI PID 保持稳定。这是一次实机有效的恢复过程，不等于底层框架缺陷已永久修补。复发时重新采集崩溃日志，不盲目刷机。本次未修改 SELinux、boot、vendor、vbmeta、super 或 system 分区。

## 2. 底部任务栏与 APP 内容重叠

应用底部操作与系统任务栏重合，长按任务栏无效。设置 → 系统 → 手势 → 系统导航，切换为**手势导航**（本机读取 navigation_mode=2），用户确认问题解决。保留原分辨率和密度。

~~~sh
adb shell settings get secure navigation_mode
adb shell wm size
adb shell wm density
~~~

## 3. 类 iPad 风格的非侵入式桌面

- 安装开源 [Lawnchair 15 Beta 3](https://github.com/LawnchairLauncher/lawnchair/releases/tag/v15.0.0-beta3.0)，原 Launcher3 保留。
- iOS 风格圆角图标形状与原创 Midnight Glass Icons 资源图标包（13 款系统/应用图标映射，不含可执行代码、不申请权限），第三方应用保留可识别品牌图标。
- 原创深蓝渐变玻璃风壁纸、深色界面，关闭主屏幕搜索栏与资讯一览，不授予额外通知读取权限。
- 启用旧图标适配，关闭强调色染色（实测染色会使部分自定义图标显示空白方块）。
- 最终关闭 Dock，主屏幕设置为 **6 列 × 5 行**，应用直接摆放在同一屏；保留上滑应用抽屉，开启自动添加新装应用。
- 实机确认共 24 个图标，包括18个已安装的常用第三方应用：微信、QQ、哔哩哔哩、抖音、爱奇艺、腾讯视频、优酷、韩小圈、红果短剧、酷狗音乐、汽水音乐、QQ音乐、VLC、Chrome、Edge、Fennec、F-Droid、搜狗输入法。另有设置、日历、图库、文件、相机、时钟六个系统应用。启动器和图标包自身不必放置在主屏。这是布局验收，不代表逐应用功能测试。

上述精确版本 Lawnchair APK 当时核对的 SHA-256：

~~~text
D4200D0985169FD79BA1BD225D653F2A2FE7B50AA07CB0D05CA64C7623F86059
~~~

回退方式：系统默认应用选择原 Launcher3，或确认组件存在后：

~~~sh
adb shell cmd package set-home-activity --user 0 com.android.launcher3/.uioverrides.QuickstepLauncher
adb shell input keyevent 3
~~~

本次图标与壁纸是原创个人视觉主题，不是 Apple 系统资源；不分发 Apple 素材、第三方 APK 或个人签名密钥。

## 4. 系统声音优化

原创 T1 Refined Theme 音效包包含通知、铃声、闹钟、UI 音效及配套壁纸。通过共享存储 Notifications、Ringtones、Alarms 等目录复制资源，由 MediaStore 识别，无需 remount 或写入系统分区。已备份原声音设置。

| 类型 | 已设置的默认资源 |
|---|---|
| 通知音 | T1_Quiet_Glass.ogg |
| 铃声 | T1_Luminous.ogg |
| 闹钟 | T1_First_Light.ogg |

三项默认设置 URI 已读回核实，未逐一实听；应用独立通知音可能需要在应用内选取。锁屏、解锁、触摸、充电、低电量等底层 UI 声音原在 /product/media/audio/ui/，本次**没有替换**这些系统文件，警示音保持原样。不要为美化强行 remount、获取 root 或关闭 AVB/SELinux。

## 5. 验收与尚未完成事项

| 项目 | 实机记录 |
|---|---|
| 屏幕黑屏/闪烁 | 完整重启后用户确认恢复 |
| 系统启动 | Android 12L，boot_completed=1 |
| 底部遮挡 | 手势导航，用户确认解决 |
| 桌面 | Launcher3 可回退；Lawnchair 6×5、24个图标、无 Dock/主屏搜索框 |
| 主题音效 | 三类默认声音设置已读回；底层 UI 音效未替换 |
| Wi-Fi | 验收时状态栏 Wi-Fi 正常；完整网络验证见首次移植记录，本次未重新测试全部应用联网 |
| 存储 | 部分影音应用占用统计异常，未完成逐应用缓存/离线内容/真实文件占用核对 |
| Android 14 | 未刷入、未验证 |

后续维护当前可用 Android 12L，出现新故障先收集证据。清理影音软件时只处理可重建缓存，保护草稿、账户、聊天记录及下载内容。历史 GSI 安全补丁旧，不建议用作支付、网银或高敏感业务终端。公开记录不包含设备序列号、账号密钥、私人截图及原厂固件。
