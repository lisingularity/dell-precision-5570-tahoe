# WhateverXe — Intel Iris Xe (0x46A6) CCS ring hang on sustained compute workloads (macOS 26.7.3)

> 版本：v2（2026-11-30 20:22）
> 补充了 AMFI 方案对照、驱动版本对照、自建负载测试矩阵、MPS 支持性探测。

---

## 1. Summary

On a Dell Precision 5570 with Intel Iris Xe (device ID `0x46A6`, 96 EU), running macOS Tahoe 26.7.3 (25G342) with WhateverXe, the GPU **works correctly for ordinary 2D/3D/compute work but hard-hangs when a single process drives sustained compute load**.

The hang pattern is deterministic and reproducible:

- `GFXREG_RCS_EXECLIST_STATUS = 0x40003098` (rendering context) or `0x40002098` (a one-bit variant) — **byte-identical across three completely different software configurations**
- Followed by a cascade of **CCS (Compute Command Streamer)** ring hangs in the same process
- GPU Reset (9–11 times), then `WindowServer` is killed by the userspace watchdog
- System becomes unusable; user must hard-reboot

**This is not an AMFI issue and not a WhateverXe 0.8.6 regression.** Section 4 documents the experiments that rule both out.

---

## 2. Hardware

| Item | Value |
|---|---|
| Machine | Dell Precision 5570 |
| CPU | Intel Core i7-12800H (Alder Lake-H) |
| iGPU | Intel Iris Xe Graphics, PCI `0x8086:0x46A6`, 96 EU, 128 MB aperture |
| dGPU | NVIDIA RTX A1000 Laptop (`0x10DE:0x25B9`) — present but **inactive / no driver** |
| Internal display | eDP 1920×1200 |
| MUX | None (iGPU-only output) |
| RAM | 32 GB DDR5 |

---

## 3. Software

| Item | Value |
|---|---|
| macOS | Tahoe 26.7.3 (build 25G342) |
| Bootloader | OpenCore |
| WhateverXe | **0.8.6** (also tested 0.8.5 — see §4.2) |
| WhateverXe Graphics | 0.4.5 |
| AppleIntelTGLCompat | 0.8.1 |
| AppleIntelTGLGraphics | 16.0.32 |
| Lilu | 1.7.3 |
| SMBIOS | `MacBookPro16,1` |

### DVMT / framebuffer configuration

```
framebuffer-patch-enable   = 01000000
framebuffer-stolenmem      = 0000C003   (60 MB)
```

BIOS DVMT pre-allocated is fixed at 60 MB with no larger option available.

### boot-args (current, after AMFI migration)

```
keepsyms=1 -allow3d -disablegfxfirmware -igfxdvmt -ctrsmt
```

`csr-active-config = 0x803`

---

## 4. Experiments that rule out the obvious suspects

### 4.1 AMFI is NOT the cause

Originally the system ran **AMFIPass 1.4.1** — a version the WhateverXe README explicitly asks users to remove because of "Some image-conversion operations can crash applications".

We migrated to **AMFIAnchor 0.1.2** (2026-11-17), which is the recommended replacement:

- `AMFIAnchor.kext` + `AMFIAnchorInjector.kext` (codeless) placed immediately after Lilu
- `AMFIPass.kext` removed entirely
- boot-args stripped of `amfi=0x80`, `amfi_get_out_of_my_way=0x1`, `ipc_control_port_options=0`
- `csr-active-config` raised from `0x0A43` to `0x803`

**AMFIAnchor loaded perfectly:**

```
ioreg -r -c AMFIAnchor -l
  InstallStatus   = 1
  AnchorReady     = 1
  AnchorCount     = 1
  RejectedAnchors = 0
  Version         = 0.1.2
  LoadedAnchors   = ({"Identifier"="b00t0x","Provider"="org.b00t0x.AMFIAnchorInjector","SPKIBytes"=550})
```

`AMFIPass` is absent from `kextstat`. Apple's AMFI is fully enabled and the anchor path is working exactly as designed.

