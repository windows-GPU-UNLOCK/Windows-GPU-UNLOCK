# ASRock B450 Steel Legend / Gigabyte RTX 3070 8GB (LOCAL USB route)

[Related compatibility issue: upstream #664](https://github.com/windows-GPU-UNLOCK/Windows-GPU-UNLOCK/issues/664)

---

### Evidence type

Supervised hardware unlock experiment — one full-shutdown USB EFI run on one machine, with matched before/after 4096×4096 cuBLAS GEMM benchmarks (3 trials each). This is a machine-specific compatibility report, not a claim of general board or model-wide support.

### Reviewed hardware and OS inventory

- **Board:** ASRock `B450 Steel Legend`
- **BIOS:** American Megatrends Inc. `P4.60` (2022-10-19)
- **CPU:** AMD Ryzen 7 5800X3D 8-Core Processor (no iGPU)
- **OS:** Microsoft Windows 11 Pro `10.0.26300` (Build `26300`)
- **GPU:** NVIDIA GeForce RTX 3070 (Gigabyte, 3-fan cooler with side LCD display)
- **Windows-reported PCI identity:** `10de:2484`, subsystem `1458:4069` (`0000:0b:00.0`)
- **VBIOS version:** `94.04.25.80.96` (stock; no cross-flash)
- **Driver during Windows capture & benchmarks:** NVIDIA `610.88` (WMI `32.0.16.1088`), CUDA `13.3`

### Physical display connection and available adapters

- Single monitor connected via HDMI directly to the RTX 3070.
- No integrated GPU (Ryzen 7 5800X3D) and no secondary display adapter.

### Pre-boot CSM / BME finding

- **Initial probe attempt (`DIAG00.TXT`, CSM Enabled):** The generic read-only probe stopped before reading `PROM.BIN` with `incomplete reason=probe-unreviewed-envelope status=0x8000000000000003` (`capture-complete=0`). `cfg dwords` showed `cfg[1] = 0x00100007` (PCI Command `0x0007`, Bus Master Enable `BME=1`).
- **Resolution (CSM Disabled):** Disabling **CSM (Compatibility Support Module)** in BIOS (`Boot -> CSM -> Disabled`) changed pre-boot PCI Command to `0x0003` (`BME=0`). Two subsequent full-shutdown probe runs (`DIAG01.TXT`, `DIAG02.TXT`) completed cleanly (`capture-complete=1`) and passed `research/profile/check-compatibility.py` with `status: candidate`.

### Source, build, and LOCAL profile provenance

- **Upstream commit:** `482596e329eea9a197279c32cb215a9530a13cf3` (unmodified source)
- **Toolchain:** LLVM `clang` / `lld-link` `20.1.8`, MSVC Build Tools 2022 (`17.14.47`), Python `3.11.4`
- **Generated profile:** `LOCAL-248410de-40691458-08bda764`
  - `profile-local.h` SHA-256: `afdcf1a350ef961ff23664e3159ca97adfe025660eee0ae6342ac15457791a65`
  - `PROM.BIN` SHA-256: `08bda7646e696819df8f620332e73cc60bdcf1a11a45463a72de6691656ef9f2`
  - `nvgop` (`IMG47.BIN`, `60009`, `.text` 146,818 bytes) SHA-256: `d045cee2113e461c7c678ec21542b1d0f18356765c0fc6a0bf2dcf824088e011`
  - `edid` (`IMG07.BIN`, 8,288 bytes) SHA-256: `c5ec5486d0a136f8e8aa2340231bb177de6cb948b188ecf20c9fa3de15b813ae`
  - Host validation (`research/profile/test-profile.ps1`): **22 / 22** local-profile host jobs passed (`HardwareAccess=false`, `TreeSha256`: `bf4b33d3b94ab56f585b7a50613bd16b519243d81862264a0abd85f53e2e76ba`)
- **USB unlock package:**
  - Mode: `single-rtx-headless-unlock-then-windows-usb`
  - Wrapper (`EFI\BOOT\BOOTX64.EFI`, 41,984 bytes) SHA-256: `f875d71c53c089a55ad2f28ae2a52c9efd00f64546825c4a55fd4ffd5be0c984`
  - Child (`EFI\WindowsGPUUnlock\UNLOCK-HEADLESS.EFI`, 69,120 bytes) SHA-256: `7835d05bdfd2ba8d4465436788f690e40e9cf9bfff4b7dcd37682acc34a43d38`
  - No EFI binaries, `profile-local.h`, PROM/VBIOS dumps, or firmware assets are attached.

### Windows outcome and transaction evidence

- **Boot route:** Supervised FAT32 USB boot via ASRock `F11` boot menu after full shutdown (`HiberbootEnabled=0`, Secure Boot disabled, CSM disabled).
- **Windows outcome:** `direct-usable` — Windows 11 started directly with usable HDMI display output and NVIDIA driver `610.88` active.
- **Handoff (`HLS000000.TXT`):** `internal-handoff-v1`, `pre-release-cold-check`, `full-preparation-result`, `automatic-unlock-start-Esc-cancels`, `original-unlock-return`, `full-windows-start`, `verify-complete`, and `windows-close-files-next-then-final-verify-and-StartImage` all completed with `status=0x0000000000000000`.
- **Transaction (`AUTO000000/REPORT.TXT`):**
  - Pre-reset poll timeout tolerated per HW bug 3419321 (`reg=0x8400f4`), followed by clean Falcon reset and DMA.
  - `selector intent: SS0target=0x88888888 SS1entry=0x7 SS1target=0x8 (one SS1 write)`
  - `pre-FLR selectors: ss0=0x88888888 expected=0x88888888 ss1=0x8 expected=0x8`
  - `PCIe FLR returned: result=0`
  - `post-FLR GFW result: error=0 pci=0x248410de ... SS0=88888888 SS1=00000008`
  - `BME containment: attribute_status=0 hardware_status=0 command=0x3 cached=0x300 pending=0`
  - `transaction result=0 containment=0 started=1 quiesced=1 fault=0 retained=0 maps=0 FLR=1`
  - `FINAL status=0 stage=transaction attempted=1 driver_release=0 clean=1`

### Matched before/after compute benchmark

Measured on the same machine, OS, driver (`610.88`), and PCI location (`0000:0b:00.0`) using a 4096×4096 cuBLAS GEMM binary built from `benchmark/compute-benchmark-3070ti.cu` (adapted only for the `"NVIDIA GeForce RTX 3070"` device name string) against the isolated CUDA `12.6` / cuBLAS `12.6.0` redistributables (`30` samples, `2s` warmup, `reference_checked=true`, `tf32_allowed=true`), 3 trials before unlock and 3 trials after unlock:

| Mode | Before Median (TFLOPS) | After Median (TFLOPS) | Ratio |
|---|---:|---:|---:|
| `fp32_pedantic` (control) | `14.110` | `14.330` | `1.016×` |
| `fp16_tensor_fp32_accumulate` | `42.977` | `80.684` | **`1.877×`** (+87.7%) |
| `bf16_tensor_fp32_accumulate` | `43.212` | `80.927` | **`1.873×`** (+87.3%) |
| `tf32_tensor_fp32_accumulate` | `21.870` | `42.088` | **`1.924×`** (+92.4%) |

Raw per-trial values are recorded in [`benchmark-summary.json`](benchmark-summary.json).

### Not established

- Only **1 supervised full-shutdown unlock boot** was performed.
- Repeated cold-boot reliability, warm restart through the USB route, sleep/hibernate resume, internal-ESP boot, Secure Boot enabled, multi-monitor configurations, long-term stability, and games/anti-cheat compatibility were **not tested**.

### Public report review

All files in this directory were checked for hostnames, usernames, serials, device/partition UUIDs, local file paths, and trailing whitespace. No EFI binaries, PROM/VBIOS dumps, or firmware assets are included.
