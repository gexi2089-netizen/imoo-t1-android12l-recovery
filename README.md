# 小天才 T1（SM6150）移植 Android 12L：一次完整的救砖与适配记录

> **2026-12-28 更新：** [Android 12L 黑屏恢复、手势导航、桌面与音效优化实录](docs/2026-12-28-optimization.md)。记录实机验收、回退方式与未完成事项，无需重新刷机。

> 记录日期：2026-12-24。单台实机验证，不是官方固件、通刷包或一键刷机教程。改机有变砖、数据丢失及安全风险。本文只公开技术结论、校验值和可复核的检查方法，不提供原厂分区镜像、私有文件、设备身份或认证材料。

## 1. 设备和最终结果

| 项目 | 记录 |
|---|---|
| 设备 | 小天才 T1 护眼学习平板，SM6150（Snapdragon 730G），128GB |
| 原系统 | CareMe OS V1.1.8_220730 / Android 11，VNDK 30 |
| 分区 | 动态分区，super 6 GiB，system / vendor / product / system_ext；本机 slot-count=0 |
| Bootloader | 本机已解锁，不代表其他 T1 默认解锁 |
| 目标系统 | PHH AOSP 12.1 v416（Android 12L），arm64-ab-vanilla |
| 最终结果 | 正常开机，sys.boot_completed=1，简体中文，SELinux Enforcing，Wi-Fi 可扫描、连接并实际访问互联网 |

已安装并验证微信、QQ、哔哩哔哩、应用宝、F-Droid、VLC 和 Fennec。并非所有硬件功能（摄像头、蓝牙、音频、传感器、待机和长期稳定性）均已完成验收。系统为历史 userdebug GSI，安全补丁较旧，开发签名不适合作为高安全性日用系统；勿用于支付、网银或敏感账号。

## 2. 从失败到成功的时间线

1. 原系统可正常开机。USB 文件传输（MTP）能用，但 ADB 调试与直接安装第三方 APK 受系统限制。
2. 进入原厂 Recovery 及 Bootloader Fastboot；短暂识别到 Qualcomm 9008，但没有验证可用的 Firehose、读取或写入方案。保留 Recovery，未拆机。
3. Windows 安装对应签名 USB 驱动后 Fastboot 能识别设备；Bootloader Fastboot 和 Fastbootd 的 USB 枚举不同，不要写死序列号。Fastbootd 实测 is-userspace: yes、Treble 与动态分区为 true。
4. 第一次尝试 Google Android 11 GSI：gsi_gms_arm64-exp-RP1A.200720.009-6720564-c8273882.zip。仅写入 system，9/9 段传输和写入均 OKAY，但出现小天才 Logo 循环重启、Recovery 校验显示系统镜像损坏。写入成功不等于启动成功；恢复出厂设置也没有解决。
5. 换为 PHH Android 12L v416：system-squeak-arm64-ab-vanilla.img.xz。一开始同样重启，但短暂出现有授权的 ADB 调试窗口，得以读取并核验原厂关键分区，采集启动故障和 SELinux 证据。
6. 诊断 persist 挂载失败导致后续 ADSP 异常；离线修复系统策略版本映射，形成 persist-fix-v1。仅替换 system 后正常开机。
7. Wi-Fi 尚未启动。继续定位 WCNSS 服务域与可执行文件属性映射缺失，形成 wifi-fix-v2（最小权限版本）。保持 SELinux Enforcing，Wi-Fi 硬件恢复并实际联网。
8. 设置系统语言、应用商店、常用影音和聊天应用，对 DNS、HTTPS 与国内联网检测端点进行实测，最终完成可用的安卓平板。

## 3. 识别模式及只读检查

Windows 示例（先在 platform-tools 目录打开终端；命令仅查询，不改变设备）：

```powershell
.\adb.exe devices -l
.\fastboot.exe devices
.\fastboot.exe getvar product
.\fastboot.exe getvar unlocked
.\fastboot.exe getvar is-userspace
.\fastboot.exe getvar all
```

没有设备时不要执行会等待设备的写入命令。完整 getvar 输出可能含序列号，公开前应脱敏。本机 Bootloader Fastboot USB 设备 ID 为 18D1:D00D，Fastbootd 为 18D1:4EE0；在 Windows 通过匹配 VID/PID 的签名驱动恢复识别。曾查到 05C6:9008，但没有试验成功的 EDL 读写。两种 Fastboot 模式都不支持本机的 fastboot fetch（max-fetch-size 不存在），不能凭该命令声称已备份。

## 4. 备份与分区边界

在可用、已授权的 Android 12L 调试窗口，通过设备上实际的分区映射读取本机 boot、vendor、vbmeta、vbmeta_system 四份原厂镜像，并在电脑核对实际设备 SHA-256 和读取文件 SHA-256；另存当前 super 元数据（不等同原厂 super）。备份尺寸：

| 文件 | 字节 |
|---|---:|
| boot.img | 67,108,864 |
| vendor.img（逻辑分区） | 542,556,160 |
| vbmeta.img | 65,536 |
| vbmeta_system.img | 65,536 |

原厂 system 在第一次实验时已被覆盖，未取得原厂 system 完整备份，因此仍不存在完整原厂回滚包。后续不要把这四份镜像误认为整机备份。不要删除其他逻辑分区或强刷不同型号的 boot、vendor、super、xbl 等，也不要为了让镜像启动而锁回 Bootloader。不要向外分享 persist 校准、userdata 或私有原厂镜像。

## 5. 根因一：persist 挂载及 ADSP 重启（V1）

实际启动日志出现 persist 分区设备节点的 SELinux 拒绝、挂载超时，随后 ADSP 异常重启。在 Android 12L system + Android 11 vendor 的组合中，检查 versioned policy 与 30.0 mapping，确认 vendor_persist_block_device_30_0 缺少对应的平台类型。

