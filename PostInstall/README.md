# PostInstall — 系统侧 XeGfx 安装包

**完整 Metal 加速、60/120Hz、硬件光标与硬件视频**需要安装这个系统侧包；EFI 单独提供启动与内核注入驱动，不等于完整 GPU 加速栈。

## 下载

- Release：<https://github.com/h3354/redmibook-pro14-2024-hackintosh-tahoe/releases/tag/v0.1.0>
- 文件：`XeGfx-PostInstall-v0.1.0.zip`
- 大小：58,992,750 字节（解压约 152MB）
- SHA-256：`2556f8a2dcbcf0b86108e0571e2c334ac78ffbe85cba2bced4c11e6a1ff79f43`
- 同一 Release 还提供 EFI 附件 `EFI-v0.1.0.zip`（63,756,556 字节；SHA-256 `d3ef3ddd7db7acbb18791798ff1d9ba02c5ed5b497734958f34a923c6bc7a2ce`），内容与仓库 `EFI/EFI` 完全相同；如果你已使用仓库内的 EFI，无需再下载它。

解压后的详细说明在包内 `README.md`。本仓库不把这个 150MB+ 的包放进 Git 历史，只放在 Release 附件中。

## 安装（概要）

1. 先按 [../docs/QUICKSTART.md](../docs/QUICKSTART.md) 使用本仓库的 EFI 启动并安装 macOS 26，并填好你自己的 SMBIOS。
2. 下载并解压 Release 附件 `XeGfx-PostInstall-v0.1.0.zip`。
3. 双击 `Install.command`（如果被 macOS 阻止，右键 → 打开；或在终端执行 `xattr -dr com.apple.quarantine <解压目录>` 后重试）。
   也可以：

   ```bash
   cd "/路径/XeGfx-PostInstall-v0.1.0"
   sudo /bin/bash install.sh
   ```

4. 安装完成后**重启**。登录后 WindowServer 可能重启一次（开机脚本切换 Metal 合成），等待约 10–20 秒。
5. 验证命令和预期值见 [../README.md](../README.md) 的“验证”。

## 安装包会改什么

- 把 4 个系统扩展放进 `/Library/Extensions` 并重建 AuxKC（保留原有的非 Apple kext，例如 HighPointIOP/HighPointRR）；
- 更新 `/Library/GPUBundles`、`/Library/Video/Plug-Ins/XeVEnc.bundle`；
- 安装 `/Library/XeGfx/xegfx-boot.sh` 与 LaunchDaemon；
- 先把旧状态备份到 `/Library/XeGfx/backup-postinstall-<时间>/`；
- 校验 9 个 GPU 二进制的 CDHash；
- **不会**修改 EFI、NVRAM、SIP 设置，也不会安装 macOS。

## 重要提醒

- 安装包必须在**本仓库 EFI**（原生 AMFI + NMTrust、`csr-active-config=0x0a43`）配套的系统上使用；换别的 EFI/AMFI 设置可能无法加载。
- 必须使用你自己的 SMBIOS；占位示例值不能用于 iCloud/iMessage。另外，即使使用自己生成的 SMBIOS，作者机 2027-01-02 实测 Apple 账户登录仍失败（见 [KNOWN-ISSUES](../docs/KNOWN-ISSUES.md) 第 9 节），请勿预期本机的 iCloud/iMessage 一定可用。
- 这是实验性驱动栈；**本安装包没有在全新系统上完整验证**。请先备份并保留救援盘。
- 该公开包与作者本机运行版本相比，`libvulkan.dylib` 的编译机路径字符串已替换并重新 ad-hoc 签名，CDHash 同步写入 `NMTrustList` 与 `cdhashes.txt`；加载测试通过，但不能替代干净安装验收。
- 失败与回退详见包内 README；已知限制见 [../docs/KNOWN-ISSUES.md](../docs/KNOWN-ISSUES.md)。

## 许可

安装包里的系统扩展、GPU 用户态库等是第三方组件（XeGfx、Mesa、libdrm、Vulkan Loader、LLVM 等），许可见包内 `licenses/` 与本仓库 `NOTICE.md`。本项目原创的安装脚本与文档为 MIT。
