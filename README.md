# Dell Precision 5570 — macOS Tahoe 26.7.3 on Intel Iris Xe (0x46A6)

Working OpenCore EFI for the **Dell Precision 5570** (Alder Lake-H). The internal eDP panel runs fully accelerated — Metal 2, 1536 MB dynamic VRAM, native 1920×1200 — on **WhateverXe 0.8.6**.

This repository documents what works, what is broken, and ships a **sanitized** copy of the EFI plus installation notes, in English and Chinese ([中文说明](README.zh-CN.md)).

> **Status:** usable as a daily driver, with one hard limitation. GPU **compute** workloads can hang the iGPU hard enough that the watchdog reboots the machine within ~1.5 s. Geekbench Metal is the known trigger. Pro apps that hammer the compute pipeline should be avoided. See [Known issues](#4-known-issues).

---

## 1. Hardware

| Item | Value |
|---|---|
| Model | Dell Precision 5570 |
| BIOS | 1.42.x |
| CPU | Intel Core i7-12800H (Alder Lake-H, 6P + 8E) |
| iGPU | Intel Iris Xe Graphics, `0x8086:0x46A6`, rev `0x0C`, 96 EU |
| dGPU | NVIDIA RTX A1000 Laptop, `0x10DE:0x25B9` — no macOS driver, permanently inactive |
| RAM | 32 GB DDR5 |
| Panel | Internal eDP, 1920×1200 @ 60 Hz, 24-bit (ARGB8888), PWM backlight |
| MUX | None. The panel is hard-wired to the iGPU; the dGPU drives external ports only |
| Storage | NVMe |
| Wi-Fi | Intel (driven by `ForbiddenItlwm`) |
| Audio | ALC layout-id **13** |
| iGPU DVMT | 60 MB pre-allocated, patched at framebuffer level |

The `0x46A6` device ID is the ADL-P/H Iris Xe 96 EU part. It is widely reported as the most troublesome Xe variant for macOS acceleration.

---

## 2. Software stack

| Component | Version |
|---|---|
| macOS | **Tahoe 26.7.3 (25G342)** |
| Bootloader | OpenCore (config schema matches 1.0.x) |
| SMBIOS | `MacBookPro16,1` |
| WhateverXe | **0.8.6** (bundles `AppleIntelTGLCompat` 0.8.1) |
| AppleIntelTGLGraphics / Framebuffer | **16.0.0** — stock, shipped with 26.7.3 |
| Lilu | 1.7.3 |
| AMFI relaxation | **AMFIAnchor 0.1.2** (replaces AMFIPass 1.4.1) |
| SecureBootModel | `Disabled` |
| `csr-active-config` | **`0x803`** |

### Boot arguments

```
keepsyms=1 -allow3d -disablegfxfirmware -igfxdvmt -ctrsmt
```

| Flag | Why |
|---|---|
| `keepsyms=1` | Keeps kernel symbols in panic logs — essential while tuning |
| `-allow3d` | Lets the accelerated path engage |
| `-disablegfxfirmware` | Skips iGPU firmware loading, which fails on this platform |
| `-igfxdvmt` | Works around the DVMT pre-allocation mismatch |
| `-ctrsmt` | Keeps SMT topology sane for the Alder Lake P-core set |

### Device properties

```
PciRoot(0x0)/Pci(0x2,0x0)      ← iGPU
  framebuffer-patch-enable      = 01000000
  framebuffer-stolenmem         = 03C00000      (60 MB)

PciRoot(0x0)/Pci(0x1f,0x3)     ← audio
  layout-id                     = 13
```

---

## 3. What works

Verified on 26.7.3 / build 25G342, running from the shipped EFI.

**Graphics**
- Internal eDP panel, native 1920×1200 @ 60 Hz, ARGB8888
- Metal 2 acceleration — `IntelAccelerator` starts, IOService plane populated
- 1536 MB dynamic VRAM, `framebuffer-stolenmem` honoured
- Brightness control (Fn keys + slider, via `BrightnessKeys` + `SSDT-PNLF`)
- Hardware video decode (H.264 / HEVC) — `VideoProc` reports all codecs green
- Metal compute path healthy under light-to-moderate load: a 30-round compute+render loop runs clean in ~1.2 s with zero GPU resets

**Everything else**
- Audio: speakers, headphone jack, internal mic (`AppleALC` + `SimpleHDA`, layout 13)
- Wi-Fi: Intel, 2.4/5 GHz, WPA2/WPA3 (`ForbiddenItlwm` 0.7.0)
- Bluetooth: pairing, audio, file transfer (`IntelBluetoothFirmware` 2.5.3 + `IntelBTPatcher` + `BlueToolFixup` + `BTLEAdvFixup`)
- Trackpad: multi-touch, gestures, palm rejection — 4 HID devices enumerate (`VoodooI2C` 2.9.1 + `VoodooI2CHID`)
- Keyboard + trackpoint (`VoodooPS2Controller` 2.3.8)
- Battery reporting and cycle count (`SMCBatteryManager`, `SMCDellSensors`)
- CPU temperature (`SMCProcessor`)
- Ambient light sensor (`SMCLightSensor` + `SSDT-ALS0`)
- SD card reader (`RealtekCardReader`)
- USB — all ports mapped via `USBToolBox` + `UTBDefault`
- Sleep / wake — works, but see caveat in Known issues
- NVMe (`NVMeFix`)

---

## 4. Known issues

### 4.1 GPU compute hang — the main one

**Symptom.** Any sustained GPU **compute** workload — Geekbench 7's Metal "Horizon Detection" subtest is the reliable reproducer — hard-hangs the iGPU. The machine does not panic immediately; instead the watchdog fires and reboots at ~54 s, having logged 11 `gpuRestart` events.

**Register fingerprint** (unique to this unit as far as I can tell — a full search of the WhateverXe issue tracker returns zero hits for the first value):

```
GFXREG_RCS_EXECLIST_STATUS = 0x40003098   ← render path
GFXREG_RCS_EXECLIST_STATUS = 0x40002098   ← one bit different, also seen
```

**Recovery failure.** After the hang, the ring cannot be reset:

```
START = 0x00000000
HEAD  = 0xfffffffc      ← wrapped to -4
END   = 0x00000028
```

`HEAD` wrapping to `-4` means the ring restart never re-arms, so every subsequent submission fails and the driver gives up.

**What has been ruled out.** All of the following were tested on this exact machine and **do not** trigger the hang:

| Test | Rounds | Result |
|---|---|---|
| Pure render loop, reused textures | 30 | pass |
| Pure compute loop | 30 | pass |
| Compute + render in the **same** command buffer | 30 | pass |
| Compute + render, fresh textures every round | 30 | pass |
| Original 20-round MPS Sobel → Gaussian chain | 20 | pass, GPU memory flat at 220–230 MB |
| `MPSImageIntegral`, `IntegralOfSquares`, `ThresholdBinary`, `Erode`, `Dilate`, `Median`, `Convolution`, `BilinearScale`, `LanczosScale`, `Box`, `Tent` | 1 each | pass |

It is **not** command-buffer mixing, not texture allocation churn, not GPU memory exhaustion, and not an AMFI problem (three configurations with byte-identical outcomes: AMFIPass 1.4.1, AMFIAnchor 0.1.2, and no AMFI patch at all).

**Root cause, per upstream analysis.** In `AppleIntelTGLGraphics`'s `Info.plist`, `EnableMultiContext = 1` forces the **Compute Command Streamer** online alongside the Render Command Streamer. This violates Intel's Tiger Lake PRM Vol 14 workaround "SVSM: Dual Context – Invalidate hang". Linux `i915` deliberately **never exposes the compute engine on Gen12 LP** for this reason.

Disabling CCS (`-wex-noccs`, or renaming the `EnableMultiContext` key so it reads its default of `0`) fixes Geekbench's *Feature Matching* subtest — reported elsewhere at 2579 points, up from a hang — but **does not** fix *Horizon Detection*: the hang migrates to the render engine's `GPGPU_WALKER` / `PIPE_CONTROL`, and at that point `INSTDONE_ROW` shows the EU rows never reaching done. The compute walker simply never retires on the EUs.

This is a driver-layer problem, not a configuration problem. No EFI tweak will fix it.

### 4.2 Three MPS filters are unavailable

Enumerating MPS on this GPU:

| Filter | Behaviour |
|---|---|
| `MPSImageHistogram` | initialiser returns **nil** |
| `MPSImageHistogramEqualization` | initialiser returns **nil** |
| `MPSImageFindKeypoints` | asserts `Source texture type (55) is unsupported` |

The other 11 advanced filters listed above initialise and run correctly. Any app that depends on histogram equalisation or keypoint detection will fail here.

### 4.3 Shutdown stall

Occasional hang on shutdown — the machine stops at a black screen and needs a 5-second power-button hold. Intermittent, roughly one in five shutdowns. Not investigated further.

### 4.4 E-cores are not visible

`system_profiler` reports **6 cores** on an i7-12800H, which physically has 6 P-cores + 8 E-cores. Only the P-core set is exposed. `CpuTopologyRebuild` 2.0.4 is loaded but the E-cores stay offline. This costs multi-core throughput but keeps scheduling stable.

### 4.5 No dGPU

The RTX A1000 (`0x25B9`) has no macOS driver and never will. It sits idle, drawing a little power. External displays over the dGPU-wired ports do not work.

### 4.6 Sleep / wake

Works on this unit, but a sibling report on the same model ([WhateverXe #90](https://github.com/b00t0x/WhateverXe/issues/90), i5-12600H variant) documents eDP power-down HPD storms and spinlock-timeout panics during display wake. If you hit those, that issue's branch carries fixes. Not reproduced here across normal use — treat as "works, watch for it".

---

## 5. EFI contents

The attached `EFI_5570_macOS26.7.3_sanitized.zip` is a **trimmed** copy: the four large stock kexts that you should download fresh yourself were removed to keep the archive under 20 MB. Everything machine-specific is included.

```
EFI/
├── BOOT/BOOTx64.efi
└── OC/
    ├── ACPI/            11 SSDTs (PLUG-ALT, EC, PNLF, GPI0, USBX, XOSI, …)
    ├── Drivers/         HfsPlus, OpenRuntime, OpenCanopy, ResetNvramEntry, apfs_aligned
    ├── Kexts/           26 kexts — see docs/KEXTS.md
    ├── Resources/       (omitted from the zip)
    ├── OpenCore.efi
    └── config.plist     sanitized
```

**Kexts you must download yourself** (removed from the zip):

| Kext | Why removed | Get it from |
|---|---|---|
| `ForbiddenItlwm.kext` 0.7.0 | 15 MB | [forbiddenitlwm releases](https://github.com/OpenIntelWireless/itlwm) fork |
| `IntelBluetoothFirmware.kext` 2.5.3 | 11 MB | [zxystd/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/releases) |
| `SimpleHDA.kext` 1.0.3 | 5 MB | cn.laobamac distribution |
| `AppleALC.kext` 1.9.9 | 2 MB | [acidanthera/AppleALC](https://github.com/acidanthera/AppleALC/releases) |

All other kexts are in the zip. Full version table: [docs/KEXTS.md](docs/KEXTS.md).

Because those four files are absent, **their `Kernel → Add` entries are already set to `Enabled = false`** in the shipped `config.plist`. After you drop the four kexts into `EFI/OC/Kexts`, go back into `config.plist` and re-enable their four entries (index 3, 8, 9, 22), or you will boot with no Wi-Fi, no Bluetooth and no audio.

`SMCSuperIO.kext` is present in the zip but **disabled** by design — it does not work reliably on this Dell, so fan RPM is not readable under macOS. Temperatures come from `SMCProcessor` instead. Leave it off unless you want to experiment.

`WhateverXe.kext` **0.8.6 is included**, so the config and driver versions in this archive are a matched pair. If b00t0x has shipped a newer build since, you can swap it in — just know this config was tuned against 0.8.6, and the boot arguments above are specific to it.

---

## 6. Installation

**Read this before touching anything.** This config was built for one specific machine. Blindly booting someone else's EFI is how people brick installs.

### 6.1 Sanitize first

The `config.plist` in this repo has its identity fields replaced:

| Field | Value in this repo |
|---|---|
| `SystemSerialNumber` | `REPLACE-WITH-YOUR-SERIAL` |
| `MLB` | `REPLACE-WITH-YOUR-MLB` |
| `SystemUUID` | `00000000-0000-0000-0000-000000000000` |
| `ROM` | `AAAAAAAA` (six zero bytes) |

**These will not work as-is.** Before your first boot:

1. Open `EFI/OC/config.plist` in OpenCore Configurator (or ProperTree).
2. Go to **PlatformInfo → Generic**.
3. Generate a fresh `MacBookPro16,1` identity with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) — serial, MLB, SystemUUID.
4. Set `ROM` to your NIC's MAC address as 6 raw bytes (or leave it as six zero bytes if you use Ethernet-less Wi-Fi; it is not critical).

### 6.2 Prerequisites

- **BIOS 1.42.x**, set:
  - SATA Operation → AHCI
  - Secure Boot → **Off**
  - Intel VT-d → **Off** (or add `DisableIoMapper` / keep `DisableIoMapperMapping` on)
  - CFG Lock → **Off** (or patch with `AppleCpuPmCfgLock` + `AppleXcpmCfgLock`, both already set in this config)
  - DVMT Pre-Allocated → **60 MB** if your BIOS exposes it
  - Fast Boot → Off
- The disk you install to must be **GPT** with an **ESP ≥ 200 MB**. This machine's stock ESP is 104 MB — resize it or use a second EFI partition.
- **Back up your Windows ESP first.** If you dual-boot, copy the whole `EFI/Microsoft` tree somewhere safe before you change anything.

### 6.3 Steps

1. Format a USB stick as **GUID / Mac OS Extended (Journaled)** or **FAT32**.
2. Copy `EFI/` to the root of the USB's EFI partition.
3. Generate your SMBIOS identity (section 6.1) and save `config.plist`.
4. Reboot, press **F12**, boot from the USB in UEFI mode.
5. OpenCore picker appears → select the macOS installer.
6. Install macOS. It reboots 3–4 times; each time boot from USB and pick the installer / your disk again.
7. Once booted, mount the internal ESP and copy `EFI/OC` and `EFI/BOOT` there so it boots without the USB.
8. Verify acceleration: **System Information → Graphics/Displays** should show `Intel Iris Xe Graphics`, `Metal 2`, `1536 MB`.

### 6.4 First-boot checks

```bash
# iGPU driver loaded?
kextstat | grep -i "whateverxe\|TGL"

# acceleration live?
system_profiler SPDisplaysDataType | grep -E "VRAM|Metal"

# AMFI anchor healthy?
ioreg -l | grep -i "AnchorReady\|AnchorCount"
```

Expected `ioreg` output for AMFIAnchor 0.1.2:

```
"InstallStatus"  = 1
"AnchorReady"    = 1
"AnchorCount"    = 1
"RejectedAnchors"= 0
```

### 6.5 Rollback

Keep the USB. If the internal EFI breaks, boot from USB, mount the ESP, restore your saved `EFI` folder. Nothing in this config writes to firmware NVRAM beyond standard OpenCore variable storage, but `ResetNvramEntry` is present in `Drivers/` if you need it.

---

## 7. What I would tell the next person

- This EFI gets you a **fully accelerated internal panel** on the single most difficult Xe part. That alone took a long time.
- Do **not** run GPU compute benchmarks expecting them to finish. They will take your machine down. That is a driver defect, documented above, not something you configured wrong.
- If you need CUDA-class compute, this laptop is not the machine for it. The RTX A1000 is dead weight under macOS.
- Everything else — Wi-Fi, Bluetooth, trackpad, audio, battery, brightness — is stable enough for daily work.

---

## 8. Sanitization and privacy

No serial number, MLB, SystemUUID, or ROM value from the source machine appears anywhere in this repository. The EFI zip was generated from a copy, never from the live partition; the originals were not modified. Historical backup folders (`AMFI_旧方案备份_*`, `WEX_085_备份`) were deliberately excluded — they contained the same identity values and serve no purpose to anyone else.

Anyone reusing this config **must generate their own SMBIOS identity**. Using a placeholder will break iCloud, iMessage, and the App Store, and may get the identity flagged.

---

## 9. Credits

- **b00t0x** — WhateverXe, AMFIAnchor, CpuTopologyRebuild. This repo exists because of that work.
- **acidanthera** — OpenCore, Lilu, VirtualSMC, AppleALC, NVMeFix, BrightnessKeys
- **OpenIntelWireless** — `ForbiddenItlwm`, `IntelBluetoothFirmware`
- **alexandred** — VoodooI2C / VoodooI2CHID
- **renedis** — the extensive eDP and display-wake analysis in [issue #90](https://github.com/b00t0x/WhateverXe/issues/90), which is the closest sibling report to this machine
- **rodgod-rr**, **AtaJudge**, **thatisjigen** and others in the WhateverXe tracker whose diagnosis of the `EnableMultiContext` / CCS issue informed section 4.1

---

## 10. License

Documentation: CC BY 4.0. `config.plist` and ACPI files: follow the license of whatever they were derived from (OpenCore sample config, acidanthera SSDTs). Kexts retain their own licenses — check each before redistribution.

*Last verified: 2026-11-30, macOS 26.7.3 (25G342), Dell Precision 5570, BIOS 1.42.x.*
