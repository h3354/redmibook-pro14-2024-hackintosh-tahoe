# 已知问题与未验证项

> 最后更新：2027-01-02（UTC+8）。状态基于作者机（RedmiBook Pro 14 2024 / 32GB / macOS 26.7.5 / 25G450）。其他同型号机器的个体差异、BIOS 版本或后续 macOS 更新可能不同。

## 1. 系统睡眠：不支持

- 本机固件只报告 `ACPI: sleep states S4 S5`，没有 S3/S0 可供 macOS 正常挂起。
- 内核因 `kPMPCIUnsupported` 阻止系统睡眠；作者机的 `pmset -g stats` 中 `Sleep Count: 0`，`kern.sleeptime=0`。
- XeGfx 驱动的 `willSleep`/`wake` 逻辑存在，但因为系统从未真正挂起，没有被完整验收。
- **结论**：不要依赖合盖休眠/系统睡眠。可以把显示器休眠保留；把系统睡眠关掉更省心。
- 未来若要修，需要 S0ix 桥接、ACPI 补丁与驱动配合（作者未在 Tahoe 上完成）。

## 2. 触控板：手势不稳，物理按压左键有漂移

- 触控板是 **Goodix GXTP7300**（I2C HID），由 VoodooI2C 2.9.1 + VoodooI2CHID 1.0.5 + VoodooInput 1.1.6 驱动；当前 boot-args 必须包含 `-vi2c-force-polling`，否则可能不枚举。
- 现象（作者反馈）：
  - 两指滑动滚动时灵时不灵；
  - 三指左右滑切换桌面等基本不行；
  - 物理按压左键时有几率光标漂移，且一直存在。
- 日志里能看到多指滚动被识别（`Starting momentum scroll`），但触点状态不稳定：
  - `Contact N was duplicated, removing extra contact`
  - `Contact N was in range but is now missing, setting stage to NotTracking`