**Result: Geekbench 6 still hangs identically.** Therefore the crash has nothing to do with AMFI, AMFIPass, SIP level, or code-signing enforcement.

### 4.2 Not a 0.8.6 regression

Comparing the same crash across three configurations:

| Configuration | Crash signature | CCS ring state | Verdict |
|---|---|---|---|
| WhateverXe **0.8.5** + AMFIPass | `EXECLIST = 0x40003098` | `Start=0x0 / Head=0xfffffffc / End=0x28` | identical |
| WhateverXe **0.8.6** + AMFIPass | `EXECLIST = 0x40003098` | `Start=0x0 / Head=0xfffffffc / End=0x28` | identical |
| WhateverXe **0.8.6** + AMFIAnchor | `EXECLIST = 0x40003098` | `Start=0x0 / Head=0xfffffffc / End=0x28` | identical |

All three produce **byte-identical** register dumps. This is a stable, deterministic failure mode of the driver itself.

---

## 5. Where it fails: Geekbench 6 Compute

Geekbench 6 Compute **always** hangs on the **Horizon Detection** workload.

Observed timeline (one representative run, 20:08):

```
20:06:35  gpuRestart #1   RCS busy hang, ctx=1116, EXECLIST=0x40003098
20:06:46  gpuRestart #2   CCS hang
20:06:56  gpuRestart #3   CCS hang
20:07:10  gpuRestart #4   CCS hang
20:07:41  gpuRestart #5   CCS hang
20:08:01  gpuRestart #6   CCS hang
20:08:21  gpuRestart #7   CCS hang
20:09:01  gpuRestart #8   CCS hang
20:09:21  gpuRestart #9   CCS hang
20:09:32  gpuRestart #10  CCS hang
20:09:42  gpuRestart #11  CCS hang
20:07:26  WindowServer-2026-11-30-200726.ips
20:07:29  WindowServer_..._userspace_watchdog_timeout.spin
```

`WindowServer` is killed ~51 seconds after the first hang, and the machine must be hard-rebooted.

The UI freezes around **54 seconds** into the Geekbench Compute suite — consistent with Horizon Detection being the failing kernel.

---

## 6. Register state at the moment of hang

### 6.1 First hang — RCS (3D ring) hung

```
GFXREG_RCS_EXECLIST_STATUS      = 0x40003098   ← always this value
RCS Ring is: busy - in the ring <-- Appears hung
INSTDONE_CS                     = 0xffffffff
RCS Ring Start Offset           = 0x26a0
RCS Ring Head Offset            = 0x282c
RCS Ring End Offset             = 0x2858
IPEHR                           = 0x61040001   ← real value, not zero
-- Page Table Appears to be okay --
```

### 6.2 Subsequent hangs — CCS (compute ring) hung

```
RCS Ring is: NOT enabled - idle
CCS Ring Start Offset           = 0x00000000
CCS Ring Head Offset            = 0xfffffffc
CCS Ring End Offset             = 0x00000028
IPEHR                           = 0x00000000
INSTDONE_CS                     = 0x00000000
-- Page Table Appears to be okay --
```

### 6.3 Final state — all rings torn down except BCS

```
All RING_CTRL = 0 (disabled)
BCS alive: START = 0x40397000  head = tail = 0x34c8  wrap count = 12
GFXREG_RCS_EXECLIST_STATUS = 0x00000001
```

Note `Head Offset = 0xfffffffc` on CCS — the head pointer has wrapped to `-4`, which is the classic signature of a ring that has been reset without being properly re-initialized.

---

## 7. What DOES work — exhaustive negative results

To narrow the failure, I wrote a series of standalone Metal test programs (all with per-line `fsync` logging so results survive a hard freeze). **Every single one of them passes**, with zero GPU resets:

