# 第三方来源、许可与修改说明

本仓库由 AI 编码代理（DeepSeek Harness）在仓库所有者指导下整理。**原创**文档、README、安装脚本与安装器代码采用 **MIT License**（见 [LICENSE](LICENSE)）；该许可**不覆盖**随仓库或 Release 分发的第三方 kexts、ACPI 表、库和资源。这些第三方内容保留其各自许可，部分上游没有在仓库中声明许可（见下文）。

## 1. 参考项目与致谢

- **同型号 macOS 15（Sequoia）EFI**：[TingFeng121/redmibook-pro14-2024-hackintosh-efi](https://github.com/TingFeng121/redmibook-pro14-2024-hackintosh-efi)。本仓库的目录组织（`EFI/EFI` + 中英文 README）参考了它；其 README 的状态表和“使用注意”也帮助我们整理了本仓库。
- **ACPI 与 USB 端口表**：本仓库 `EFI/EFI/OC/ACPI` 的 9 个 `.aml` 中，有 8 个与上述同型号仓库中的同名文件字节一致，`SSDT-REDMI-TXHC.aml` 为本项目/本机使用的版本；`RedmiXHCIPorts.kext` 的 USB 端口映射来自该同型号方案，并由本项目补齐 Tahoe 26 需要的 `usb-port-number` / `usb-port-type` 键。上述仓库没有声明明确的 `LICENSE` 文件；这些文件的权利属于原作者，本项目在此致谢并注明来源。如原作者希望调整署名或移除，请开 issue。
- 该 Sequoia 仓库还说明：仅复制其 EFI 不能复现它机器上另行安装的显卡驱动栈；本仓库同样在 Release 中额外提供系统侧 XeGfx 安装包。

## 2. EFI 中的第三方组件

| 组件 | 版本 | 上游 / 来源 | 许可证（上游） |
|---|---|---|---|
| OpenCorePkg | 1.0.9 RELEASE | [acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) | BSD-3-Clause |
| Lilu | 1.7.2 | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) | BSD-3-Clause |
| VirtualSMC / SMCBatteryManager | 1.3.8 | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | BSD-3-Clause |
| AppleALC | 1.9.8（仅 Sequoia 有效） | [acidanthera/AppleALC](https://github.com/acidanthera/AppleALC) | BSD-3-Clause |
| NVMeFix | 1.1.3 | [acidanthera/NVMeFix](https://github.com/acidanthera/NVMeFix) | 见上游 |
| UEFIGraphicsFB | 1.0.0 | [acidanthera/UEFIGraphicsFB](https://github.com/acidanthera/UEFIGraphicsFB) | BSD-3-Clause |
| VoodooPS2Controller（含 VoodooPS2Keyboard） | 2.3.7 | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2) | 见上游 |
| IntelBluetoothFirmware | 2.5.0 | [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) | GPL-3.0 |
| BlueToolFixup | 2.7.2 | [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) | GPL-2.0 |
| BTLEAdvFixup（含 `-Tahoe` 变体） | 0.9.15 | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) 项目的蓝牙/LE 组件 | GPL（以对应发布为准） |
| ForbiddenItlwm（含 `-Tahoe` 变体） | 0.8.0 | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | GPL-2.0 |
| RedmiXHCIPorts | 1.1（codeless） | 同型号 Sequoia 项目，本项目补 Tahoe 键 | 未声明（见第 1 节） |
| ACPI 表（9 个） | — | 同型号 Sequoia 项目 / 本机 | 未声明（见第 1 节） |
| VoodooI2C（含 VoodooGPIO / VoodooI2CServices） | 2.9.1（VoodooGPIO 1.1） | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) | GPL-3.0 |
| VoodooI2CHID | 1.0.5 | [VoodooI2C/VoodooI2CHID](https://github.com/VoodooI2C/VoodooI2CHID) | 见上游 |
| VoodooInput | 1.1.6 | [acidanthera/VoodooInput](https://github.com/acidanthera/VoodooInput) | GPL-2.0 |
| BrightnessKeys | 1.0.3 | [acidanthera/BrightnessKeys](https://github.com/acidanthera/BrightnessKeys) | BSD-3-Clause |
| RestrictEvents | 1.1.6 | [acidanthera/RestrictEvents](https://github.com/acidanthera/RestrictEvents) | BSD-3-Clause |
| IntelSSTDMIC | 1.0.11 | [qqaoshi888/IntelSSTDMIC](https://github.com/qqaoshi888/IntelSSTDMIC)（同名来源） | 未发现明确的标准许可（见上游） |
| OpenUSB4 | 0.12.1 | [yuanshuai2017/OpenUSB4](https://github.com/yuanshuai2017/OpenUSB4) | BSD-3-Clause |
| SimpleHDA | 1.0.3 | [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA) | 未声明 |
| **XeGfx（XeGfx / XeGfxIntelFB / XeGfxAccel / XeGfxAGDC）** | XeGfx 0.0.74（EFI）/ 系统侧 0.9.71 / 0.9.36 / 0.1.6 | [bayernliga123/xegfx-thinkbook14plus-mtl-125h](https://github.com/bayernliga123/xegfx-thinkbook14plus-mtl-125h) fork r115；上游 [watchthelight-labs/WTLIntelGfx](https://github.com/watchthelight-labs/WTLIntelGfx) | **BSD-2-Clause**（`licenses/XeGfx-LICENSE`、`licenses/XeGfx-NOTICE`） |
| NMTrust / NMTrustList | 1.0.2 / 1.0.0 | XeGfx fork；NMTrustList 由本项目生成 | BSD-2-Clause（NMTrust）；NMTrustList 为本项目生成的 codeless 白名单 |
| FLMHHybridPM | 0.5.0 | [blackrion/hackintosh-matebook14-tahoe](https://github.com/blackrion/hackintosh-matebook14-tahoe) | BSD-2-Clause；本项目剥离了华为 WMI1 路径（`licenses/blackrion-*`） |
| IntelHybridCores | 0.5.2 | [rodgod-rr/IntelHybridCores](https://github.com/rodgod-rr/IntelHybridCores) | MIT（`licenses/IntelHybridCores-LICENSE`） |

> `AMFIPass` 与 `CASyncFix` 在公开分享版中**不包含**（已从 EFI 和配置中移除）。
>
> `XeGfx.kext` 的 `Contents/Resources/LICENSE.i915` 是其自带的 i915 固件许可文本，随 kext 一并分发。
>
> 上表的版本/来源按 2027-01-01 打包时记录；各上游可能已更新，请以其仓库为准。许可证信息来自上游仓库元数据/文档，如有出入以各项目实际 `LICENSE` 为准。

## 3. 系统侧安装包与 GPU 用户态库

`XeGfx-PostInstall-v0.1.0.zip` 包含：

| 内容 | 来源 / 许可 |
|---|---|
| `XeGfxIntelFB` / `XeGfxAccel` / `XeGfxAGDC` / `NMTrustList` | XeGfx 栈（见上）与本项目生成的白名单 |
| `NVMTLDriver.bundle`、`XeVADriver.bundle`、`XeVEnc.bundle`、`libxevdec.dylib`、`libnvmtl_translate.dylib` | XeGfx fork（BSD-2-Clause；`licenses/XeGfx-*`） |
| `libvulkan_intel.dylib` | Mesa ANV（MIT 及其他组件许可；`licenses/mesa/`） |
| `libdrm.2.dylib` | libdrm（MIT；`licenses/libdrm-MIT.txt`） |
| `libvulkan.dylib`（Vulkan Loader） | [KhronosGroup/Vulkan-Loader](https://github.com/KhronosGroup/Vulkan-Loader)（Apache-2.0；`licenses/Vulkan-Loader-LICENSE.txt`）；**本项目修改了构建路径字符串并重新 ad-hoc 签名** |
| `libLLVM.dylib` | LLVM 20.1.3（Apache-2.0 with LLVM Exceptions；`licenses/LLVM-LICENSE.TXT`） |
| `system_functions.{list,data}`、`intel_icd.json`、`nvrm610.conf` | XeGfx fork / 本项目的配置与预热缓存 |
| `boot-daemon/`、`install.sh`、`Install.command`、`README.md` | 本项目原创（MIT） |

> **关于公开发布的修改**：`GPUBundles/nvmtl/libvulkan.dylib` 中的本机编译路径字符串被替换为中性路径 `/Library/GPUBundles/nvmtl/etc`，并重新做了 ad-hoc 签名。旧路径在作者机上不存在；替换后新文件通过了独立加载测试（`vkEnumerateInstanceVersion` 返回 1.4.328，与原始构建相同）。`NMTrustList.kext` 中的白名单与 `cdhashes.txt` 已按新 CDHash 更新。其它 GPU 库/kext 来自作者机上正在使用的产物。

## 4. 公开发布时从作者本机版本移除/替换的内容

- 移除了 EFI 中**未使用且许可不明**的 `CASyncFix`（`-casyncoff` 原本已停用）以及未使用的 `AMFIPass`；相应 `Kernel.Add` 条目与 `casync*` boot-args 一并移除。
- `config.plist` 的 SMBIOS 字段替换为示例值；作者的真实 SMBIOS 配置**不包含**在本仓库或其 Release 中。
- 清理了文档/脚本中的本机用户名与家目录路径；本仓库不含作者的真实序列号、MLB、UUID、ROM、MAC 地址或私有备份。
- 关于隐私处理，见 [AI-GENERATED.md](AI-GENERATED.md) 与 README 的“隐私”提示。

## 5. 许可不全 / 无许可声明的第三方内容

以下组件没有明确的开源许可证文件，或上游元数据未给出标准许可：

- `SimpleHDA`（laobamac/SimpleHDA）——未见 `LICENSE`；
- `IntelSSTDMIC`（同名来源）——上游未声明明确的标准许可；
- 同型号 Sequoia 项目的 ACPI 文件与 `RedmiXHCIPorts` 端口表——原仓库无 `LICENSE`；
- `VoodooI2CHID` 等个别 kext 的上游未声明标准许可（通常按其所属项目/作者条款）。

本项目出于让同型号用户能启动并使用该硬件的兼容性目的收录这些文件，并保留原作者署名与来源。**如果你是其作者并希望变更署名、许可信息或要求移除，请开 issue，我们会尽快处理**。严格再分发/商用前请自行判断或联系原作者。

## 6. 隐私与 AI 声明

- 本仓库不含真实机器的 SMBIOS、用户名/家目录、MAC 地址或设备序列号；`config.plist` 使用的是格式合法的示例值。
- 本仓库由 AI 代理生成与整理；详见 [AI-GENERATED.md](AI-GENERATED.md)。
- 不包含 Apple 系统文件、macOS 安装器、恢复分区或 Apple 专有固件。

## 7. 免责声明

本项目是个人实验性的黑苹果配置，按“现状”提供，不附带任何明示或默示担保。使用本仓库、EFI 或安装包可能导致系统无法启动、数据丢失或硬件异常。请自行备份并承担风险。