- 当前仓库使用的是可用组合：`VoodooI2C 2.9.1` + `VoodooI2CHID 1.0.5` + `VoodooInput 1.1.6`。上游在 2026-12 合并了多项 Goodix 触点跟踪/报告读取相关修复（例如 [VoodooI2CHID PR #84](https://github.com/VoodooI2C/VoodooI2CHID/pull/84)），但 [VoodooI2CHID PR #87](https://github.com/VoodooI2C/VoodooI2CHID/pull/87) 与 [VoodooI2C PR #600](https://github.com/VoodooI2C/VoodooI2C/pull/600) 被维护者以过于复杂为由关闭、未合并；[VoodooI2C issue #590](https://github.com/VoodooI2C/VoodooI2C/issues/590) 已关闭。
- **维护记录（2027-01-02）**：曾尝试用上游最新 `main`（`VoodooI2C dc1d2df` + `VoodooI2CHID 4b55c7b`，Xcode 26.6 / SDK 26.5 构建）替换当前的 Voodoo 驱动。重启后只有 `VoodooI2CServices` 加载，`VoodooI2C` / `VoodooI2CHID` / `VoodooInput` / `VoodooGPIO` 均未加载，触控板无反应；随后从备份恢复当前版本并确认触控板恢复。原因尚未完全确认（有迹象显示新构建与本机内核的 kext 加载不兼容，例如 `VoodooI2CHID` 导入的 IOHID 保留符号与当前内核导出的不一致）。**在找到经过验证的兼容构建之前，请勿直接替换这些 kext。**
- 可能的方向（未完成）：用更旧的工具链/兼容的 SDK 验证上游修复，或改用原生 GPIO 中断（移除强制轮询，需要对应 GPIO 补丁）。

## 3. 系统设置二级面板与视频全屏过渡：体感卡顿

- 系统设置二级面板由独立扩展进程提供；打开时有延迟，有时需要等一会儿内容才出现。
- 哔哩哔哩等视频在 Safari 中进入全屏：明显掉帧、画面短暂模糊；退出全屏时有错位感、卡一下。
- 作者测到的时间线（仅作参考）：
  - 进入全屏约 1.2–1.8 秒，退出约 0.8–0.9 秒；过渡期间显示翻转降到约 50–90/s（正常约 116–120/s），missed 约 24–38%。
  - 进入全屏时 WindowServer 记录 `timeout_coordinated_distributed_notification`（等待 ControlCenter 协调通知超时），重启 ControlCenter 后仍出现。
  - 设置二级面板的扩展启动约 0.5 秒，但体感延迟不止这些。
- 试过但没有实质改善：`hc_mode=4`、`hc_mode=0`、EPP 调整、非 HiDPI 1440×900（像素 1/4；只有拖窗更顺）、60Hz、降低透明度、CASyncFix（安装、默认加强、停用）、重启 ControlCenter。**这些结果只代表作者的这台机器。**
- 目前的判断：不是大小核调度、也不是合成像素成本；更像是 macOS Tahoe 的 WindowServer/WebKit 过渡与系统协调层在这套非原生 GPU 栈上的体验上限。若未来有新的系统版本或驱动方案，可再评估。
- 不想折腾的话，可以试系统设置中的“减弱动态效果”，可能减轻观感（未验证）。

## 4. 音频：扬声器输出正常；内建麦克风录音当前不可用

- **输出正常**：`SimpleHDA 1.0.3` 驱动 ALC256，内置扬声器可播放（2027-01-02 复测，中文提示音和 1 kHz 测试音都能听到）。
- **输入不可用**：系统报告内建麦克风 2ch 输入，但 `IntelSSTDMIC 1.0.11` 在 Tahoe 26.7.5 上没有接管 SimpleHDA 的输入引擎（`SetupDone=No`、`ImicStreams=0`、`HookReadInputCalls=0`）。使用独立测试 App 录音以及“播放测试音同时录音”的声学回环，除开头一个启动瞬态外，录到的均为 0（静音）。
- 目前不要依赖内建麦克风做语音输入或录音；可用外置 USB 麦克风，或改用 Sequoia。该问题已反馈给同型号驱动作者（[issue #6](https://github.com/TingFeng121/redmibook-pro14-2024-hackintosh-efi/issues/6)），等待兼容驱动修复。
- 这与 Sequoia 上“使用语音输入后扬声器无声”的旧问题不同：Tahoe 本轮测试中扬声器输出一直正常。

## 5. 未验证的硬件/功能

| 项目 | 状态 |
|---|---|
| HDMI / 外接显示器 | 作者没有 HDMI 显示器，未测试。不要假定热插拔/外接能用 |
| VP9 硬件解码 | 缺少码流样本，未测试 |
| AirDrop / 接力 / 通用剪贴板 | 未测试（BTLEAdvFixup 已加载） |
| 摄像头 / USB4 / Thunderbolt | 只确认基础 USB 枚举/驱动加载，没有功能验收 |
| iServices（iMessage/FaceTime/iCloud） | 依赖合法 SMBIOS；作者 2027-01-02 用真实 SMBIOS 实测 Apple 账户登录失败（见第 9 节） |
| 其他 macOS 版本 | 只验证 26.7.5；26.x 的其他版本/更新未验证 |

## 6. 稳定性与验证范围

- 通过的项目：30 分钟活跃负载（`mtlprobe` + `vttest` 各 60 轮，0 失败）；11 项硬件视频矩阵；无 panic。120Hz、硬件光标、NMTrust、Metal 在测试期间正常。
- 没有做：多天连续压力测试、完整干净安装、所有外设功能测试、未来 macOS 更新兼容性。
- **从零干净安装没有完整验收**：本仓库来自作者正在使用的系统；`PostInstall` 的安装脚本也只在作者机上基于现有系统验证过。第一次在同型号新机器上使用时请先备份。
- 公开发布的 `libvulkan.dylib` 对构建路径字符串做了隐私修改并重新签名，因此其 CDHash 与作者本机运行版本不同；`NMTrustList` 已同步更新。新文件通过了独立加载测试，但没有在干净系统上跑完整的 Metal 验证。

## 7. 启动相关

- 作者机的固件（AMI）不认 `bless`/Apple 启动变量，原先只能在启动菜单手动选择 `UEFI: <U盘>`；2027-01-02 作者已通过 OpenCore 的 OpenShell 运行 `bcfg boot add`，在固件里登记了指向内置盘 `\EFI\OC\OpenCore.efi` 的 `OpenCore` 启动项，现在不插 U 盘也能直接进入 OpenCore（U 盘保留作救援）。其他同型号机器仍需按各自固件情况登记启动项。
- 修改 EFI 后建议冷启动；热重启偶发 I2C 设备不枚举。
- 触控板失效先检查 `-vi2c-force-polling`。
- 从恢复模式回来后，检查 `config.plist` 的 boot-args、ACPI 与 Kexts 列表是否被回退。
- 如果连续启动失败，开机脚本会在 `/Library/XeGfx/bootguard/fails` 记录次数并停止尝试 GPU；修复问题后删除 `fails` 与 `pending` 再重启可重试。
- 这是实验性非原生显卡驱动栈：不要在没有备份的情况下做系统升级或叠加改动。

## 8. 哪些不是问题

- `WindowServer` 日志里的部分 sandbox deny（例如 WebKit.GPU 映射）在作者机上不影响 GPU 使用；Safari/WebKit.GPU 实际可以工作。
- 2027-01-02 之前的分享版 EFI 为 Sequoia 兼容保留过 `AppleALC`、非 Tahoe 版 `BTLEAdvFixup`/`ForbiddenItlwm`（Tahoe 下不加载，不是加载失败）；现已从仓库 EFI 与作者机 EFI 中移除。
- `CASyncFix`、`AMFIPass` 不在本分享版中；作者在其上做过的试验不影响公开版配置。

## 9. Apple 账户 / iCloud 登录失败（2027-01-02 实测，未解决）

- 作者在 macOS 26.7.5 上尝试“系统设置 → Apple 账户”和 App Store 登录，均提示“验证失败，发生未知错误”。
- 已尝试：重新生成一整套 SMBIOS（序列号、MLB、SystemUUID，ROM 取 Wi‑Fi 硬件 MAC）；把 ROM 从随机值改为真实网卡 MAC；重置苹果设备认证缓存 `/var/db/fpsd/adi/adi.pb` 并重启 `adid`/`akd`/`appleaccountd`；关闭代理改为直连。均未解决。
- 系统日志：`akd` 报 `AKAuthenticationError -7012`、`AppleIDAuthSupport Code=2 "selected protocol key missing"`、底层 `AKAuthenticationServerError -20970`；请求没有携带 DeviceCheck/BAA 认证头，同时报缺少 ChipID/ECID 与 stableId。
- 结论：可能与苹果 2026/2027 年收紧设备证明（DeviceCheck）或序列号风控有关；本机是黑苹果，没有 T2/安全芯片。作者没有找到安全的本地解决办法，暂不使用 Apple 账户/iCloud/iMessage。你的 SMBIOS 必须自己生成，且不要反复重试以免触发苹果风控。iMessage/FaceTime 未单独测试，应该同样受影响。

## 10. 关机时画面停在桌面/白底（已定位，未改）

- 现象：选择关机/重启后，屏幕有时停在桌面、有时图标消失、有时白底，持续几秒到十几秒才断电。
- 原因：注销时 macOS 偶尔会把网络配置同步到 Preboot 分区，并让 `efilogin-helper` 重建预启动登录画面资源；该进程干完活后还会固定多留约 10 秒才退出，`sessionlogoutd` 要等它退出后才调用 `shutdown`。这与本 EFI 或显卡脚本无关。
- 证据：等待发生时日志有 `waitForEFILoginHelperIfNecessary`，随后约 11–16 秒才出现 `/sbin/shutdown`；有时该进程未运行，确认后约 1 秒即开始关机。
- 未做改动：不建议修改受 SIP 保护的系统文件或强杀该进程。屏幕上的桌面/无图标/白底，是注销过程中窗口与壁纸服务退出的最后一帧。

如果你发现新的问题，请在 [Issues](https://github.com/h3354/redmibook-pro14-2024-hackintosh-tahoe/issues) 提供：机型/内存/BIOS、macOS 版本、OpenCore 版本、`/Library/XeGfx/logs/boot-*.log` 的最后 30 行、相关系统日志和复现步骤。不要附上真实 SMBIOS 或截图中的个人数据。
