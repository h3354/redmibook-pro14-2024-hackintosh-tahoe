# 变更记录

本项目采用日期式版本记录。更细的开发过程保留在作者本地的私有记录中，不公开。

## [未发布]

- **2027-01-02 文档更正**：
  - 音频：根据实机复测，扬声器输出正常；内建麦克风录音静音（`IntelSSTDMIC 1.0.11` 未接管 Tahoe 的输入引擎）。README、README_EN 与 `docs/KNOWN-ISSUES.md` 已更新。
  - 触控板：记录一次尝试用上游最新 `VoodooI2C`/`VoodooI2CHID` 构建替换失败、并从备份恢复当前可用版本的经过；仓库 EFI 仍保留 `VoodooI2C 2.9.1` / `VoodooI2CHID 1.0.5`。

- **2027-01-02 EFI 清理与已知问题更新**：
  - 仓库 `EFI/EFI/OC` 移除只供 Sequoia 或已停用的 `AppleALC.kext` 与非 Tahoe 版 `BTLEAdvFixup.kext`、`ForbiddenItlwm.kext`（此前已移除 `CASyncFix`、`AMFIPass`）；顶层 kext 25 → 22，`Kernel.Add` 29 → 26，`ocvalidate 1.0.9` 通过；示例 SMBIOS 占位值保持不变；`config.plist` 新 sha256：`1dfb630fa1cedfe9cf98653490e38ab8cfe65bc1f6645bf721598d174b5c3dfc`。
  - 已知问题：真实 SMBIOS 下 Apple 账户/iCloud 登录仍失败（“验证失败，发生未知错误”，日志 `AKAuthenticationServerError -20970`、缺少 DeviceCheck BAA 认证头），未解决；关机画面停留已定位为 macOS `efilogin-helper` 的注销等待，未修改系统文件。详见 `docs/KNOWN-ISSUES.md` 第 9、10 节。
  - 作者本地进展（不在本仓库）：清理 macOS 15 分区、删除 5 个旧/停用 kext 与 `casync*` 参数、修复并优化 XeGfx 启动脚本（作者机内核启动→正常登录窗 34 秒 → 16.6 秒；优化后的脚本暂未打包进 v0.1.0 的 PostInstall 附件）、将 EFI 迁入内置盘并登记固件 `OpenCore` 启动项。分享版 EFI 与作者机清理后的 EFI 仅差示例 SMBIOS。
  - 文档：README.md、README_EN.md、docs/KNOWN-ISSUES.md、PostInstall/README.md 同步更新。

## [0.1.0] - 2027-01-01

### 首个分享版

- 新建面向同型号用户的公共分享仓库（RedmiBook Pro 14 2024 / Core Ultra 5 125H / 7D55，macOS 26 Tahoe）；目录结构参考 TingFeng121 的同型号 macOS 15 EFI 仓库。
- `EFI/EFI/`：完整 OpenCore 1.0.9 EFI。
  - 使用脱敏后的 `config.plist`：SMBIOS 4 字段为示例值；其余 boot-args、ACPI、kext 顺序与作者正在使用的配置一致。
  - 移除 `CASyncFix`（未使用、许可不明）与 `AMFIPass`（未使用）及其 boot-args；不启用 `amfi=0x80`，使用原生 AMFI + NMTrust。
  - 25 个顶层 kext、29 条 `Kernel.Add`；`ocvalidate 1.0.9` 通过。
  - 由作者机上完整、可启动的 OpenCore 1.0.9 EFI 结构 + OpenCore 1.0.9 的 `BOOTx64.efi` 组装；仅做脱敏与上述移除。
- `Releases`：新增系统侧安装包 `XeGfx-PostInstall-v0.1.0.zip`（**不进入 Git**）。
  - 含 `XeGfxIntelFB 0.9.71` / `XeGfxAccel 0.9.36` / `XeGfxAGDC 0.1.6` / `NMTrustList 1.0.0`、GPUBundles、XeVEnc 视频插件、开机 daemon、安装脚本与许可。
  - 为公开发布替换了 `libvulkan.dylib` 的构建机路径并重签；新 CDHash 写入 `NMTrustList` 与 `cdhashes.txt`；独立加载测试通过。
  - 安装脚本先校验 CDHash、备份现有系统状态、重建 AuxKC 并保留原有非 Apple kext；失败时恢复原扩展。
- 文档：`README.md`（中文）、`README_EN.md`（English）、`docs/QUICKSTART.md`、`docs/KNOWN-ISSUES.md`、`AI-GENERATED.md`、`NOTICE.md` 与公开许可原文。
- 许可：本项目原创文档/脚本/安装器采用 MIT；第三方组件保留各自许可（详见 `NOTICE.md` 与 `licenses/`）。
- 隐私：不含真实 SMBIOS、用户名/家目录、MAC 地址或真实设备序列号；配置使用示例 SMBIOS。
- 已知问题（沿用作者机的观察）：系统睡眠不支持、触控板手势不稳/按压漂移、设置与全屏过渡卡顿、内建音频输出正常但内建麦克风录音静音（2027-01-02 复测）、HDMI/VP9 等未验证、干净安装未完整验收。
- **2027-01-02 补充**：Release `v0.1.0` 追加 `EFI-v0.1.0.zip` 附件（63,756,556 字节；SHA-256 `d3ef3ddd7db7acbb18791798ff1d9ba02c5ed5b497734958f34a923c6bc7a2ce`）；解压后为 `EFI/`，内容与仓库 `EFI/EFI` 完全相同。README、README_EN 与 QUICKSTART 已补充该下载方式。

### 相关但不在本仓库的内容

- 作者本地更详细的测试记录、备份、完整私有配置与个人使用版本不公开。
- macOS 15（Sequoia）同型号 EFI：[TingFeng121/redmibook-pro14-2024-hackintosh-efi](https://github.com/TingFeng121/redmibook-pro14-2024-hackintosh-efi)。
- 本仓库不包含 macOS 安装器、Apple 系统文件、恢复分区或 Apple 固件。