本机经离线验证的最小语义修复：

```cil
(typeattributeset vendor_persist_block_device_30_0 (vendor_persist_block_device))
```

将 mapping 修复到 system 内相应 SELinux 策略文件，使用与实际版本兼容的 secilc 检查 system/vendor 策略组合。比较候选与原始策略的 neverallow 结果、关键权限及 untrusted_app 的拒绝结果；V1 恢复 persist 所需权限，没有引入新的 neverallow 冲突。保持 Enforcing。

需要处理 ext4 镜像和 AVB hash tree/footer 的一致性。本次使用与 PHH GSI 原镜像一致的 AOSP **公开开发测试密钥** 重新生成 hash tree/footer，保留 rollback index 和原有关键属性，未采用关闭 SELinux 或全局放开权限的办法；未生成可选 FEC。该签名仅适用于测试，绝不是厂商签名或正式安全保证。

重新写入经过哈希核验的候选 system 后，persist 成功挂载、sys.boot_completed=1、SELinux Enforcing。本机 boot/vendor/vbmeta 未因 V1/V2 而被替换。原厂 Recovery 校验对非原厂 system 的提示不能单独作为 GSI 可启动性的依据。

## 6. 根因二：WCNSS / Wi-Fi（V2）

V1 启动后 WLAN 不可用。检查 vendor 的 init、file_contexts 和策略，定位 cnss-daemon 的 WCNSS 域和 executable 标签版本桥接缺失。修复针对实际设备的 Android 11 vendor 与 Android 12L system 组合，不通过全局 permissive，也不是通用扩权脚本。

- 重建 vendor_wcnss_service 对应 service domain 与 vendor_wcnss_service_exec_30_0 的类型映射，只恢复设备所需的 vendor policy 规则。
- 最小权限版本保留需要的 NET_ADMIN，明确没有授予不必要的 DAC_OVERRIDE / DAC_READ_SEARCH；与基线对比没有增加 neverallow 冲突，未授权的普通应用仍无法执行该服务域。
- 离线 CIL 编译结果检查 init 执行、域转换、入口文件读取与固件读取权限，然后才生成 V2 system。
- 实机验证 cnss-daemon 运行在正确的 SELinux 域，regdb.bin / bdwlan.bin 加载正常，出现 wlan0、p2p0 和 wifi-aware0；Wi-Fi 可以扫描并连接 AP。测试时 SELinux 仍为 Enforcing。

国内网络对默认 Google 连接性检查不稳定。本机检测国内端点确实返回 HTTP 204 后，把系统的 HTTP 与 HTTPS captive portal 检测 URL 调整为可达的端点；未禁用联网检测、未绕过 TLS 校验。后续实际请求百度 HTTPS 为 HTTP 200，TLS 校验结果为 0，且从平板成功直接下载安装大量 APK。过程中出现过 Wi-Fi AP 重新关联失败，长期稳定性仍需观察。

## 7. 镜像溯源和校验（只公开哈希，不发布固件）

以下是此次记录中电脑上的实际镜像摘要，供区分原始与候选文件。不要从未知第三方获取同名包。原始 PHH GSI 来自 [AOSP 12.1 v416 官方发布页](https://github.com/phhusson/treble_experimentations/releases/tag/v416)。

| 镜像 | SHA-256 |
|---|---|
| PHH v416 解压得到的原始 system.img | 3394888867EB48B21D91AE2885BA1664D3B71C1CCAACC389833445BE674FB4A6 |
| persist-fix-v1/system.img | 11850FD68EA3249A4C059A1E2067980F40FCF1D44097B988AC7B56963D163951 |
| wifi-fix-v2/system.img（实际日用候选） | 13CEA7D2C2BD3856CA5786D352BEDF8FBD5082D7240102A915BD10141FC2FDD4 |

三者原始镜像尺寸均为 1,815,252,992 字节。校验哈希只说明文件一致性，不证明适用于另一台设备。本文不提供镜像或可照抄执行的自动刷机脚本；必须先验证个人设备的原厂版本、分区布局、原始镜像、权限与回滚路径，再独立构建、核验和决定写入。

## 8. 实机验收（只读）

```sh
adb shell getprop sys.boot_completed
adb shell getprop ro.build.version.release
adb shell getprop persist.sys.locale
adb shell getenforce
adb shell ip -4 addr show wlan0
adb shell dumpsys connectivity
adb shell curl -sS --max-time 10 -o /dev/null -w '%{http_code} %{ssl_verify_result}' https://www.baidu.com
```

本次实际结果：boot_completed=1，Android 12L，简体中文，Enforcing，联网有效并通过 HTTPS 测试；应用实际安装版本已核验。公开输出前移除 IP、SSID、MAC、序列号及其他个人标识。不要公开登录信息。

## 9. 参考与致谢

- [bibilabusensei/imoo-t1-android11-recovery](https://github.com/bibilabusensei/imoo-t1-android11-recovery)：同平台 Android 11 恢复案例，提供了 USB、SELinux 适配与离线验证思路。本文为不同 Android 12L 组合的独立单机验证记录，并未照搬其全部补丁。
- [PHH Treble Experimentations v416](https://github.com/phhusson/treble_experimentations/releases/tag/v416)
- [Android 官方文档：GSI](https://developer.android.com/topic/generic-system-image/releases)
- [AOSP：动态分区](https://source.android.com/docs/core/ota/dynamic_partitions)
- [AOSP：SELinux](https://source.android.com/docs/security/features/selinux)
- [AOSP：Android Verified Boot](https://source.android.com/docs/security/features/verifiedboot)

欢迎交流同型号不同版本的脱敏技术结果，不提供官方售后或通刷兼容性保证。
