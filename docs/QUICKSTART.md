# 安装与首次启动指南（概要）

本文是给同型号用户的安装**概要**，不是从零开始的 OpenCore 入门教程。作者是在已有 macOS 系统上验证的；**从零干净安装没有完整验收**。请先读 [../README.md](../README.md)、[KNOWN-ISSUES.md](KNOWN-ISSUES.md) 并备份数据。遇到与本文不符的步骤时，以你机器的固件和 OpenCore 官方文档为准。

## 0. 适用条件

- 机型：**RedmiBook Pro 14 2024（TM2307）**，Core Ultra 5 125H，iGPU `8086:7D55`，内屏 2880×1800 120Hz。
- 目标系统：**macOS 26 Tahoe**（作者验证版本 26.7.5 / 25G450）。
- 你已经有或能制作一份 **macOS 26 安装介质**（本仓库不提供 macOS / 安装器）。
- 你接受实验性驱动栈的风险，并有一个可回退的系统或启动盘。

## 1. 准备

1. **备份**：需要保留的数据、现有 EFI、以及你现在的 macOS 15（Sequoia）或其他可用系统。Sequoia 上可以继续使用 [同型号的 macOS 15 EFI](https://github.com/TingFeng121/redmibook-pro14-2024-hackintosh-efi)。
2. **下载 EFI**：用 GitHub 的 `Code → Download ZIP`，或 `git clone`，EFI 位于 `EFI/EFI/`；也可以直接下载 [Release 中的 EFI-v0.1.0.zip](https://github.com/h3354/redmibook-pro14-2024-hackintosh-tahoe/releases/download/v0.1.0/EFI-v0.1.0.zip)（63,756,556 字节；SHA-256 `d3ef3ddd7db7acbb18791798ff1d9ba02c5ed5b497734958f34a923c6bc7a2ce`），解压后即为 `EFI/`（内含 `BOOT/`、`OC/`），把它复制到 EFI 分区根目录。两种方式内容相同。无论用哪种，都必须先把 `config.plist` 的示例 SMBIOS 换成你自己的。
3. **下载 PostInstall**：在 [Releases](https://github.com/h3354/redmibook-pro14-2024-hackintosh-tahoe/releases) 下载 `XeGfx-PostInstall-v0.1.0.zip`（完整 GPU 加速需要它）。
4. **准备 U 盘**：至少 32GB 的 USB 存储（用于安装介质；另需要一个可靠备份）。

## 2. 制作 macOS 26 安装盘并放入 EFI

### 2.1 制作安装盘

在另一台可用的 Mac（或当前可正常使用的系统）上用 Apple 的 `createinstallmedia` 制作安装盘。安装程序名称和卷名以你实际下载到的为准，例如：

```bash
sudo /Applications/Install\ macOS\ Tahoe.app/Contents/Resources/createinstallmedia --volume /Volumes/MyVolume
```

> 需要先把 U 盘用“磁盘工具”抹成 GUID 分区方案（名称以你机器的实际可见名称为准）。本仓库不提供 macOS 安装程序，也不链接任何非官方安装镜像。

### 2.2 把 EFI 放到 ESP

1. 用 `diskutil list` 找到 U 盘的 EFI 分区（设备名会因插拔顺序而变，**以实际 `diskutil list` 为准**）。
2. 挂载 EFI 分区：`sudo diskutil mount /dev/diskXs1`（把 X 换成实际数字）。如果已经挂载，可跳过。
3. 把本仓库的 **`EFI/EFI` 文件夹**复制到 EFI 分区的根目录。完成后，该分区应包含：

   ```text
   EFI/
   ├── BOOT/BOOTx64.efi
   └── OC/
       ├── config.plist
       ├── ACPI/  Drivers/  Kexts/  Resources/  Tools/
       └── OpenCore.efi
   ```

   > 注意：GitHub 仓库里的路径是 `EFI/EFI/...`；你需要复制的是**内层的 `EFI` 文件夹**，最终 ESP 根目录下是 `EFI/BOOT` 与 `EFI/OC`。不要复制成 `EFI/EFI/EFI`。

4. 也可以在 macOS 安装完成后，把 EFI 移到内置盘 ESP；如果内置盘有 Windows，**不要动 `EFI/Microsoft`**。作者验证时从 U 盘 ESP 引导，保留 U 盘作救援盘是更安全的选择。

## 3. 生成并使用你自己的 SMBIOS

**仓库里的 `config.plist` 使用示例 SMBIOS，不能用于 iCloud/iMessage。** 请在第一次登录 Apple 服务前替换。

1. 获取 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)（或使用你熟悉的 OpenCore 配置工具）。
2. 生成 **`MacBookPro16,2`** 的 Serial、MLB、SystemUUID 与 ROM。
3. 编辑 ESP 上的 `EFI/OC/config.plist`（或用本仓库内的 `EFI/EFI/OC/config.plist` 再复制过去），在 `PlatformInfo > Generic` 填入这四个值：
   - `SystemSerialNumber`
   - `MLB`
   - `SystemUUID`
   - `ROM`（6 字节）
4. 保留 `SystemProductName=MacBookPro16,2` 和其余安全设置。
5. 妥善保管你的 SMBIOS，不要提交到 GitHub、不要发在 issue 里。

> 仅使用本机、不需要 Apple 服务时，可以先用示例值启动系统；但在决定使用 iServices 之前一定要换成自己的。

## 4. 启动与安装

1. 插入安装 U 盘，开机进入固件启动菜单，手动选择 `UEFI: <U盘>`（OpenCore）。
   - **AMI 固件通常不认 `bless`/Apple 启动变量**；入口在启动菜单里手动选。
   - 具体按键因固件而异；本仓库不假设某个固定按键。
2. OpenCore 菜单的 `Timeout=0`，需要手动选择安装器或目标卷。
3. 在目标磁盘上为 macOS 26 分区（APFS），安装 macOS。
4. 首次进入系统时，可能仍然是基础显示（此时还没有安装 PostInstall）。继续下一步。

## 5. 安装 PostInstall（完整 GPU 加速）

在 macOS 26 中：

1. 解压 `XeGfx-PostInstall-v0.1.0.zip`。
2. 双击 `Install.command` 并确认；或在终端执行：

   ```bash
   cd "/路径/XeGfx-PostInstall-v0.1.0"
   sudo /bin/bash install.sh
   ```

3. 安装完成后**重启**。重启后登录界面/WindowServer 可能重启一次；这是 `/Library/XeGfx/xegfx-boot.sh` 在切换 Metal 合成。
4. 确认系统仍使用本仓库的 EFI（原生 AMFI + `NMTrust`）；安装包不会修改 EFI。

详细说明、备份位置与回退方法见 [../PostInstall/README.md](../PostInstall/README.md)。

## 6. 验证

重启后等待约 10–20 秒（具体时间依机器而定），然后：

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

作者机上的目标状态：`xegfx_stage=7`、`xegfx_agdc=1`、`nvaccelfb=1`、`nvaccel_iop=1`、`xeflip=1`、`panel_hz=120`、`nmtrust_hashes=9`、`nmtrust_elsewhere=0`、`iop_fail=0`、`lock_wait=0`、`XIFBCursorReady=1`；显示为 2880×1800 / 1440×900 @120Hz / Metal 3；boot 日志结尾为 `=== XEGFX_BOOT_ARMED`。

## 7. 失败与回退

- **EFI 问题**：用另一系统或救援盘把之前的 EFI/OC 换回；保留一份可启动的 Sequoia/其他系统。
- **PostInstall 之后无法加速**：检查 `/Library/XeGfx/logs/boot-*.log`、`kmutil showloaded`、boot-args、EFI 是否来自本仓库；查看安装日志与错误。
- **不要**在 GPU 栈已经异常时继续叠加新 kext 或改 EFI。
- 回退 PostInstall：见安装包 README（备份在 `/Library/XeGfx/backup-postinstall-<时间>/`）。这是高级操作，恢复 `/Library` 文件前请确认路径。
- 其它已知限制见 [KNOWN-ISSUES.md](KNOWN-ISSUES.md)。

## 8. 不包含 / 不保证

- 不包含 macOS、安装器、Apple 恢复分区、Windows 驱动。
- 不保证所有同型号电脑的硬件个体差异；触控板、睡眠、设置/全屏过渡等是已知问题。
- 不提供从零安装的完整验收；如果你成功在一台干净的机器上安装，欢迎在 Issues 里反馈机型、BIOS、macOS 版本与日志。
