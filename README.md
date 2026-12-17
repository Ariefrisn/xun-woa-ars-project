<div align="center">

# ARS PROJECT WOA — Xiaomi Redmi Pad SE (`xun`)

**Windows 11 on ARM64 + Android Dual-Boot Studio, Firmware, Recovery, Boot Picker & Drivers**  
Qualcomm Snapdragon 680 (`SM6225` / *khaje*, Wi-Fi only `apq`, eMMC `4 / 6 / 8 GB` RAM, `64 / 128 / 256 GB` Storage)

[![Build Drivers](https://github.com/Ariefrisn/xun-woa-ars-project/actions/workflows/build.yml/badge.svg)](https://github.com/Ariefrisn/xun-woa-ars-project/actions/workflows/build.yml)
[![Build Mesa UMD](https://github.com/Ariefrisn/xun-woa-ars-project/actions/workflows/mesa.yml/badge.svg)](https://github.com/Ariefrisn/xun-woa-ars-project/actions/workflows/mesa.yml)

[Download (SourceForge)](https://sourceforge.net/projects/xun-ars-project/files/WOA/) • [Mirror (Google Drive)](https://drive.google.com/drive/folders/1m13WbjLy6Z-Ka5Q9-sRcMu7M5gwhhDEi?usp=sharing) • [GitHub Releases](https://github.com/Ariefrisn/xun-woa-ars-project/releases) • [Install Guide](#all-in-one-dual-boot-installation-guide) • [Compatibility](#hardware--driver-compatibility) • [FAQ & Troubleshooting](#faq--troubleshooting-common-installation-errors) • [Changelog](CHANGELOG.md)

</div>

---

## Downloads

### 1. All-in-One Windows 11 Dual-Boot GUI Studio (Recommended)

> **Official Download Mirrors:**  
> - **SourceForge (Primary):** [https://sourceforge.net/projects/xun-ars-project/files/WOA/](https://sourceforge.net/projects/xun-ars-project/files/WOA/)  
> - **Google Drive (Alternative Mirror):** [https://drive.google.com/drive/folders/1m13WbjLy6Z-Ka5Q9-sRcMu7M5gwhhDEi?usp=sharing](https://drive.google.com/drive/folders/1m13WbjLy6Z-Ka5Q9-sRcMu7M5gwhhDEi?usp=sharing)

| Package | Size | Purpose | SHA-256 |
|---|---|---|---|
| **`ARS-PROJECT-WOA-XUN-V1.7z.001`** *(Part 1 of 2)* | **4.30 GiB** (`4.61 GB`) | **Complete All-in-One Installer — Part 1** *(safely under SourceForge's 5 GB limit; download both `.001` & `.002` into the same folder, then right-click `.7z.001` → **Extract Here** with 7-Zip or WinRAR)* | `01e7ac07a9116d5e3ac249bbef81e36c46780c71155c609d65546d6ec833a067` |
| **`ARS-PROJECT-WOA-XUN-V1.7z.002`** *(Part 2 of 2)* | **3.87 GiB** (`4.15 GB`) | **Complete All-in-One Installer — Part 2** *(contains remaining files; non-solid LZMA2, 199 independent CRC-verified blocks — verified by full physical extraction)* | `930889bbe5889c3553031ed5c3ce4dc32b05cb8867ae7f78e333754512dbb9fb` |
| **`ARS-PROJECT-WOA-XUN-V1-HOTFIX-EXE-SCRIPTS.zip`** *(optional)* | **4.05 MB** | **Update Patch Only** for users who already extracted an earlier build — extract & replace into your existing `ARS-PROJECT-WOA-XUN-V1/` folder | `6bc89cd624a6637790e6c20a55f1df481617f2fa80256103e5702ea9ab5803f4` |

> **How to Extract (Zero-Corruption Rule):** Download **both** `ARS-PROJECT-WOA-XUN-V1.7z.001` and `ARS-PROJECT-WOA-XUN-V1.7z.002` into the **same folder** (NTFS drive with 25 GB+ free), verify SHA-256 if download was interrupted, then right-click **`ARS-PROJECT-WOA-XUN-V1.7z.001`** → **7-Zip / WinRAR → Extract Here**. *(Do NOT use Windows Explorer's built-in "Extract All" on multi-part archives.)*

### 2. Standalone Firmware, Recovery & Driver Builds (GitHub)
- **UEFI + Recovery + Boot Picker Binaries:** Available on **[GitHub Releases](https://github.com/Ariefrisn/xun-woa-ars-project/releases)**:
  - `pbrp-4.0-xun-ars-v4-PERFECT.img` — PBRP 4.0 ARS v4 PERFECT Recovery (working `boot-hal-1-2` slot switching, `hwservicemanager`, ConfigFS UMS `mass_storage.0`, `sgdisk`/`mkfs.fat`/`parted`/`awk`, 3-panel touch)
  - `Mu-xun-v4.img` — Recompiled `Mu-Silicium` UEFI (`boot_a` Header v4)
  - `vbmeta_disabled.img` — AVB-disabled `vbmeta` (`flags=0x03`, required so ABL boots modified `boot_a`/`recovery`)
  - `XunDualBoot-BOOTAA64.efi` — Prebuilt Silver Frost 2x2 boot manager
- **Signed Driver Bundle & Mesa UMD:** Download from **[GitHub Actions](https://github.com/Ariefrisn/xun-woa-ars-project/actions)** (`XunBundle-arm64` + `xungpu-umd-arm64`).

---

## All-in-One Dual-Boot Installation Guide

### Prerequisites & Mandatory Rules
1. **Unlocked Bootloader:** Your Xiaomi Redmi Pad SE (`xun`) bootloader must be unlocked (`fastboot getvar unlocked` = `yes`).
2. **Start with Bundled LineageOS 24 Base (Slot B) + PBRP v4 PERFECT:** Stock HyperOS/MIUI kernels and AVB `vbmeta` vary across regions and can cause PBRP to bounce back to Fastboot. Always run **Step 3 (`Install LOS24 Slot B -> PBRP`)** first so Dual-Boot installs cleanly. Once Windows 11 is safely installed on **Slot A**, you are free to flash any other Custom ROM onto **Slot B** via PBRP anytime without touching Windows.
3. **Backup Your Data:** Installing LineageOS 24 base and repartitioning `userdata` **erases all Android data and apps**. Back up important files first.
4. **PC Requirements:** Windows 10/11 PC with **20 GB+ free disk space**, direct USB-A port, and Administrator privileges.

### 6-Step Studio Flow (`ARS-PROJECT-WOA-XUN-V1.exe`)
1. **Extract** `ARS-PROJECT-WOA-XUN-V1.zip` to a clean folder (e.g. `D:\ARS-PROJECT-WOA-XUN-V1\`).
2. Right-click **`ARS-PROJECT-WOA-XUN-V1.exe`** → **Run as administrator**.
3. Follow the **6-step guided wizard**:
   - **Step 1 — PC Drivers & Tools:** Confirm all cards are green; click **Install Required USB Drivers** if needed.
   - **Step 2 — Connect Tablet:** Boot tablet to **Fastboot Mode** (`Vol- + Power`) or **PBRP Recovery** (`Vol+ + Power`) and connect USB.
   - **Step 3 — Install LOS24 Base → PBRP:** Click **Install LOS24 (Slot B) → Enter PBRP**. It flashes LineageOS 24 to Slot B + `PBRP v4 PERFECT` and boots **directly into PBRP Recovery** (skipping Android first boot). *(Users already running LOS24 can skip directly to Step 4.)*
   - **Step 4 — PBRP & Panel Check:** Studio verifies recovery tools (`UMS`, `sgdisk`, `mkfs.fat`) and auto-detects your display/touch panel (**Huaxing FT8203**, **BOE FT8203**, or **Tianma Novatek NT36532**).
   - **Step 5 — Partition & Windows Image:** Choose your Windows partition size (`32–90 GB`), backup folder, and use the bundled `install.esd` (or select a custom Windows 11 ARM64 `.esd`/`.wim`/`.iso`).
   - **Step 6 — Install Dual-Boot:** Studio automatically creates GPT partitions, formats NTFS, applies Windows 11 via DISM, syncs unit vendor firmware + BOE-aware `XunTouch.sys`, generates & patches tablet GPT GUIDs in BCD, populates `ESP` (`BOOTAA64.EFI` + `BCD`), flashes & SHA-256-verifies `boot_a`/`recovery_a/b`/`vbmeta_a/b`, and activates Slot A.
4. **Mandatory First Android Boot Step (After Windows Setup):**
   - When you want to boot into **LineageOS 24 / Android (Slot B)** for the first time after GPT repartitioning, boot into **PBRP Recovery** (`Vol+ + Power`) → **Wipe → Format Data** → type **`yes`** → **Reboot System**. *(Windows 11 on `win`/`esp` is completely untouched.)*

### Dual-Boot Controls (`XunDualBoot` Boot Picker)

| Button | Action |
|---|---|
| **Volume Up / Down** | Move highlight (`Windows 11`, `Android Slot B`, `USB Storage (UMS)`, `Power Off`) |
| **Power Button** | Confirm selection |

---

## What Is Included in This Repository

| Component | Path | Description |
|---|---|---|
| **Windows 11 ARM64 Drivers** | [`drivers/`](drivers/) | 15 KMDF/UMDF/WDDM/ACX kernel drivers (`XunGpuW`, `XunTouch`, `XunWifi`, `XunBluetooth`, `XunAudio`, `XunSpeaker`, `XunButtons`, `XunBattery`, `XunBacklight`, `XunDisplay`, `XunCpu`, `XunRpm`, `XunUsb`, `XunModem`, `XunGpu`) |
| **Mesa Freedreno UMD** | [`mesa-overlay/`](mesa-overlay/) | Adreno 610 user-mode D3D10/D3D11 overlay (`xungpu_d3d10.dll`) built via `.github/workflows/mesa.yml` |
| **Mu-Silicium UEFI + ACPI** | [`efi/`](efi/) | `xunPkg`, `SimpleFbDxe` (180° landscape rotation), `MassStorage`, `DivarPkg`, `DSDT.dsl`, `build_uefi.py`, `pack_v4_uefi.py` (`Mu-xun-v4.img`) |
| **XunDualBoot Picker** | [`efi/XunDualBoot/`](efi/XunDualBoot/) | Standalone UEFI `BOOTAA64.EFI` (**Silver Frost 2x2** UI: Windows 11, Android Slot B, UMS Mode, Power Off) |
| **PBRP v4 PERFECT & Scripts** | [`recovery/`](recovery/) | Docs & dynamic recovery scripts (`xun_partition.sh`, `xun_probe_hw.sh`, `pbrp_ums_enable.sh`, `unattend.xml`) for `PBRP 4.0 ARS v4 PERFECT` |
| **Deploy & Diag Toolkit** | [`tools/deploy/`](tools/deploy/) | Offline injector (`inject-pbrp-ums.ps1`), `install.cmd`, `ARS-XUN-Toolkit.ps1`, `xun-boot.ps1`, log/conflict checkers |

---

## Hardware & Driver Compatibility

Honest live status verified on **Xiaomi Redmi Pad SE (`xun`)**:

| Subsystem | Driver / Component | Status | Technical Notes |
|---|---|---|---|
| **UEFI & Dual-Boot** | `Mu-xun-v4.img` + `XunDualBoot.efi` | **Working** | Dynamic RAM (`4/6/8 GB`) & storage (`64/128/256 GB`), 180° landscape `SimpleFbDxe`, clean Slot A/B switching without live GPT corruption |
| **Custom Recovery** | `PBRP 4.0 ARS v4 PERFECT` (LOS24 base) | **Working** | Full `boot-hal-1-2` + `hwservicemanager` slot control, UMS gadget, all partition CLI tools, 3-panel touch |
| **Display & Adreno 610 GPU** | `XunGpuW` + `xungpu_d3d10.dll` + `XunDisplay` | **Working** | `1200x1920@90Hz` & 60Hz, 180° hardware flip (`disp.noflip` override), direct scanout + Mesa Freedreno D3D, `KTZ8866` backlight |
| **Backlight** | `XunBacklight` / `XunGpuW` | **Working** | `KTZ8866@0x11` on `QUP0 SE1`, `xun_qup_lock.h` synchronization, `bl.dcs` fallback |
| **Touch (Huaxing `42_03_0c`)** | `XunTouch` | **Working** | FocalTech `FT8203` SPI (`QUP0 SE0`), 2ms poll, wake-on-touch, 180° flip (`touch.noflip` override), unit `/vendor/firmware` |
| **Touch (BOE `35_03_0b`)** | `XunTouch` (BOE-aware) | **Working** | Studio auto-syncs `C:\xun\panel.txt`, locks `focaltech_ts_fw_boe_ft8203.bin`, clears stale offline HID `LinearityData`, and updates `XunTouch.sys` |
| **Touch (Tianma `36_02_0a`)** | Novatek `NVT-ts-spi` (`m84_36_02_0a`) | **Not Working (Mouse Only in v1)** | Display, GPU, Wi-Fi, Audio & Battery boot fine; **touch input is not implemented yet** (connect a USB OTG or Bluetooth mouse) |
| **Buttons, Hall Cover & Auto-Rotate** | `XunButtons` + `XunAudio` | **Working** | Power (`Win+L` + panel off / shutdown), Volume Up/Down, Hall lid switch (`hall.off` override), HID 3D Accelerometer Auto-Rotate |
| **Battery & Charging Gauge** | `XunBattery` | **Working** | `SC89890H` + `SC2150` + `WUSB3801` + `SH366101` (`QUP0 SE1/SE2`), 8000 mAh reporting |
| **Wi-Fi (`WCN3990`)** | `XunWifi` (`v0.32`) | **Working** | Active 22ch non-DFS scan + WPA2 + warm-restart MPSS retry *(mutually exclusive with `XunModem`)* |
| **Bluetooth (`WCN3990`)** | `XunBluetooth` (`v0.34`) | **Working** | UART H4/IBS (`921600` baud fallback), Windows Settings pairing & TWS audio |
| **Audio & Speakers** | `XunAudio` + `XunSpeaker` (`v0.38`) | **Working (WIP tuning)** | ADSP PAS boot, `WCD937x` + `FS1815`/`sia81xx` runtime amp detection; unit-to-unit amp variance still monitored |
| **CPU & RPM** | `XunCpu` + `XunRpm` | **Working** | SoC clocks and RPM GLINK requests |
| **USB Host / OTG** | `XunUsb` (`v0.1` LowerFilter) | **Working** | DWC3 Host + Femto PHY bring-up verified on hardware (USB mouse/keyboard/storage/hubs via Type-C OTG) |
| **MicroSD Slot (`SDC2`)** | Inbox SD via `DSDT.dsl` (`QCOM2466`) | **Untested / Limited** | Resource node defined in ACPI; card stability depends on inbox SD driver & unit |
| **Sleep (`S0ix`), Cameras & HW Video Codec** | — | **Not Working / Unimplemented** | Short power press turns panel off + locks PC (`Win+L`); no deep `S0ix`, no Camera ISP, no Venus HW decode/encode |

> See [`CHANGELOG.md`](CHANGELOG.md) for the full commit-by-commit changelog and known issues.

---

## FAQ & Troubleshooting (Common Installation Errors)

### 1. `Copy-Item : The process cannot access the file 'S:\EFI\Microsoft\Boot\BCD' because it is being used by another process`
- **Cause:** An older installer build accidentally matched your host PC's internal Disk 0 EFI partition (`ESP`) and mounted it as drive `S:`, then failed because Windows locks its own live BCD.
- **Solution:**
  - **Fixed automatically** in the latest `ARS-PROJECT-WOA-XUN-V1.exe` (it automatically detects & detaches any leaked internal host EFI drive letter on startup and strictly blocks all non-USB disks).
  - If you ever need to clean it manually: open Command Prompt as Administrator → run `mountvol S: /D` → restart the installer.

### 2. `Hmmm... can't reach this page` / `localhost refused to connect`
- **Cause:** Caused by an older cross-compiled test binary built without embedded frontend assets.
- **Solution:** Download the latest `ARS-PROJECT-WOA-XUN-V1.zip` (or `ARS-PROJECT-WOA-XUN-V1-HOTFIX-EXE-SCRIPTS.zip`) from **[SourceForge](https://sourceforge.net/projects/xun-ars-project/files/WOA/)**. The official native Windows binary embeds all UI assets directly inside the `.exe` and runs 100% offline.

### 3. Tablet stuck in Fastboot or refuses to boot PBRP Recovery
- **Cause:** Stock HyperOS/MIUI kernel mismatch, active AVB (`vbmeta`) verification, or active slot is still `Slot A` while `boot_a` holds UEFI.
- **Solution:** Run **Step 3: Install LOS24 (Slot B) → Enter PBRP** inside `ARS-PROJECT-WOA-XUN-V1.exe`. This flashes matching LOS24 Slot-B images, disables AVB (`vbmeta`), activates Slot B, and boots directly into **PBRP v4 PERFECT**.

### 4. Tablet not detected in Fastboot or `fastbootd` (yellow exclamation mark in Device Manager)
- **Solution:**
  1. In Step 1 of `ARS-PROJECT-WOA-XUN-V1.exe`, click **Install Required USB Drivers**.
  2. If `fastbootd` (userspace fastboot) shows a yellow warning icon during LOS24 flashing: open **Device Manager** → right-click **Android** → **Update driver** → **Browse my computer** → select `assets\usb_driver\` → **Android Bootloader Interface**.
  3. Connect directly to a rear motherboard USB-A port (avoid loose hubs or damaged cables).

### 5. UMS drive (`WIN11` or `ESP`) does not appear on Windows PC
- **Solution:**
  1. Wait ~20 seconds — Studio automatically runs `Update-HostStorageCache`, `mountvol`, `Set-Partition`, and `diskpart assign` strictly on USB/Removable volumes (including naked FAT32 superfloppies).
  2. If the pause dialog appears: check your USB cable, or on PBRP tap **Mount → Disable MTP → Mount USB Storage**, then click **Re-scan Drives** or **Retry Auto-UMS**.
  3. If a USB glitch occurs during Step 8 (ESP copy), click **Retry ESP Copy (Keep Windows Install)** — your finished 10-minute Windows 11 DISM deployment is preserved without starting over.

### 6. Android (LineageOS 24 on Slot B) bootloops or asks for encryption password after partitioning
- **Cause:** Shrinking `userdata` GPT sectors invalidates the previous Android FBE/metadata layout.
- **Solution:** Hold **Volume Up + Power** to enter **PBRP Recovery** → tap **Wipe → Format Data** → type **`yes`** → **Reboot System**. *(Windows 11 on Slot A is untouched.)*

### 7. Touchscreen inverted/erratic on BOE panel, or no touch on Tianma Novatek panel
- **BOE (`35_03_0b`):** Studio automatically installs the BOE-aware `XunTouch.sys`, locks `focaltech_ts_fw_boe_ft8203.bin`, and clears stale offline HID `LinearityData`. If touch ever drifts later inside Windows, right-click **`Fix-BOE-Touch.cmd`** on the Desktop → **Run as administrator** → reboot.
- **Huaxing CSOT (`42_03_0c`):** Native touch works out-of-the-box; do **not** run the BOE fix (it includes an automatic guard that protects Huaxing).
- **Tianma Novatek (`36_02_0a`):** Display, GPU, Wi-Fi, Audio & Battery work; connect a **USB OTG or Bluetooth mouse** for input on v1.

### 8. Windows Blue Recovery Screen (`0xc000000e` / `winload.efi` error)
- **Cause:** USB cable unplugged before disk flush completed, or mismatched BCD GPT GUIDs.
- **Solution:** Enter **USB Storage (UMS)** in `XunDualBoot` (or PBRP) → open `ARS-PROJECT-WOA-XUN-V1.exe` → sidebar **UMS Driver & Boot Check** → **Repair ESP & DualBoot** (or run **`Fix-ESP-Boot.cmd`** as Administrator — zero Windows data loss).

### 9. Installer window is blank on old Windows 10 PCs, or tablet fell into Qualcomm EDL `9008`
- **Blank Window (Missing WebView2):** Install **Microsoft Edge WebView2 Runtime** (Evergreen Bootstrapper) once, or run the bundled PowerShell CLI fallback **`assets\installer\Setup.bat`** as Administrator.
- **Qualcomm EDL `9008` (`VID_05C6&PID_9008`):** Studio automatically detects EDL mode and guides you to rescue cleanly on Linux (Live USB) via [`bkerler/edl`](https://github.com/bkerler/edl) using your stock `xun` fastboot ROM (`prog_firehose_ddr.elf` + `rawprogram`/`patch0` XML).

---

## Quick Recompile & Manual Dual-Boot Guide

Full instructions for compiling drivers, `Mu-Silicium` UEFI (`Mu-xun-v4.img`), `XunDualBoot.efi`, flashing `PBRP v4 PERFECT` + `vbmeta_disabled.img`, and manually deploying Windows 11 ARM64 over PBRP UMS:

- **[`docs/BUILD_AND_INSTALL.md`](docs/BUILD_AND_INSTALL.md)** — Complete build, recompile & manual installation walkthrough
- **[`efi/README.md`](efi/README.md)** — EDK2 `Mu-Silicium` + `DSDT.dsl` + `XunDualBoot` build details
- **[`recovery/README.md`](recovery/README.md)** — `PBRP 4.0 ARS v4 PERFECT` details, VINTF slot fix, and `vbmeta_disabled.img` usage

### Dual-Boot Slot A / Slot B Summary

| Slot | OS | Kernel / Recovery | Notes |
|---|---|---|---|
| **Slot A (`_a`)** | **Windows 11 ARM64** | `boot_a` = `Mu-xun-v4.img` | `XunDualBoot` (`BOOTAA64.EFI`) boots Windows by default |
| **Slot B (`_b`)** | **Android (LOS24 / Custom ROM) + PBRP v4** | `recovery_a/b` = `PBRP v4 PERFECT` | First Android boot requires **PBRP → Wipe → Format Data → `yes`**. You can flash any Custom ROM onto Slot B anytime after Windows is installed. |

---

## Credits & Acknowledgments

Big thanks to the developers and open-source projects that made Redmi Pad SE (`xun`) Windows on ARM possible:

- **[Project-Silicium (`Mu-Silicium` & `Silicium-ACPI`)](https://github.com/Project-Silicium/Mu-Silicium)** — Snapdragon 680 (`SM6225` / `DivarPkg`) EDK2 UEFI & ACPI foundation
- **[PitchBlack Recovery Project (PBRP)](https://pitchblackrecovery.com/) & [TWRP](https://twrp.me/)** — Custom Recovery foundation (`pbrp-4.0-xun-ars-v4-PERFECT`)
- **[KernelZero123 (`UEFI-xun` & `UniXNU-xun`)](https://github.com/KernelZero123/UEFI-xun)** — Initial `xunPkg` / `SimpleFbRotate` & hardware bring-up notes
- **[MakrSas (`topaz-woa`)](https://github.com/MakrSas/topaz-woa)** — SM6225 driver porting patterns, `mu-fat-fixes.patch`, DWC3 & ACPI references
- **[ntdevlabs (`exynos9810-woa`)](https://github.com/ntdevlabs/exynos9810-woa)** — WinRE boot menu design inspiration & `S9WoA Sans` / Selawik typography (`NOTICE.md`)
- **[max8rr8 (`mesa` `viogpu_win`)](https://gitlab.freedesktop.org/max8rr8/mesa/-/tree/viogpu_win) & Freedreno/Mesa** — User-mode `d3d10umd` + Freedreno WDDM Adreno 610 driver base (`xungpu_d3d10.dll`)
- **[WOA-Project (`UEFIReader`)](https://github.com/WOA-Project/UEFIReader)**, **[herobuxx (`mi_driver`)](https://github.com/herobuxx/mi_driver)**, & **[bkerler (`edl`)](https://github.com/bkerler/edl)** — UEFI extraction, USB drivers, and Linux no-auth EDL `9008` rescue
- **Xiaomi Redmi Pad SE (`xun`) WOA & Custom ROM Community** — Unit testing, panel reports, and firmware dumps

## Support ARS Project

If this project helped you:
- **Ko-fi (Global):** https://ko-fi.com/arsproject
- **Trakteer (Indonesia):** https://trakteer.id/arief_risnandar
