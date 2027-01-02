# RedmiBook Pro 14 2024（Core Ultra 5 125H / 7D55）— macOS 26 Tahoe EFI

简体中文 | [English](README_EN.md)

> 🤖 **本仓库由 AI 全程生成、整理与维护；仓库所有者不懂编程。** 代码、配置、EFI 和文档由 AI 编码代理（DeepSeek Harness）在所有者提出目标、重启测试并用实际手感反馈的前提下完成；所有者没有逐行审阅。详见 [AI-GENERATED.md](AI-GENERATED.md)。
>
> ✅ **隐私：** 本仓库不含真实的 SMBIOS 序列号、MLB、UUID、ROM，也不含作者的用户名、家目录、MAC 地址或设备序列号。`config.plist` 的 SMBIOS 是**示例值**，请换成你自己的。
>
> 📌 **同型号的 macOS 15（Sequoia）旧方案**：[TingFeng121/redmibook-pro14-2024-hackintosh-efi](https://github.com/TingFeng121/redmibook-pro14-2024-hackintosh-efi)。本仓库是同一机型的 **macOS 26 Tahoe** 分享版；结构参考了它，但驱动栈与 EFI 是 Tahoe 版本。

这是一个面向同型号用户的分享仓库：提供 RedmiBook Pro 14 2024 上 macOS 26 Tahoe 的完整 OpenCore EFI，以及让显卡加速、120Hz 与硬件视频真正工作的系统侧安装包。**作者是在已经安装好的系统上验证的；从零干净安装没有完整验收**，请先读“已知问题”。

---

## 先看两个关键点

1. **EFI 与 PostInstall 要一起用。**
   - `EFI/EFI` 提供 OpenCore 启动、内核注入驱动（XeGfx / NMTrust / FLMHHybridPM / IntelHybridCores / 音频 / 网络 / 输入等）。
   - **完整 Metal 加速、60/120Hz 双速率、硬件光标与硬件视频还需要 `PostInstall` 安装包**（系统扩展、GPUBundles、视频插件、开机自启脚本）。它放在 [Releases](https://github.com/h3354/redmibook-pro14-2024-hackintosh-tahoe/releases) 中，约 150MB 未压缩。**仅复制 EFI 不等于复现完整显卡加速**。
2. **只适用于这台机型。** 目标为 **RedmiBook Pro 14 2024（TM2307）/ Core Ultra 5 125H / iGPU 8086:7D55 / 内屏 2880×1800 120Hz**。其他机型或 macOS 版本不要直接照搬。

**状态快照**：2027-01-01 · macOS **26.7.5（25G450）** · OpenCore **1.0.9** · SMBIOS 伪装 `MacBookPro16,2` · 作者机 32GB。

---

## 驱动状态

状态以作者机（32GB，macOS 26.7.5）为准。标有 **[PostInstall]** 的条目需要先安装系统侧安装包。

### ✅ 可用

| 设备 / 功能 | 驱动 / 说明 |
|---|---|
| 核显显示输出、Metal | XeGfx 栈（0.0.74；来自 bayernliga123 fork，上游 watchthelight-labs）；**Metal 3**。需要 [PostInstall] |
| 内屏 60/120Hz 双速率 | 2880×1800 面板，系统报告 **1440×900 HiDPI @120Hz**；可在刷新率菜单切换 60/120。需要 [PostInstall] |
| 硬件光标 | `XIFBCursorReady=1`，WindowServer 实际使用硬件光标；需要 [PostInstall] |
| 硬件视频编解码 | H.264 / HEVC / AV1（640×360、1080p、4K 8bit；HEVC/AV1 1080p 10bit 共 11 项通过）。VP9 未测试。需要 [PostInstall] |
| 原生 AMFI + 签名白名单 | `NMTrust 1.0.2` + `NMTrustList`；不使用 `amfi=0x80`，不加载 AMFIPass。随 EFI 的 `NMTrust` 与 [PostInstall] 的信任列表共同工作 |
| CPU 大小核调度 / 睿频 | `IntelHybridCores 0.5.2`（`hcpower=4,2 hcboost=8 -hctput`）+ `FLMHHybridPM 0.5.0`（`-flmhpm flmhpmepp=0`） |
| Wi‑Fi | ForbiddenItlwm（已连接 802.11ac 5GHz） |
| 蓝牙 | IntelBluetoothFirmware + BlueToolFixup + BTLEAdvFixup（`-btleadv`） |
| 键盘、USB、NVMe、电池 | VoodooPS2（仅键盘）、RedmiXHCIPorts、NVMeFix、SMCBatteryManager |
| Safari/WebKit.GPU | 已用 `sample`/`vmmap` 验证 WebKit.GPU 映射 GPU 库并生成 nvmtl 着色器缓存（不是“无法使用 Safari GPU”） |
| 亮度快捷键 | SSDT-PNLF + BrightnessKeys（具体按键以本机键盘/系统设置为准） |

### 🟡 部分可用 / 有已知问题

| 设备 / 功能 | 说明 |
|---|---|
| 内置音频 | **输出正常**（内置扬声器；`SimpleHDA 1.0.3`）；**内建麦克风录音当前不可用**：系统能识别 2ch 输入，但 `IntelSSTDMIC 1.0.11` 未接管 Tahoe 的输入引擎，录音为静音（2027-01-02 实测）。语音输入请先使用外置 USB 麦克风，或改用 Sequoia；详见 [KNOWN-ISSUES](docs/KNOWN-ISSUES.md) |
| 触控板 | 基本指针/点击可用；两指滚动时灵时不灵、三指左右滑基本不行、物理按压左键有几率漂移；已定位为 Goodix GXTP7300 触点跟踪不稳（上游修复未合入）。必须保留 `-vi2c-force-polling` |
| 系统设置二级面板、B 站视频全屏过渡 | 进入/退出全屏有明显掉帧、短暂模糊、退出时错位卡一下；设置二级面板有延迟。作者试过调度、分辨率、60Hz、CASyncFix 等，无实质改善，目前判定为当前驱动栈的体验上限 |
| 音频“听写/录音后扬声器静音” | 参考的 Sequoia EFI 在 AppleALC 路线下有过此问题；Tahoe 当前输出正常，但内建麦克风无法录音，因此该项暂无法按原方式复测。详见 [KNOWN-ISSUES](docs/KNOWN-ISSUES.md) |

### ❌ 不支持

| 项目 | 说明 |
|---|---|
| 系统睡眠 / 休眠唤醒 | **不支持**。固件只提供 S4/S5，`kPMPCIUnsupported` 阻止系统睡眠（作者机 Sleep Count 0）。请不要依赖系统睡眠；可以只让显示器休眠 |

### ❓ 尚未验证

| 项目 | 说明 |
|---|---|
| HDMI / 外接显示 | 没有 HDMI 显示器，未测试；不要假定可用 |
| VP9 硬解 | 没有样本，未测试 |
| AirDrop / 接力 / 通用剪贴板 | 未测试（BTLEAdvFixup 已加载） |
| 摄像头 / USB4 / Thunderbolt | 仅确认部分 USB 枚举；功能未验收 |
| iServices（iMessage / FaceTime / iCloud） | 需要你自己的合法 SMBIOS；作者 2027-01-02 用真实 SMBIOS 实测 **Apple 账户登录失败**（提示“验证失败，发生未知错误”，系统日志 `AKAuthenticationServerError -20970`），原因未解决；不要期待示例值或本 EFI 可直接使用 iCloud/iMessage，详见 [KNOWN-ISSUES](docs/KNOWN-ISSUES.md) |
| 从零干净安装 | **未完整验收**：本仓库来自作者正在使用的系统；首次安装请备份并用可回退的救援盘 |
| 长期稳定性 | 仅做过 30 分钟负载（mtlprobe/vttest 60/60）与 11 项视频矩阵；没有多天压力测试 |

更详细的症状、测试过什么、为什么这么判断，见 [docs/KNOWN-ISSUES.md](docs/KNOWN-ISSUES.md)。

---

## 仓库里有什么

| 路径 | 内容 |
|---|---|
| `EFI/EFI/` | **完整的 OpenCore 1.0.9 EFI**（`BOOT/BOOTx64.efi` + `OC/`）。把内层 `EFI` 复制到 EFI 系统分区根目录即可 |
| `PostInstall/` | 系统侧安装包的说明与下载指引（安装包本身在 Releases） |
| `docs/QUICKSTART.md` | 安装步骤与 SMBIOS 生成说明 |
| `docs/KNOWN-ISSUES.md` | 已知问题与未验证项 |
| `NOTICE.md`、`licenses/` | 第三方来源、许可与修改说明 |
| `AI-GENERATED.md` | AI 参与声明 |
| `CHANGELOG.md` | 版本记录 |
| `LICENSE` | 原创内容的 MIT 许可证（第三方除外） |

### EFI 里有哪些东西

- `EFI/EFI/OC/Kexts/`：22 个顶层 kext，包含 `XeGfx.kext 0.0.74`、`NMTrust.kext 1.0.2`、`FLMHHybridPM.kext 0.5.0`、`IntelHybridCores.kext 0.5.2`、`Lilu 1.7.2`、`VirtualSMC 1.3.8`、`SimpleHDA 1.0.3`、`IntelSSTDMIC 1.0.11`、VoodooI2C 2.9.1 / VoodooI2CHID 1.0.5、ForbiddenItlwm-Tahoe、BTLEAdvFixup-Tahoe、IntelBluetoothFirmware 等。2027-01-02 已移除只供 Sequoia 或已停用的 `AppleALC`、非 Tahoe 版 `BTLEAdvFixup`/`ForbiddenItlwm`（`CASyncFix`、`AMFIPass` 更早移除）。
- `EFI/EFI/OC/ACPI/`：9 个 ACPI 文件（含 Redmi 专用 DSDT/SSDT 片段）。
- `EFI/EFI/OC/Drivers/`：OpenRuntime / HfsPlus / OpenCanopy；`Tools/`：NativeWindows / OpenShell。
- `EFI/EFI/OC/Resources/`：OpenCanopy 主题资源。
- `config.plist`：**SMBIOS 4 个字段为示例值**（`SystemProductName=MacBookPro16,2`）。作者移除了 `CASyncFix`（未使用，且上游未声明许可）、`AMFIPass`（未使用），以及 2027-01-02 清理的 Sequoia 专用 `AppleALC` / 非 Tahoe 版 `BTLEAdvFixup` / `ForbiddenItlwm`；`amfi=0x80`、`casync*` 参数也已移除。
- 与作者机 2027-01-02 清理后使用的配置相比，分享版 EFI 只使用示例 SMBIOS；其余 boot-args、kext 列表与顺序、ACPI、资源保持一致。

### PostInstall（Releases）里有什么

`XeGfx-PostInstall-v0.1.0.zip` 解压后包含：

- `Extensions/`：`XeGfxIntelFB 0.9.71`、`XeGfxAccel 0.9.36`、`XeGfxAGDC 0.1.6`、`NMTrustList 1.0.0`；
- `GPUBundles/`：`NVMTLDriver.bundle`、`XeVADriver.bundle`、`nvmtl/`（约 151MB，包含 Vulkan/Metal 用户态库与预热缓存）；
- `Video/Plug-Ins/XeVEnc.bundle`；
- `boot-daemon/`：`/Library/XeGfx/xegfx-boot.sh` 与 LaunchDaemon plist；
- `install.sh` / `Install.command`、`cdhashes.txt`、`licenses/`、说明。

因为体积较大，它**不在 Git 仓库里**，而是作为 GitHub Release 附件提供；这也是本仓库与 15 仓库的一个区别（15 仓库只含 EFI，这个仓库额外提供完整加速栈的安装包）。安装方式见 [PostInstall/README.md](PostInstall/README.md)。

---

## 下载

1. **EFI**：在本仓库点击 `Code → Download ZIP`，或 clone 本仓库；使用 `EFI/EFI` 目录。也可以直接下载 Release 附件 [EFI-v0.1.0.zip](https://github.com/h3354/redmibook-pro14-2024-hackintosh-tahoe/releases/download/v0.1.0/EFI-v0.1.0.zip)（63,756,556 字节；SHA-256 `d3ef3ddd7db7acbb18791798ff1d9ba02c5ed5b497734958f34a923c6bc7a2ce`）：解压后得到 `EFI/`（内含 `BOOT/`、`OC/`），把它复制到 EFI 分区根目录即可；内容与仓库 `EFI/EFI` 完全相同。无论用哪种方式，使用前都要把示例 SMBIOS 换成你自己的。
2. **PostInstall**：打开 [Releases](https://github.com/h3354/redmibook-pro14-2024-hackintosh-tahoe/releases)，下载 `XeGfx-PostInstall-v0.1.0.zip`（58,992,750 字节；SHA-256 `2556f8a2dcbcf0b86108e0571e2c334ac78ffbe85cba2bced4c11e6a1ff79f43`）。
3. 详细步骤：[docs/QUICKSTART.md](docs/QUICKSTART.md)。

---

## 快速开始（概要）

1. **确认机型**：必须 RedmiBook Pro 14 2024（TM2307）/ Core Ultra 5 125H / iGPU `8086:7D55`。先备份数据，准备一个可回退的系统或救援 U 盘。
2. **准备 macOS 26 安装盘**：本仓库**不包含 macOS 安装器**。用你自己合法获得的 macOS 26 安装程序制作启动盘（方法见 [docs/QUICKSTART.md](docs/QUICKSTART.md)）。
3. **复制 EFI**：把本仓库的 `EFI/EFI` 里的 `BOOT/` 和 `OC/` 放到 ESP 的 `EFI/` 根目录（最终形成 `/EFI/BOOT`、`/EFI/OC`）。
4. **生成你自己的 SMBIOS**：用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成 `MacBookPro16,2` 的 Serial / MLB / SystemUUID / ROM，填入 `EFI/EFI/OC/config.plist` 的 `PlatformInfo > Generic`。**不要使用仓库中的示例值登录 iCloud/iMessage**，也不要把填好的真实配置发出来。
5. **启动安装**：AMI 固件不认 `bless`；开机用固件启动菜单手动选择 `UEFI: <U盘>` 进入 OpenCore。`Timeout=0`，需要手动选择目标卷/安装器。
6. **安装 PostInstall**：进入 macOS 后，解压并运行 Release 中的 `Install.command`（或 `sudo /bin/bash install.sh`），然后**重启**。重启后登录界面/WindowServer 可能重启一次，这是开机脚本在切换 Metal 合成。
7. **验证**：见下方“验证”，或 [docs/KNOWN-ISSUES.md](docs/KNOWN-ISSUES.md)。

> 若没有安装成功或进不了系统：用另一系统/救援盘把 EFI 换回备份；不要在不了解后果时反复叠加改动。本仓库不包含 Apple 的恢复分区或安装器。

---

## SMBIOS 与 iServices（重要）

- `config.plist` 里的 SMBIOS 字段是**占位示例值**，仅用于让文件通过校验；它们不能用于 iCloud/iMessage，也不属于任何真实机器。
- 请自己生成 `MacBookPro16,2` 的 SMBIOS，妥善保存，不要上传真实序列号/MLB/UUID/ROM。
- 不使用 iServices 也可以正常使用系统；想用 iMessage/FaceTime 时再生成 SMBIOS，并遵循 Apple 的条款与个人使用范围。

---

## boot-args 与安全设置

当前分享 EFI 的 boot-args：

```text
ps2kbdonly=1 itlwm_he=1 -btleadv ipc_control_port_options=0 -sstdmiclayout=7 -sstdmicgain=400 -vi2c-force-polling revcpu=1 hcpower=4,2 hcboost=8 -hctput -flmhpm flmhpmepp=0
```

| 参数 | 对应组件 | 作用 |
|---|---|---|
| `ps2kbdonly=1` | VoodooPS2 | PS/2 只处理键盘；触控板走 I2C |
| `itlwm_he=1` | ForbiddenItlwm | Wi‑Fi 驱动参数 |
| `-btleadv` | BTLEAdvFixup | 蓝牙 LE 广播修复相关开关 |
| `ipc_control_port_options=0` | 系统 IPC | 沿用此前配置 |
| `-sstdmiclayout=7` / `-sstdmicgain=400` | IntelSSTDMIC | 内置 4 麦阵列的 layout 与增益 |
| `-vi2c-force-polling` | VoodooI2C | 强制 I2C HID 轮询；**触控板必需**，去掉可能不枚举 |
| `revcpu=1` | RestrictEvents | CPU 名称/型号伪装 |
| `hcpower=4,2` / `hcboost=8` / `-hctput` | IntelHybridCores | 电池 mode 4、插电 mode 2、吞吐模式 |
| `-flmhpm` / `flmhpmepp=0` | FLMHHybridPM | 启用；插电 EPP=0 |
| `-casyncoff`、`casync*` | — | **已移除**（分享版不再包含 CASyncFix） |
| `-amfi*` | — | 使用原生 AMFI + NMTrust，**不再使用** `amfi=0x80`/AMFIPass |

其他设置：`csr-active-config=0x0a43`、`SecureBootModel=Disabled`、`Vault=Optional`。

---

## 验证

重启并等待开机脚本完成后：

```bash
kmutil showloaded --list-only | grep -Ei 'XeGfx|NMTrust|FLMHHybridPM|IntelHybridCores'
sysctl debug.xegfx_stage debug.xegfx_agdc debug.nvaccelfb debug.nvaccel_iop \
       debug.nvaccel_xeflip debug.xeintelfb_panel_hz \
       debug.nmtrust_hashes debug.nmtrust_routed debug.nmtrust_elsewhere \
       debug.nvaccel_iop_fail debug.nvaccel_lock_wait
ioreg -l -w0 -r -c XeGfxIntelFramebuffer -d 2 | grep -E 'IOFBCurrentPixelClock|NVRMFlipWaitUs|XIFBCursorReady'
system_profiler SPDisplaysDataType | grep -E 'Resolution|UI Looks|Metal Support'
tail -20 "$(ls -t /Library/XeGfx/logs/boot-*.log | head -1)"
```

作者机上的典型值：`xegfx_stage=7`、`agdc=1`、`nvaccelfb=1`、`nvaccel_iop=1`、`xeflip=1`、`panel_hz=120`、`nmtrust_hashes=9`、`nmtrust_routed=2`、`nmtrust_elsewhere=0`、`iop_fail=0`、`lock_wait=0`、`XIFBCursorReady=1`、`NVRMFlipWaitUs=10416`、`IOFBCurrentPixelClock=696767349`；显示为 2880×1800 / 1440×900 @120Hz / Metal 3；boot 日志以 `=== XEGFX_BOOT_ARMED` 结束。你的结果可能因安装状态而异。

---

## 使用注意

1. **AMI 固件不认 `bless`/Apple 启动变量**：装好后用固件启动菜单手动选择 `UEFI: <盘>`（OpenCore）；换盘也一样。
2. 修改 EFI 后建议**冷启动**（关机再开机）；热重启时偶发 I2C 设备不枚举。
3. 触控板失效时先检查 boot-args 是否包含 `-vi2c-force-polling`。
4. 在恢复模式操作后，务必重新核对 `config.plist`（boot-args、ACPI、Kexts 列表容易回退）。
5. 如果连续多次启动失败，`/Library/XeGfx/bootguard/fails` 会让开机脚本停止尝试 GPU；修复问题后删除 `fails` 与 `pending` 再重启可重试。
6. 这是非原生显卡驱动栈；做任何系统升级/EFI 修改前先备份。`config.plist` 中的 AppleALC 及非 Tahoe 版 BT/Wi‑Fi kext 是给 Sequoia 兼容保留的，Tahoe 下由 `MaxKernel` 关闭，不要随意混淆。

---

## 相关项目与致谢

- **同型号 macOS 15 EFI**：[TingFeng121/redmibook-pro14-2024-hackintosh-efi](https://github.com/TingFeng121/redmibook-pro14-2024-hackintosh-efi)。本仓库的结构、部分 ACPI 文件与 USB 端口表（Tahoe 键由本项目补齐）来自/参考该仓库；感谢其作者。
- **XeGfx / NMTrust**：[bayernliga123/xegfx-thinkbook14plus-mtl-125h](https://github.com/bayernliga123/xegfx-thinkbook14plus-mtl-125h)（fork r115），上游 [watchthelight-labs/WTLIntelGfx](https://github.com/watchthelight-labs/WTLIntelGfx)；BSD-2-Clause。
- **FLMHHybridPM**：[blackrion/hackintosh-matebook14-tahoe](https://github.com/blackrion/hackintosh-matebook14-tahoe)；BSD-2-Clause；本项目剥离了华为 WMI1 路径。
- **IntelHybridCores**：[rodgod-rr/IntelHybridCores](https://github.com/rodgod-rr/IntelHybridCores)；MIT。
- **OpenCorePkg、Lilu、VirtualSMC、AppleALC、NVMeFix、UEFIGraphicsFB、VoodooPS2、VoodooI2C/VoodooI2CHID/VoodooInput、BrightnessKeys、RestrictEvents、IntelBluetoothFirmware、BrcmPatchRAM、ForbiddenItlwm、OpenUSB4、SimpleHDA、IntelSSTDMIC** 等：见 [NOTICE.md](NOTICE.md) 与 `licenses/`。
- GPU 用户态库包含 Mesa、libdrm、Vulkan Loader、LLVM 等；它们的许可证在 `licenses/` 与 PostInstall 包中。

---

## 许可

- 本仓库**原创**文档、脚本和安装器代码采用 **MIT License**（见 [LICENSE](LICENSE)）；该许可不覆盖第三方组件。
- 第三方 kexts、ACPI、库等保留各自许可；部分上游没有在仓库中声明许可（具体见 [NOTICE.md](NOTICE.md)）。如果你认为某个文件不应被再分发，请开 issue，我们会处理。
- 不包含任何 Apple 系统文件或 macOS 安装器。Apple、macOS、MacBook Pro 是 Apple Inc. 的商标；Xiaomi、RedmiBook 是小米公司的商标。本项目与这些公司无关。

> ⚠️ **免责声明**：这是个人、实验性的黑苹果项目，按现状提供，不保证适用于所有同型号机器，也不保证不会导致无法启动或数据丢失。使用前请自行备份。作者与 AI 不对因使用本仓库造成的损失负责。