| Test | Load | Result |
|---|---|---|
| Compute throughput | 1 M elements × 10 604 iterations | PASS, ~10.4 GFLOP/s |
| Compute saturation | 16 M elements × 30 | PASS |
| Texture conversion | 2048² RGBA16F→RGBA8 × 60 | PASS |
| Long mixed compute | 18.1 s, 11 003 iterations | PASS |
| Render, independent CB | 10 / 50 / 100 draws | PASS |
| Render, one CB | 50 / 100 / 200 / 400 / **800** draws | PASS |
| Render, 4096² target | single triangle, 1 draw, exact pixel readback | PASS |
| Compute + render, same CB | 30 rounds (reused textures) | PASS |
| Compute + render, same CB | 30 rounds (new textures each round) | PASS |
| MPS Sobel | single | PASS |
| MPS GaussianBlur σ=2.0 | single | PASS |
| MPS Sobel ×5 | | PASS |
| MPS Sobel+Gaussian, same CB ×10 | | PASS |
| MPS Sobel+Gaussian, **20 rounds**, 3 new textures each | exact replay of the earlier crashed test | PASS |

**Additional MPS coverage (all PASS):**

```
MPSImageIntegral            PASS
MPSImageIntegralOfSquares   PASS
MPSImageThresholdBinary     PASS
MPSImageErode               PASS
MPSImageDilate              PASS
MPSImageMedian              PASS
MPSImageConvolution         PASS
MPSImageBilinearScale       PASS
MPSImageLanczosScale        PASS
MPSImageBox                 PASS
MPSImageTent                PASS
```

**Important:** one earlier combined stress run (render + MPS, 4 stages) *did* crash, producing `EXECLIST = 0x40002098` — a one-bit variant of `0x40003098`. But when each stage is replayed individually, everything passes.

This strongly suggests the failure is **cumulative**: not any single operation, but total submitted GPU work / ring pressure reaching a threshold.

---

## 8. MPS features that are unavailable on this GPU

Three MPS facilities cannot be used at all under WhateverXe on `0x46A6`:

| Facility | Observed behaviour |
|---|---|
| `MPSImageHistogram` | initializer returns **nil** → object cannot be created |
| `MPSImageHistogramEqualization` | initializer returns **nil** → object cannot be created |
| `MPSImageFindKeypoints` | Metal assertion: `Source texture type (55) is unsupported` |

These are CPU-side failures, but they indicate that MPS's feature-detection and histogram paths are not correctly supported by the driver stack. Applications that rely on them (image processing / computer vision) will fail.

---

## 9. Questions for the maintainer

1. **Is `GFXREG_RCS_EXECLIST_STATUS = 0x40003098` a known indicator?** It appears identically across WhateverXe 0.8.5 and 0.8.6, with AMFIPass and with AMFIAnchor. If this value encodes a specific fault (e.g. exec-list address overflow, context switch failure), knowing its meaning would help pinpoint which GPU state is being corrupted.

2. **Is the CCS ring sizing configurable?** The CCS hang consistently shows `Head = 0xfffffffc`, i.e. the head pointer wrapped to `-4` and never recovered. If the compute ring is undersized for bursty submission patterns, increasing it might avoid the deadlock.

3. **Does WhateverXe deliberately not support MPS histogram / feature detection?** If so, that should be documented; if not, those paths may be worth investigating, since real-world CV workloads (and Geekbench) depend on them.

4. **Is there any known workaround?** E.g. a driver flag to serialize compute and render queues, to disable a specific fast path, or to limit in-flight submissions.

---

## 10. Attached evidence

`whateverxe_ccs_evidence_20261130.zip` (425 KB) contains:

- 16 × `gpuRestart-*.ips` spanning 0.8.5 (morning) and 0.8.6 (evening) runs
- `WindowServer-2026-11-30-194819.ips`
- `WindowServer_..._userspace_watchdog_timeout.spin`

Additional test programs referenced in §7 are plain Swift files using only Metal and MetalPerformanceShaders; they can be provided on request.

---

## 11. Impact

Everyday desktop usage (browser, office, video playback, Xcode UI) is completely stable — no hangs observed during normal work. The failure only appears under **sustained, high-intensity GPU compute**. Hardware video decode is verified working at 930 fps. Metal is functional at full expected throughput for short bursts.

In other words: **the driver is 95% there, but cannot survive a compute benchmark.**
