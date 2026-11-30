# Kext 清单 / Kext Inventory

Dell Precision 5570 · macOS 26.7.3 (25G342) · WhateverXe 0.8.6
最后核对 / Last verified: 2026-11-30

**IN ZIP** = 包含在 `EFI_5570_macOS26.7.3_sanitized.zip` 中
**DOWNLOAD** = 体积过大已移除，请自行下载 / removed for size, fetch yourself

| # | Kext | Bundle ID | Version | 作用 / Role | 来源 / Source | Zip |
|---|---|---|---|---|---|---|
| 0 | `Lilu` | `as.vit9696.Lilu` | 1.7.3 | 补丁加载框架 / patching framework | [acidanthera/Lilu](https://github.com/acidanthera/Lilu/releases) | IN ZIP |
| 1 | `WhateverXe` | `org.b00t0x.WhateverXe` | **0.8.6** | Xe 核显补丁核心 / Xe iGPU patch core，内含 `AppleIntelTGLCompat` 0.8.1 | [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe/releases) | IN ZIP |
| 2 | `AMFIAnchor` | `org.b00t0x.AMFIAnchor` | 0.1.2 | AMFI 放松（替代 AMFIPass）/ AMFI relaxation | [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe/releases) | IN ZIP |
| 3 | `AMFIAnchorInjector` | `org.b00t0x.AMFIAnchorInjector` | 1.0.0 | AMFIAnchor 配套注入器 / companion injector | 同上 / same | IN ZIP |
| 4 | `VirtualSMC` | `as.vit9696.VirtualSMC` | 1.3.9 | SMC 模拟基础 / SMC emulation base | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC/releases) | IN ZIP |
| 5 | `SMCProcessor` | `as.vit9696.SMCProcessor` | 1.3.9 | CPU 温度 / CPU temperature | 同上 | IN ZIP |
| 6 | `SMCSuperIO` | `ru.joedm.SMCSuperIO` | 1.3.9 | 风扇转速 / fan RPM | 同上 | IN ZIP |
| 7 | `SMCBatteryManager` | `ru.usrsse2.SMCBatteryManager` | 1.3.9 | 电池电量与循环数 / battery | 同上 | IN ZIP |
| 8 | `SMCLightSensor` | `ru.usrsse2.SMCLightSensor` | 1.3.9 | 环境光传感器 / ambient light | 同上 | IN ZIP |
| 9 | `SMCDellSensors` | `as.lvs1974.SMCDellSensors` | 1.3.9 | Dell 专用传感器 / Dell sensors | 同上 | IN ZIP |
| 10 | `CPUFriend` | `org.acidanthera.driver.CPUFriend` | 1.3.0 | 电源管理注入 / power management | [acidanthera/CPUFriend](https://github.com/acidanthera/CPUFriend/releases) | IN ZIP |
| 11 | `CPUFriendDataProvider` | `org.acidanthera.driver.CPUFriendDataProvider` | 1.0.1 | 变频数据 / frequency vectors | 同上 | IN ZIP |
| 12 | `CpuTopologyRebuild` | `org.b00t0x.CpuTopologyRebuild` | 2.0.4 | Alder Lake P/E 核拓扑 / P-core topology | [b00t0x](https://github.com/b00t0x) | IN ZIP |
| 13 | `RestrictEvents` | `as.vit9696.RestrictEvents` | 1.1.7 | 屏蔽不适用事件 / event masking | [acidanthera/RestrictEvents](https://github.com/acidanthera/RestrictEvents/releases) | IN ZIP |
| 14 | `NVMeFix` | `org.acidanthera.NVMeFix` | 1.1.4 | NVMe 电源管理 / NVMe power | [acidanthera/NVMeFix](https://github.com/acidanthera/NVMeFix/releases) | IN ZIP |
| 15 | `AppleALC` | `as.vit9696.AppleALC` | 1.9.9 | 声卡 layout 注入 / audio layout | [acidanthera/AppleALC](https://github.com/acidanthera/AppleALC/releases) | DOWNLOAD |
| 16 | `SimpleHDA` | `cn.laobamac.SimpleHDA` | 1.0.3 | 简化 HDA 初始化 / simplified HDA init | cn.laobamac 分发 | DOWNLOAD |
| 17 | `ForbiddenItlwm` | `org.forbiddenitlwm.ForbiddenItlwm` | 0.7.0 | Intel Wi-Fi（26.x 可用）/ Intel Wi-Fi for 26.x | OpenIntelWireless `forbiddenitlwm` 分支 | DOWNLOAD |
| 18 | `IntelBluetoothFirmware` | `com.zxystd.IntelBluetoothFirmware` | 2.5.3 | Intel 蓝牙固件 / BT firmware | [OpenIntelWireless](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/releases) | DOWNLOAD |
| 19 | `IntelBTPatcher` | `com.zxystd.IntelBTPatcher` | 2.5.3 | 蓝牙补丁 / BT patches | 同上 | IN ZIP |
| 20 | `BlueToolFixup` | `as.acidanthera.BlueToolFixup` | 2.7.3 | 蓝牙栈修复 / BT stack fix | [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM/releases) | IN ZIP |
| 21 | `BTLEAdvFixup` | `org.forbiddenitlwm.BTLEAdvFixup` | 0.9.7 | BLE 广播修复 / BLE advertising fix | OpenIntelWireless | IN ZIP |
| 22 | `VoodooPS2Controller` | `as.acidanthera.voodoo.driver.PS2Controller` | 2.3.8 | 键盘 + 指点杆 / keyboard + trackpoint | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2/releases) | IN ZIP |
| 23 | `VoodooI2C` | `com.alexandred.VoodooI2C` | 2.9.1 | I2C 触控板总线 / I2C bus | [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C/releases) | IN ZIP |
| 24 | `VoodooI2CHID` | `com.alexandred.VoodooI2CHID` | 1.0 | HID 多点触控 / multitouch HID | 同上 | IN ZIP |
| 25 | `RealtekCardReader` | `science.firewolf.rtsx` | 0.9.8 | SD 读卡器 / SD reader | [FireWolf/RealtekCardReader](https://github.com/FireWolf/RealtekCardReader) | IN ZIP |
| 26 | `BrightnessKeys` | `as.acidanthera.BrightnessKeys` | 1.0.4 | Fn 亮度键 / Fn brightness keys | [acidanthera/BrightnessKeys](https://github.com/acidanthera/BrightnessKeys/releases) | IN ZIP |
| 27 | `USBToolBox` | `com.dhinakg.USBToolBox.kext` | 1.2.0 | USB 端口映射引擎 / port mapping engine | [USBToolBox](https://github.com/USBToolBox/kext/releases) | IN ZIP |
| 28 | `UTBDefault` | `com.dhinakg.USBToolBox.injector` | 1.0 | 端口映射数据 / map data | 同上（由 USBToolBox 生成） | IN ZIP |
| 29 | `XHCI-unsupported` | `org.rehabman.injector.XHCI.unsupported` | 0.9.2 | 非原生 XHCI 控制器 / non-native XHCI | [RehabMan/OS-X-USB-Inject-All](https://github.com/RehabMan/OS-X-USB-Inject-All) | IN ZIP |

## 加载顺序 / Load order

`config.plist` 里 `Kernel → Add` 的顺序就是上表顺序。**Lilu 必须排第一**，`WhateverXe` 必须在 `AppleIntelTGLGraphics` 之前注入。`VoodooI2C` 有 4 条独立条目（对应 4 个 bundle），都是必需的，缺一条触控板就掉。

`Kernel → Add` order follows the table above. **Lilu must be first.** `WhateverXe` must inject before `AppleIntelTGLGraphics`. `VoodooI2C` appears as **four separate entries** covering its plugin bundles — all four are required for the trackpad.

## 版本限制 / Kernel version gates

| Kext | MinKernel | MaxKernel |
|---|---|---|
| `AMFIAnchor` / `AMFIAnchorInjector` | 20.0.0 | 25.99.99 |
| `WhateverXe` | 20.0.0 | — |
| `BTLEAdvFixup` | 25.0.0 | — |
| `ForbiddenItlwm` | 25.0.0 | — |
| `SimpleHDA` | 25.0.0 | — |
| `BlueToolFixup` | 21.0.0 | — |
| `NVMeFix` | 18.0.0 | — |
| 其余 / rest | — | — |

`AMFIAnchor` 的 `MaxKernel 25.99.99` 意味着它在 26.x 上靠 `MinKernel` 之外的方式匹配 —— **这里需要注意**：26.7.3 的 Darwin 版本是 25.x，所以 `20.0.0 – 25.99.99` 正好覆盖。升级到 macOS 27（Darwin 26）之前必须把 `MaxKernel` 抬高，否则 AMFIAnchor 不会加载，系统会因 AMFI 而无法启动加速。

Note: on 26.7.3 the Darwin version is **25.x**, so the `20.0.0 – 25.99.99` window covers it exactly. **Before upgrading to macOS 27 (Darwin 26), raise `MaxKernel`** or AMFIAnchor will not load and acceleration will fail.
