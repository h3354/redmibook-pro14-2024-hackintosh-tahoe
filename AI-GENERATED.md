# AI 生成与维护声明

> **仓库所有者不懂编程；本仓库的技术内容由 AI 编码代理（DeepSeek Harness）在所有者指导下生成和整理。**

## 谁做了什么

| 角色 | 负责 |
|---|---|
| 仓库所有者（GitHub: h3354） | 提出目标（让同型号用户能找到可用的 macOS 26 黑苹果配置）；在需要时重启机器、输入管理员密码；用真实手感反馈问题；决定公开范围 |
| AI（DeepSeek Harness） | 硬件/系统调研；编写与调试驱动配置、脚本和 EFI；从作者的开发机整理出可分享的 EFI；生成系统侧安装包；清理隐私；编写文档、许可说明与这个仓库 |

所有者没有逐行阅读或编写 C/C++/Objective-C/shell 等代码，无法独立审计实现是否正确。本仓库应被视为一份 **AI 为同型号用户整理的可分享档案**。

## 内容来源

- EFI 来自作者在 RedmiBook Pro 14 2024（TM2307 / Core Ultra 5 125H / 7D55）上实际使用的 OpenCore 配置；AI 做了以下可分享化处理：
  - 使用示例 SMBIOS 替换真实 SMBIOS；
  - 移除未使用且许可不明的 `CASyncFix` 与未使用的 `AMFIPass`、相关 boot-args；
  - 保留其余 kexts、ACPI、Resources、Tools 与 boot-args；
  - 通过 `ocvalidate` 校验。
- PostInstall 包来自作者机器上实际运行的 XeGfx 系统栈；为公开版本替换了 `libvulkan.dylib` 中的构建机路径、重新签名，并同步更新了 `NMTrustList`。详见 `NOTICE.md`。
- 文档根据作者机器的测试记录、以及同型号 macOS 15 仓库（TingFeng121 的 `redmibook-pro14-2024-hackintosh-efi`）的经验/结构整理。

## 有什么已知不足

- 这个分享版**没有在干净的新系统上完整重装验证**；作者机上的验证覆盖了 Metal、120Hz、硬件光标、AMFI、视频编解码、Wi‑Fi/蓝牙、CPU 调度、30 分钟负载等。
- 触控板手势/漂移、系统睡眠、设置与全屏过渡卡顿等问题仍然存在（见 `docs/KNOWN-ISSUES.md`）。
- 部分第三方组件的许可状态不明确（见 `NOTICE.md`）。
- AI 可能犯错；虽然保留了配置与工具证据，但模型输出不能替代逐项验证。

## 隐私

- 本仓库不包含作者的 SMBIOS 序列号/MLB/UUID/ROM、本机用户名、家目录路径、MAC 地址或其他真实设备序列号；这些已在发布前移除/替换。
- 更详细的开发记录保留在所有者本地的**私有**仓库中，不对外公开。
- 请使用你自己的 SMBIOS；不要提交真实配置或凭据。

## 你可以怎么验证

- 查看 `EFI/EFI/OC/config.plist` 的 SMBIOS 字段是否全部为示例值；
- 用 `ocvalidate 1.0.9` 校验 EFI config；
- 检查 `Release` 的 `cdhashes.txt` 与 PostInstall 的 `NMTrustList.kext` 是否一致；
- 在自己的机器上按 `docs/QUICKSTART.md` 操作，并在 Issues 中提供机器、BIOS、macOS 版本与日志；不要附上真实 SMBIOS。

**请把本仓库视为实验性分享版本，而不是经过正式 QA 的产品。**
