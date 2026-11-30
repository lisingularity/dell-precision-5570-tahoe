# Dell Precision 5570 黑苹果 — macOS Tahoe 26.7.3 + Intel Iris Xe (0x46A6) 完整配置

**Dell Precision 5570**（Alder Lake-H）的可用 OpenCore 配置。内屏 eDP 已完全硬件加速 —— Metal 2、1536 MB 动态显存、原生 1920×1200，靠 **WhateverXe 0.8.6** 跑起来。

这个仓库记录：什么能用、什么不能用、脱敏后的 EFI 原件，以及安装步骤。中文为主，英文版见 [README.md](README.md)。

> **当前状态：** 可以当日常主力机用，但有一个硬限制 —— 跑 GPU **计算**类负载可能把核显打到看门狗范围内直接重启（约 1.5 秒内）。已知触发器是 Geekbench Metal。重度依赖 compute 管线的专业软件建议避开。详见[已知问题](#4-已知问题)。

---

## 1. 机器配置

| 项目 | 参数 |
|---|---|
| 型号 | Dell Precision 5570 |
| BIOS | 1.42.x |
| CPU | Intel Core i7-12800H（Alder Lake-H，6P + 8E） |
| 核显 | Intel Iris Xe Graphics，`0x8086:0x46A6`，rev `0x0C`，96 EU |
| 独显 | NVIDIA RTX A1000 Laptop，`0x10DE:0x25B9` —— macOS 无驱动，永久闲置 |
| 内存 | 32 GB DDR5 |
| 屏幕 | 内置 eDP，1920×1200 @ 60 Hz，24 位色（ARGB8888），PWM 背光 |
| MUX | 无。内屏硬接核显，独显只驱动外接口 |
| 硬盘 | NVMe |
| 无线 | Intel，由 `ForbiddenItlwm` 驱动 |
| 声卡 | ALC，layout-id **13** |
| 核显 DVMT | 预分配 60 MB，在 framebuffer 层打补丁 |

`0x46A6` 是 ADL-P/H 的 Iris Xe 96 EU 型号，公认是 Xe 系列里黑苹果加速最难搞的一个。

---

## 2. 软件环境

| 组件 | 版本 |
|---|---|
| macOS | **Tahoe 26.7.3 (25G342)** |
| 引导 | OpenCore（config schema 对应 1.0.x） |
| SMBIOS | `MacBookPro16,1` |
| WhateverXe | **0.8.6**（内部绑定 `AppleIntelTGLCompat` 0.8.1） |
| AppleIntelTGLGraphics / Framebuffer | **16.0.0** —— 系统自带，26.7.3 原生 |
| Lilu | 1.7.3 |
| AMFI 放松 | **AMFIAnchor 0.1.2**（替代 AMFIPass 1.4.1） |
| SecureBootModel | `Disabled` |
| `csr-active-config` | **`0x803`** |

### 启动参数

```
keepsyms=1 -allow3d -disablegfxfirmware -igfxdvmt -ctrsmt
```

| 参数 | 作用 |
|---|---|
| `keepsyms=1` | panic 日志保留内核符号，调参期必备 |
| `-allow3d` | 允许加速路径生效 |
| `-disablegfxfirmware` | 跳过核显固件加载，这个平台加载会失败 |
| `-igfxdvmt` | 绕过 DVMT 预分配不匹配 |
| `-ctrsmt` | 让 Alder Lake P 核的 SMT 拓扑保持正常 |

### DeviceProperties

```
PciRoot(0x0)/Pci(0x2,0x0)      ← 核显
  framebuffer-patch-enable      = 01000000
  framebuffer-stolenmem         = 03C00000      (60 MB)

PciRoot(0x0)/Pci(0x1f,0x3)     ← 声卡
  layout-id                     = 13
```

---

## 3. 已验证正常

环境：26.7.3 / build 25G342，用本仓库这套 EFI 跑出来的结果。

**显卡**
- 内屏 eDP，原生 1920×1200 @ 60 Hz，ARGB8888
- Metal 2 硬件加速 —— `IntelAccelerator` 正常启动，IOService 平面有节点
- 1536 MB 动态显存，`framebuffer-stolenmem` 生效
- 亮度调节（Fn 键 + 滑块，靠 `BrightnessKeys` + `SSDT-PNLF`）
- 硬件视频解码（H.264 / HEVC）全绿
- Metal compute 在中低负载下健康：30 轮 compute+render 循环 1.2 秒跑完，零 GPU reset

**其他**
- 音频：扬声器、耳机口、内置麦克风（`AppleALC` + `SimpleHDA`，layout 13）
- Wi-Fi：Intel 网卡，2.4/5 GHz，WPA2/WPA3（`ForbiddenItlwm` 0.7.0）
- 蓝牙：配对、音频、传文件全通（`IntelBluetoothFirmware` 2.5.3 + `IntelBTPatcher` + `BlueToolFixup` + `BTLEAdvFixup`）
- 触控板：多点触控、手势、防误触，4 个 HID 设备正常枚举（`VoodooI2C` 2.9.1 + `VoodooI2CHID`）
- 键盘 + 指点杆（`VoodooPS2Controller` 2.3.8）
- 电池电量与循环计数（`SMCBatteryManager`、`SMCDellSensors`）
- CPU 温度（`SMCProcessor`）
- 环境光传感器（`SMCLightSensor` + `SSDT-ALS0`）
- SD 读卡器（`RealtekCardReader`）
- USB 全部端口映射（`USBToolBox` + `UTBDefault`）
- 睡眠 / 唤醒 —— 可用，但见下方注意事项
- NVMe（`NVMeFix`）

---

## 4. 已知问题

### 4.1 GPU 计算挂死 —— 最主要的问题

**现象。** 任何持续的 GPU **计算**负载都会把核显打挂。Geekbench 7 Metal 的 "Horizon Detection" 子项是最稳定的复现工具 —— 不是立刻 panic，而是看门狗在约 54 秒后触发重启，期间记录 11 次 `gpuRestart`。

**寄存器指纹**（比较独特，我把第一个值在整个 WhateverXe issue 库里搜过，零命中）：

```
GFXREG_RCS_EXECLIST_STATUS = 0x40003098   ← 渲染路径
GFXREG_RCS_EXECLIST_STATUS = 0x40002098   ← 差一个 bit，也见过
```

**恢复失败。** 挂死之后 ring 重置不了：

```
START = 0x00000000
HEAD  = 0xfffffffc      ← 回绕到 -4
END   = 0x00000028
```

`HEAD` 回绕到 `-4` 意味着 ring 重启永远 re-arm 不上，此后每一次提交都失败，驱动直接放弃。

**已经排除的可能。** 以下全部在**这台机器上实测**，都不会触发挂死：

| 测试 | 轮次 | 结果 |
|---|---|---|
| 纯 render 循环，复用 texture | 30 | 通过 |
| 纯 compute 循环 | 30 | 通过 |
| compute + render 放在**同一个** command buffer | 30 | 通过 |
| compute + render，每轮新建 texture | 30 | 通过 |
| 原样的 20 轮 MPS Sobel → Gaussian 链 | 20 | 通过，显存稳定在 220–230 MB |
| `MPSImageIntegral`、`IntegralOfSquares`、`ThresholdBinary`、`Erode`、`Dilate`、`Median`、`Convolution`、`BilinearScale`、`LanczosScale`、`Box`、`Tent` | 各 1 次 | 通过 |

**不是** command buffer 混用，不是 texture 分配累积，不是显存耗尽，也不是 AMFI 问题（三种配置跑出来的结果字节级一致：AMFIPass 1.4.1、AMFIAnchor 0.1.2、以及完全不打 AMFI 补丁）。

**根因（基于上游分析）。** `AppleIntelTGLGraphics` 的 `Info.plist` 里 `EnableMultiContext = 1`，强行让 **Compute Command Streamer** 和 Render Command Streamer 并行工作。这违反了 Intel Tiger Lake PRM Vol 14 的 workaround「SVSM: Dual Context – Invalidate hang」。Linux 的 `i915` 在 Gen12 LP 上**刻意从不暴露 compute engine**，原因就在这里。

关掉 CCS（`-wex-noccs`，或者把 `EnableMultiContext` 这个 key 改名让它读到默认值 `0`）能救 Geekbench 的 *Feature Matching* 子项 —— 有报告说从挂死变成 2579 分 —— **但救不了 Horizon Detection**：挂死位置会转移到渲染引擎的 `GPGPU_WALKER` / `PIPE_CONTROL`，此时 `INSTDONE_ROW` 显示 EU 各行永远到不了 done。计算 walker 在 EU 上根本不会退休。

这是驱动层问题，不是配置问题。改 EFI 解决不了。

### 4.2 三个 MPS 滤波器不可用

在这块 GPU 上枚举 MPS 的结果：

| 滤波器 | 行为 |
|---|---|
| `MPSImageHistogram` | 初始化返回 **nil** |
| `MPSImageHistogramEqualization` | 初始化返回 **nil** |
| `MPSImageFindKeypoints` | 断言 `Source texture type (55) is unsupported` |

其余 11 个高级滤波器（见上表）初始化正常、运行正常。依赖直方图均衡或关键点检测的软件在这里会失败。

### 4.3 关机卡住

偶尔关机时卡在黑屏，需要长按电源键 5 秒。间歇性，大约五次关机出一次。没有深查。

### 4.4 E 核不可见

`system_profiler` 报 **6 核**，而 i7-12800H 物理上是 6 个 P 核 + 8 个 E 核。只有 P 核被暴露出来。`CpuTopologyRebuild` 2.0.4 装了但 E 核仍然离线。代价是多核性能，换来的是调度稳定。

### 4.5 独显无解

RTX A1000（`0x25B9`）没有 macOS 驱动，也不会有。它就这么闲着，还吃点电。走独显线路的外接口不出画面。

### 4.6 睡眠 / 唤醒

本机可用。但同型号的另一份报告（[WhateverXe #90](https://github.com/b00t0x/WhateverXe/issues/90)，i5-12600H 版本）记录了显示唤醒时 eDP 掉电 HPD 反复触发、以及 spinlock 超时 panic。要是你碰上了，那个 issue 的分支里有修复。本机日常使用没复现 —— 定性为「能用，留意」。

---

## 5. EFI 内容

附件 `EFI_5570_macOS26.7.3_sanitized.zip` 是**裁剪版**：四个体积大的通用 kext 被移除了（那些你应该自己下最新版），机型和平台相关的部分全在。

```
EFI/
├── BOOT/BOOTx64.efi
└── OC/
    ├── ACPI/            11 个 SSDT（PLUG-ALT、EC、PNLF、GPI0、USBX、XOSI…）
    ├── Drivers/         HfsPlus、OpenRuntime、OpenCanopy、ResetNvramEntry、apfs_aligned
    ├── Kexts/           26 个 kext —— 见 docs/KEXTS.md
    ├── Resources/       （未打包）
    ├── OpenCore.efi
    └── config.plist     已脱敏
```

**需要自己下载的 kext**（已从包里移除）：

| Kext | 移除原因 | 下载地址 |
|---|---|---|
| `ForbiddenItlwm.kext` 0.7.0 | 15 MB | [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm) 分支版本 |
| `IntelBluetoothFirmware.kext` 2.5.3 | 11 MB | [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/releases) |
| `SimpleHDA.kext` 1.0.3 | 5 MB | cn.laobamac 分发 |
| `AppleALC.kext` 1.9.9 | 2 MB | [acidanthera/AppleALC](https://github.com/acidanthera/AppleALC/releases) |

其余 kext 全在压缩包里。完整版本表见 [docs/KEXTS.md](docs/KEXTS.md)。

因为这四个文件不在包里，**它们在 `Kernel → Add` 里的条目已经预设为 `Enabled = false`**。把四个 kext 放进 `EFI/OC/Kexts` 之后，记得回 `config.plist` 把对应的四个条目（索引 3、8、9、22）重新勾选启用，否则你会得到一个没有 Wi-Fi、没有蓝牙、没有声音的系统。

`SMCSuperIO.kext` 文件在包里但**被禁用** —— 它在 Dell 上工作不可靠，所以 macOS 下读不到风扇转速。温度走 `SMCProcessor`。除了想折腾，就让它关着。

`WhateverXe.kext` **0.8.6 已经在包内**，压缩包里的配置和驱动是一对匹配的版本。要是 b00t0x 后来发了新版，可以换 —— 只是要知道这套配置是对着 0.8.6 调的，上面的启动参数也是针对它选的。

---

## 6. 安装说明

**动手之前先读完。** 这套配置是给一台特定机器调的。直接拿别人的 EFI 启动，是把自己装好的系统搞死的经典方式。

### 6.1 先做脱敏

本仓库的 `config.plist` 里身份字段已替换：

| 字段 | 本仓库中的值 |
|---|---|
| `SystemSerialNumber` | `REPLACE-WITH-YOUR-SERIAL` |
| `MLB` | `REPLACE-WITH-YOUR-MLB` |
| `SystemUUID` | `00000000-0000-0000-0000-000000000000` |
| `ROM` | `AAAAAAAA`（六个零字节） |

**这些占位符直接用是不行的。** 首次启动前：

1. 用 OpenCore Configurator（或 ProperTree）打开 `EFI/OC/config.plist`。
2. 进 **PlatformInfo → Generic**。
3. 用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成一套全新的 `MacBookPro16,1` 身份 —— serial、MLB、SystemUUID。
4. `ROM` 填网卡 MAC 地址的 6 个原始字节（纯 Wi-Fi 环境留六个零字节也行，这一项不关键）。

### 6.2 前置条件

- **BIOS 1.42.x**，设置：
  - SATA Operation → AHCI
  - Secure Boot → **关**
  - Intel VT-d → **关**（或者保留 `DisableIoMapperMapping`）
  - CFG Lock → **关**（或用 `AppleCpuPmCfgLock` + `AppleXcpmCfgLock` 打补丁，本配置已开）
  - DVMT Pre-Allocated → **60 MB**（如果 BIOS 有这项）
  - Fast Boot → 关
- 目标盘必须是 **GPT**，且 **ESP ≥ 200 MB**。这台机器原厂 ESP 只有 104 MB —— 要么扩容，要么另开一个 EFI 分区。
- **先备份 Windows 的 ESP。** 双系统的话，动任何东西之前把整个 `EFI/Microsoft` 目录拷出来。

### 6.3 步骤

1. U 盘格成 **GUID / Mac OS 扩展（日志式）** 或 **FAT32**。
2. 把 `EFI/` 拷到 U 盘 EFI 分区根目录。
3. 按 6.1 生成自己的 SMBIOS，保存 `config.plist`。
4. 重启，按 **F12**，以 UEFI 模式从 U 盘启动。
5. 出现 OpenCore 选择界面 → 选 macOS 安装器。
6. 装系统。中途会重启 3–4 次，每次都从 U 盘引导、重新选安装器或目标盘。
7. 装完后挂载内置 ESP，把 `EFI/OC` 和 `EFI/BOOT` 拷过去，让它脱离 U 盘也能启动。
8. 验证加速：**系统信息 → 图形卡/显示器** 应显示 `Intel Iris Xe Graphics`、`Metal 2`、`1536 MB`。

### 6.4 首次启动自检

```bash
# 核显驱动加载了吗
kextstat | grep -i "whateverxe\|TGL"

# 加速真的生效了吗
system_profiler SPDisplaysDataType | grep -E "VRAM|Metal"

# AMFI 锚正常吗
ioreg -l | grep -i "AnchorReady\|AnchorCount"
```

AMFIAnchor 0.1.2 的正常 `ioreg` 输出：

```
"InstallStatus"  = 1
"AnchorReady"    = 1
"AnchorCount"    = 1
"RejectedAnchors"= 0
```

### 6.5 回滚

留住 U 盘。内置 EFI 要是挂了，从 U 盘启动、挂载 ESP、把备份的 `EFI` 目录恢复回去就行。这套配置除了 OpenCore 标准的变量存储之外不往固件 NVRAM 写额外东西，`Drivers/` 里也有 `ResetNvramEntry` 备用。

---

## 7. 给下一个人

- 这套 EFI 能在**最难的 Xe 型号**上把内屏完全加速跑起来。光这一条就花了不少时间。
- 别拿 GPU compute 跑分工具指望它能跑完。它会把你的机器带走。这是驱动缺陷，上文已记录，不是你配错了。
- 你要是需要 CUDA 那个级别的算力，这台笔记本不是干这个的。RTX A1000 在 macOS 下就是个配重。
- 其他部分 —— Wi-Fi、蓝牙、触控板、音频、电池、亮度 —— 稳定到可以天天用。

---

## 8. 脱敏与隐私

本仓库不含源机器的任何序列号、MLB、SystemUUID、ROM 值。EFI 压缩包是从**副本**打包的，从未直接操作过原分区，原始文件未被修改。历史备份目录（`AMFI_旧方案备份_*`、`WEX_085_备份`）被刻意排除 —— 那些目录含同样的身份信息，对别人也没有用处。

复用这套配置的任何人**必须生成自己的 SMBIOS 身份**。用占位符会搞坏 iCloud、iMessage、App Store，还可能让这个身份被标记。

---

## 9. 致谢

- **b00t0x** —— WhateverXe、AMFIAnchor、CpuTopologyRebuild。没有这些工作这个仓库不存在。
- **acidanthera** —— OpenCore、Lilu、VirtualSMC、AppleALC、NVMeFix、BrightnessKeys
- **OpenIntelWireless** —— `ForbiddenItlwm`、`IntelBluetoothFirmware`
- **alexandred** —— VoodooI2C / VoodooI2CHID
- **renedis** —— [issue #90](https://github.com/b00t0x/WhateverXe/issues/90) 里那套详尽的 eDP 与显示唤醒分析，是和这台机器最接近的同类报告
- **rodgod-rr**、**AtaJudge**、**thatisjigen** 等 —— WhateverXe 追踪区里对 `EnableMultiContext` / CCS 问题的诊断，第 4.1 节的分析源自他们

---

## 10. 许可

文档：CC BY 4.0。`config.plist` 与 ACPI 文件：沿用其来源的许可（OpenCore 示例配置、acidanthera 的 SSDT）。Kext 各自保留自己的许可 —— 再分发前请逐个确认。

*最后验证：2026-11-30，macOS 26.7.3 (25G342)，Dell Precision 5570，BIOS 1.42.x。*
