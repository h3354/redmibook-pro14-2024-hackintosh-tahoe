# RedmiBook Pro 14 2024 (Core Ultra 5 125H / 7D55) — macOS 26 Tahoe EFI

[简体中文](README.md) | English

> 🤖 **This repository was generated and is maintained by an AI agent (DeepSeek Harness); the repository owner does not know how to program.** The owner defined the goal, rebooted the machine, and gave real-world feedback; the AI did the research, code, configuration, packaging, and documentation. The owner did not review every line. See [AI-GENERATED.md](AI-GENERATED.md).
>
> ✅ **Privacy:** no real SMBIOS serial, MLB, UUID or ROM, no owner username, home directory, MAC address, or device serial number is included. The `config.plist` SMBIOS values are **placeholders** — generate your own.
>
> 📌 **Earlier macOS 15 (Sequoia) project for the same laptop:** [TingFeng121/redmibook-pro14-2024-hackintosh-efi](https://github.com/TingFeng121/redmibook-pro14-2024-hackintosh-efi). This repository is the **macOS 26 Tahoe** counterpart for the same model. Its layout is inspired by that project, but the EFI and driver stack are Tahoe-specific.

A sharing repository for owners of the same laptop: a complete OpenCore EFI for macOS 26 Tahoe on the RedmiBook Pro 14 2024, plus a system-side installer that provides the full GPU acceleration, 120Hz and hardware video experience. **The author validated this on an already-installed system; a clean install from scratch has not been fully validated.** Please read "Known issues" first.

---

## Two things to know first

1. **Use the EFI and the PostInstall package together.**
   - `EFI/EFI` provides OpenCore and the kernel-injected drivers (XeGfx / NMTrust / FLMHHybridPM / IntelHybridCores / audio / networking / input, etc.).
   - **Full Metal acceleration, 60/120Hz refresh, the hardware cursor and hardware video require the `PostInstall` package** (system extensions, GPUBundles, video plugin, boot daemon). It is attached to [Releases](https://github.com/h3354/redmibook-pro14-2024-hackintosh-tahoe/releases) and is about 150MB uncompressed. **Copying only the EFI does not reproduce the complete GPU stack.**
2. **This is only for this laptop.** Target: **RedmiBook Pro 14 2024 (TM2307) / Core Ultra 5 125H / iGPU 8086:7D55 / 2880×1800 120Hz internal display**. Do not use it on other models or other macOS versions without adapting it.

**Status snapshot:** 2027-01-01 · macOS **26.7.5 (25G450)** · OpenCore **1.0.9** · SMBIOS spoof `MacBookPro16,2` · author's machine has 32GB RAM.

---

## Driver status

Status is based on the author's machine (32GB, macOS 26.7.5). Entries marked **[PostInstall]** require the system-side package.

### ✅ Working

| Device / feature | Driver / notes |
|---|---|
| iGPU display output, Metal | XeGfx stack (0.0.74; adapted from the bayernliga123 fork); **Metal 3**. Requires [PostInstall] |
| Internal panel 60/120Hz | 2880×1800 panel, reported as **1440×900 HiDPI @120Hz**; 60/120 switchable in Display settings. Requires [PostInstall] |
| Hardware cursor | `XIFBCursorReady=1`; WindowServer uses the hardware cursor. Requires [PostInstall] |
| Hardware video | H.264 / HEVC / AV1 (640×360, 1080p, 4K 8-bit; HEVC/AV1 1080p 10-bit — 11 test cases passed). VP9 untested. Requires [PostInstall] |
| Native AMFI + trust list | `NMTrust 1.0.2` + `NMTrustList`; no `amfi=0x80`, no AMFIPass. The EFI's NMTrust and the PostInstall trust list work together |
| CPU P/E scheduling / boost | `IntelHybridCores 0.5.2` (`hcpower=4,2 hcboost=8 -hctput`) + `FLMHHybridPM 0.5.0` (`-flmhpm flmhpmepp=0`) |
| Wi‑Fi | ForbiddenItlwm (connected to 802.11ac 5GHz in testing) |
| Bluetooth | IntelBluetoothFirmware + BlueToolFixup + BTLEAdvFixup (`-btleadv`) |
| Keyboard, USB, NVMe, battery | VoodooPS2 (keyboard only), RedmiXHCIPorts, NVMeFix, SMCBatteryManager |
| Safari / WebKit.GPU | Verified with `sample`/`vmmap`: WebKit.GPU maps the GPU libraries and builds nvmtl shader caches |
| Brightness keys | SSDT-PNLF + BrightnessKeys (key mapping depends on the keyboard/system settings) |

### 🟡 Partially working / known issues

| Device / feature | Notes |
|---|---|
| Internal audio | **Output works** (internal speaker; `SimpleHDA 1.0.3`). **The built-in microphone does not record at present**: macOS lists a 2ch input device, but `IntelSSTDMIC 1.0.11` does not take over the Tahoe input engine and recordings are silent (tested 2027-01-02). For voice input, use an external USB microphone or Sequoia; see [KNOWN-ISSUES](docs/KNOWN-ISSUES.md) |
| Touchpad | Basic pointer/click works. Two-finger scrolling is unreliable, three-finger swipe usually fails, and a physical left click sometimes drifts the cursor. Root cause identified as unstable Goodix GXTP7300 contact tracking (upstream fixes not merged). Keep `-vi2c-force-polling` |
| Settings secondary panes, Bilibili full-screen transitions | Visible frame drops, brief blur, and a stutter/misalignment when exiting full screen; Settings secondary panes are delayed. The author tested scheduler modes, lower resolution, 60Hz, CASyncFix and more; no real improvement was found |
| "Speaker silent after dictation/recording" | The earlier Sequoia EFI on AppleALC had this issue. Output is currently fine on Tahoe, but the built-in microphone cannot record, so this cannot be retested as before. See [KNOWN-ISSUES](docs/KNOWN-ISSUES.md) |

### ❌ Not supported

| Feature | Notes |
|---|---|
| System sleep / hibernation | **Not supported.** The firmware exposes only S4/S5 and macOS blocks sleep with `kPMPCIUnsupported` (Sleep Count 0 on the author's machine). Do not rely on system sleep; display sleep is fine |

### ❓ Not tested

| Feature | Notes |
|---|---|
| HDMI / external display | No external display was available; untested — do not assume it works |
| VP9 hardware decoding | No sample available; untested |
| AirDrop / Handoff / Universal Clipboard | Untested (BTLEAdvFixup is loaded) |
| Camera / USB4 / Thunderbolt | Only basic USB enumeration was observed; no full validation |
| iServices (iMessage / FaceTime / iCloud) | Requires your own valid SMBIOS; on 2027-01-02 the author tested Apple Account sign-in with a real SMBIOS and it failed ("Verification Failed — An unknown error occurred", system log `AKAuthenticationServerError -20970`); unresolved. Do not expect iCloud/iMessage to work; see [KNOWN-ISSUES](docs/KNOWN-ISSUES.md) |
| Clean install from scratch | **Not fully validated.** This repository comes from the author's running system; keep a backup and a rescue disk |
| Long-term stability | A 30-minute soak (mtlprobe/vttest 60/60) and an 11-case video matrix passed; no multi-day stress test |

For the full symptom descriptions, what was tried and why, see [docs/KNOWN-ISSUES.md](docs/KNOWN-ISSUES.md).

---

## What is in this repository

| Path | Content |
|---|---|
| `EFI/EFI/` | **Complete OpenCore 1.0.9 EFI** (`BOOT/BOOTx64.efi` + `OC/`). Copy the inner `EFI` folder to the root of the EFI system partition |
| `PostInstall/` | Documentation and download instructions for the system-side package (the package itself is in Releases) |
| `docs/QUICKSTART.md` | Installation outline and SMBIOS generation |
| `docs/KNOWN-ISSUES.md` | Known issues and unverified items |
| `NOTICE.md`, `licenses/` | Third-party sources, licenses and modification notes |
| `AI-GENERATED.md` | AI involvement statement |
| `CHANGELOG.md` | Version history |
| `LICENSE` | MIT license for original content (third-party components excepted) |

### What the EFI contains

- `EFI/EFI/OC/Kexts/`: 22 top-level kexts, including `XeGfx.kext 0.0.74`, `NMTrust.kext 1.0.2`, `FLMHHybridPM.kext 0.5.0`, `IntelHybridCores.kext 0.5.2`, `Lilu 1.7.2`, `VirtualSMC 1.3.8`, `SimpleHDA 1.0.3`, `IntelSSTDMIC 1.0.11`, VoodooI2C 2.9.1 / VoodooI2CHID 1.0.5, ForbiddenItlwm-Tahoe, BTLEAdvFixup-Tahoe, IntelBluetoothFirmware, etc. On 2027-01-02 the Sequoia-only/disabled `AppleALC` and the non-Tahoe `BTLEAdvFixup`/`ForbiddenItlwm` were removed (`CASyncFix` and `AMFIPass` had been removed earlier).
- `EFI/EFI/OC/ACPI/`: 9 ACPI files (Redmi-specific DSDT/SSDT pieces included).
- `EFI/EFI/OC/Drivers/`: OpenRuntime / HfsPlus / OpenCanopy; `Tools/`: NativeWindows / OpenShell.
- `EFI/EFI/OC/Resources/`: OpenCanopy theme resources.
- `config.plist`: **the four SMBIOS fields are placeholders** (`SystemProductName=MacBookPro16,2`). The author removed `CASyncFix` (unused, and its upstream declares no license) and `AMFIPass` (unused), plus on 2027-01-02 the Sequoia-only `AppleALC` and non-Tahoe `BTLEAdvFixup`/`ForbiddenItlwm`; the `amfi=0x80` and `casync*` boot arguments were removed too.
- Compared with the author's EFI after the 2027-01-02 cleanup, the shared EFI differs only in the placeholder SMBIOS; all other boot-args, kext list and order, ACPI and resources are unchanged.

### What PostInstall (Releases) contains

`XeGfx-PostInstall-v0.1.0.zip` extracts to:

- `Extensions/`: `XeGfxIntelFB 0.9.71`, `XeGfxAccel 0.9.36`, `XeGfxAGDC 0.1.6`, `NMTrustList 1.0.0`;
- `GPUBundles/`: `NVMTLDriver.bundle`, `XeVADriver.bundle`, `nvmtl/` (about 151MB; Vulkan/Metal userland libraries and a prewarmed cache);
- `Video/Plug-Ins/XeVEnc.bundle`;
- `boot-daemon/`: `/Library/XeGfx/xegfx-boot.sh` and the LaunchDaemon plist;
- `install.sh` / `Install.command`, `cdhashes.txt`, `licenses/`, and a README.

Because of its size, it is **not stored in Git**; it is attached to a GitHub Release. This is one difference from the macOS 15 project (which contains only the EFI); this repository also provides the full acceleration stack as a package. See [PostInstall/README.md](PostInstall/README.md).

---

## Download

1. **EFI:** use `Code → Download ZIP` or clone this repository; the EFI is under `EFI/EFI`. You can also download the Release asset [EFI-v0.1.0.zip](https://github.com/h3354/redmibook-pro14-2024-hackintosh-tahoe/releases/download/v0.1.0/EFI-v0.1.0.zip) (63,756,556 bytes; SHA-256 `d3ef3ddd7db7acbb18791798ff1d9ba02c5ed5b497734958f34a923c6bc7a2ce`): it extracts to `EFI/` (`BOOT/`, `OC/`), which you copy to the root of the EFI partition. Its contents are identical to `EFI/EFI` in the repository. In either case, replace the example SMBIOS with your own before use.
2. **PostInstall:** open [Releases](https://github.com/h3354/redmibook-pro14-2024-hackintosh-tahoe/releases) and download `XeGfx-PostInstall-v0.1.0.zip` (58,992,750 bytes; SHA-256 `2556f8a2dcbcf0b86108e0571e2c334ac78ffbe85cba2bced4c11e6a1ff79f43`).
3. Detailed steps: [docs/QUICKSTART.md](docs/QUICKSTART.md).

---

## Quick start (outline)

1. **Confirm the model:** RedmiBook Pro 14 2024 (TM2307) / Core Ultra 5 125H / iGPU `8086:7D55`. Back up your data and prepare a rescue disk or fallback system.
2. **Prepare a macOS 26 installer:** this repository **does not contain macOS or the installer**. Create a bootable USB from your own legally obtained macOS 26 installer (see [docs/QUICKSTART.md](docs/QUICKSTART.md)).
3. **Copy the EFI:** put `BOOT/` and `OC/` from this repository's `EFI/EFI` into the `EFI/` root of the ESP (so the result is `/EFI/BOOT` and `/EFI/OC`).
4. **Generate your own SMBIOS:** use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) to generate Serial / MLB / SystemUUID / ROM for `MacBookPro16,2`, and fill them into `PlatformInfo > Generic` in `EFI/EFI/OC/config.plist`. **Do not use the example values to sign in to iCloud/iMessage, and never share your real values.**
5. **Boot and install:** the AMI firmware ignores `bless`; use the firmware boot menu and choose `UEFI: <USB>` to enter OpenCore. `Timeout=0` — select the target volume/installer manually.
6. **Install PostInstall:** after macOS boots, extract the Release package and run `Install.command` (or `sudo /bin/bash install.sh`), then **reboot**. WindowServer may restart once after login — that is the boot daemon switching to the Metal compositor.
7. **Verify:** see "Verify" below or [docs/KNOWN-ISSUES.md](docs/KNOWN-ISSUES.md).

> If installation fails or the system will not boot: use another system/rescue disk to restore your EFI backup. Do not stack more changes while the system is already broken.

---

## SMBIOS and iServices (important)

- The SMBIOS fields in `config.plist` are **placeholder examples**, only present so the file can be validated. They cannot be used for iCloud/iMessage and do not belong to any real machine.
- Generate your own SMBIOS for `MacBookPro16,2`, keep it private, and never upload real Serial/MLB/UUID/ROM.
- The system works without iServices; generate an SMBIOS only when you want iMessage/FaceTime, and follow Apple's terms and personal-use limits.

---

## boot-args and security settings

Boot-args in the shared EFI:

```text
ps2kbdonly=1 itlwm_he=1 -btleadv ipc_control_port_options=0 -sstdmiclayout=7 -sstdmicgain=400 -vi2c-force-polling revcpu=1 hcpower=4,2 hcboost=8 -hctput -flmhpm flmhpmepp=0
```

| Argument | Component | Purpose |
|---|---|---|
| `ps2kbdonly=1` | VoodooPS2 | PS/2 keyboard only; touchpad uses I2C |
| `itlwm_he=1` | ForbiddenItlwm | Wi‑Fi driver option |
| `-btleadv` | BTLEAdvFixup | Bluetooth LE advertising fix switch |
| `ipc_control_port_options=0` | system IPC | carried over from the earlier setup |
| `-sstdmiclayout=7` / `-sstdmicgain=400` | IntelSSTDMIC | internal 4-mic array layout and gain |
| `-vi2c-force-polling` | VoodooI2C | forces I2C HID polling; **required by the touchpad**, may not enumerate without it |
| `revcpu=1` | RestrictEvents | CPU name/model spoof |
| `hcpower=4,2` / `hcboost=8` / `-hctput` | IntelHybridCores | battery mode 4, AC mode 2, throughput mode |
| `-flmhpm` / `flmhpmepp=0` | FLMHHybridPM | enable; AC EPP=0 |
| `-casyncoff`, `casync*` | — | **removed** (CASyncFix is not part of this build) |
| `-amfi*` | — | native AMFI + NMTrust; **no** `amfi=0x80` / AMFIPass |

Other settings: `csr-active-config=0x0a43`, `SecureBootModel=Disabled`, `Vault=Optional`.

---

## Verify

After rebooting and letting the boot daemon finish:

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

Typical values on the author's machine: `xegfx_stage=7`, `agdc=1`, `nvaccelfb=1`, `nvaccel_iop=1`, `xeflip=1`, `panel_hz=120`, `nmtrust_hashes=9`, `nmtrust_routed=2`, `nmtrust_elsewhere=0`, `iop_fail=0`, `lock_wait=0`, `XIFBCursorReady=1`, `NVRMFlipWaitUs=10416`, `IOFBCurrentPixelClock=696767349`; display 2880×1800 / 1440×900 @120Hz / Metal 3; the boot log ends with `=== XEGFX_BOOT_ARMED`. Your results may differ with installation state.

---

## Usage notes

1. **AMI firmware ignores `bless`/Apple boot variables:** use the firmware boot menu and choose `UEFI: <disk>` (OpenCore); the same applies when switching disks.
2. After changing the EFI, prefer a **cold boot** (shut down, then power on); a warm reboot may occasionally leave an I2C device unenumerated.
3. If the touchpad stops working, first check that `-vi2c-force-polling` is present in boot-args.
4. After working in Recovery, re-check `config.plist` (boot-args, ACPI and Kexts list can be reverted).
5. If booting fails repeatedly, the boot daemon stops trying the GPU after a few failures and records the count in `/Library/XeGfx/bootguard/fails`; fix the problem, remove `fails` and `pending`, and reboot to retry.
6. Experimental non-native GPU stack: back up before any system update or EFI change. The AppleALC and non-Tahoe BT/Wi‑Fi kexts in `config.plist` are kept for Sequoia compatibility and are disabled on Tahoe by `MaxKernel`; do not mix them up.

---

## Related projects and credits

- **Earlier macOS 15 EFI for the same model:** [TingFeng121/redmibook-pro14-2024-hackintosh-efi](https://github.com/TingFeng121/redmibook-pro14-2024-hackintosh-efi). This repository's layout and several ACPI / USB port-map files come from or reference that project (the Tahoe USB keys were added by this project); thanks to its author.
- **XeGfx / NMTrust:** [bayernliga123/xegfx-thinkbook14plus-mtl-125h](https://github.com/bayernliga123/xegfx-thinkbook14plus-mtl-125h) (fork r115), upstream [watchthelight-labs/WTLIntelGfx](https://github.com/watchthelight-labs/WTLIntelGfx); BSD-2-Clause.
- **FLMHHybridPM:** [blackrion/hackintosh-matebook14-tahoe](https://github.com/blackrion/hackintosh-matebook14-tahoe); BSD-2-Clause; this project disables Huawei WMI1 paths.
- **IntelHybridCores:** [rodgod-rr/IntelHybridCores](https://github.com/rodgod-rr/IntelHybridCores); MIT.
- **OpenCorePkg, Lilu, VirtualSMC, AppleALC, NVMeFix, UEFIGraphicsFB, VoodooPS2, VoodooI2C/VoodooI2CHID/VoodooInput, BrightnessKeys, RestrictEvents, IntelBluetoothFirmware, BrcmPatchRAM, ForbiddenItlwm, OpenUSB4, SimpleHDA, IntelSSTDMIC**, etc.: see [NOTICE.md](NOTICE.md) and `licenses/`.
- GPU userland includes Mesa, libdrm, Vulkan Loader and LLVM; their licenses are in `licenses/` and inside the PostInstall package.

---

## License

- **Original** documentation, scripts and installer code in this repository are **MIT licensed** (see [LICENSE](LICENSE)); the license does not cover third-party components.
- Third-party kexts, ACPI files and libraries retain their own licenses; some upstream projects do not declare a license (see [NOTICE.md](NOTICE.md)). If you believe a file should not be redistributed, please open an issue and we will address it.
- No Apple system files or macOS installers are included. Apple, macOS and MacBook Pro are trademarks of Apple Inc.; Xiaomi and RedmiBook are trademarks of Xiaomi. This project is not affiliated with either company.

> ⚠️ **Disclaimer:** this is a personal, experimental Hackintosh project provided as-is. It is not guaranteed to work on every unit of the same model, and it may prevent booting or cause data loss. Back up before use. The author and the AI are not liable for any loss caused by using this repository.
