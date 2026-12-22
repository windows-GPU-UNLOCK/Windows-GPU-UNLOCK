# Alienware Aurora Ryzen Edition 0TYR0X / Dell OEM RTX 3090 — four-child EDID local-profile evidence

## Provenance and build scope

Contributor-reported results from one physical machine on 2026-12-22. This is
experimental local-profile evidence, not a reviewed machine profile and not a
maintainer-operated hardware test. The EFI hashes in [summary.json](summary.json)
depend on this machine's generated `profile-local.h` and are not expected hashes
for any other machine.

The read-only probe was built from the main-branch ZIP downloaded on 2026-12-22.
The folder was not a git checkout, so the exact ZIP commit is not recorded. The
probe used only the generic read-only mode (`research/profile/build-probe.ps1`,
`-DGU_PROBE_GENERIC`, automatic bus discovery) with official LLVM 20.1.8
`clang`/`lld-link` and Python 3.12.14. Probe EFI SHA-256:
`211043c79ec75e617848d3da5ae4b753a596c9fcc315d204115fe77a62e87c6b`.
Two complete captures came from separate full shutdowns, each booted once from
the firmware boot menu and returned to Windows without intervention.

Upstream main refused both captures with `console topology requires 1..2 unique
NVIDIA-owned display children`. For the profile/test/package stages the
contributor locally ported the core admission and runtime handling from PR #177
(branch head `5f0d18b4f171cbc61f08088feee014ee9012ba1e`, approved by a maintainer,
open and unmerged at the time) onto the local main snapshot. Production-relevant
edits were limited to:

- `research/profile/make-profile.py`
- `internal-boot/unlock/machine-profile.h`
- `internal-boot/unlock/local-profile.ps1`
- `internal-boot/boot/full-release.c`
- `internal-boot/boot/make-console-fixture.py`
- `internal-boot/boot/test_full.c` and `internal-boot/boot/test_headless_full.c`
- matching expectations in `research/profile/test_local_topology.py` and
  `internal-boot/unlock/tests/test_gpu_families.py`

`proven.json` was not edited. No hardware identity, PROM, firmware-code,
ownership, path, count-mismatch or cleanup gate was relaxed. Additional local-only
changes were test-harness workarounds for Smart App Control blocking freshly
compiled unsigned test binaries (timestamped local signing with bounded retry in
`research/profile/test-profile.ps1`, `research/profile/host.ps1`,
`research/profile/test_gpu_path_contract.py` and `benchmark/build.ps1`). Those
shims do not change test expectations or the firmware under test and are not
proposed as upstream code.

## Authorship

The report was prepared with AI assistance from the operator's real local
outputs. All hardware operations were performed interactively on this physical
machine by its operator. This evidence PR does not claim upstream support.

## Machine

Alienware Aurora Ryzen Edition, motherboard `Alienware 0TYR0X`, BIOS `2.8.0`
(release 2024-03-26), AMD Ryzen 9 5950X (16 cores / 32 threads, no iGPU),
31.9 GB usable RAM as 2 x 16 GB DDR4-3200. UEFI boot. Secure Boot was enabled
initially and disabled in firmware for the experiment; Fast Startup was already
disabled. The staging script recognized the system volume as not actively
BitLocker-protected.

| Common GPU/platform item | Recorded value |
|---|---|
| Card | Dell OEM NVIDIA GeForce RTX 3090, 24 GB, factory-fitted; never cross-flashed |
| PCI identity | `10de:2204`, subsystem `1028:3880`, revision `a1` |
| GPU BDF | `0000:0b:00.0` (segment 0, bus 11, device 0, function 0) |
| Chip / VRAM register | `0xb72000a1` / `0x6000` MiB (24576 MiB) |
| Compute capability | 8.6 |
| BAR0 | `0xfa000000`-`0xfaffffff`, 16 MiB |
| VBIOS / PROM SHA-256 | reported VBIOS `94.02.59.00.d6` / `9f8d2c03001a385537cec037024e872aa7f8cf2b8bbf16a88bd637b1b55eb126` |
| Motherboard / BIOS | Alienware `0TYR0X` / `2.8.0` |
| CPU | AMD Ryzen 9 5950X |
| Recorded Windows / driver | Windows 11 Pro 26300 / NVIDIA 621.14 (WMI `32.0.16.2114`) |
| UEFI / Secure Boot | x64 / disabled for the experiment |
| Selector profile | `entryLatchedSs1Full`; targets SS0 `0x88888888`, SS1 `0x8` |

One BenQ EW3270U monitor is connected directly to the RTX 3090; Windows WMI
reports it as the only active monitor with `VideoOutputTechnology=5` (HDMI).
There is no other GPU or integrated display adapter.

The firmware graph differs from the physical monitor count. Both captures saw
exactly one NVIDIA display controller, one physical GOP, and **four unique
NVIDIA-owned display children** under the RTX PCI handle. An EDID driver was
bound (`BY_DRIVER`) to all four. Console is non-aggregate:
`GU_NO_EDID_DRIVER 0`, `GU_LOCAL_CONSOLE_AGGREGATE 0`,
`GU_LOCAL_CHILD_COUNT 4`. The bound `nvgop` is version `0x60010`; its loaded
`.text` is 134451 bytes with SHA-256
`615b37a708b1894e18d7fa60cfcdacaa4d8b598863a10b8103d231a595847b2b`,
which is in the reviewed envelope.

## Captures and generated profile

| Item | Value |
|---|---|
| `DIAG00.TXT` | 461771 bytes, SHA-256 `85f4dcebc4d4d651559f32c7f169bec3da501336bcd009a85357aa9f06e2e6c0` |
| `DIAG01.TXT` | 461771 bytes, SHA-256 `e19a98a1ce1e9d339c813b2cfeb59e6c55116a2b1bca59cb37d693adebf785f6` |
| Capture result | Both `capture-complete=1`, `diagnostic-result status=0x0000000000000000` |
| PROM | `PROM.BIN` 1 MiB, SHA-256 matches both capture records and `GU_PROM_SHA256` |
| FWSEC-FRTS | located by the production host parser at offset `0x412e0`, size `0xe700` |
| Generated profile | `LOCAL-220410de-38801028-9f8d2c03` |
| Local profile header SHA-256 | `9f364c9306648422fc0320b5b510c2e91a5fbf148845115bb1932d53bc5cb249` |
| Captured EDID driver text | 14006 bytes, SHA-256 `8a5555ed1807fa8f3620d08454d1c6ebe2d6f1538737e63f2be292470ae95278` |

All 22 local-profile host jobs matched expectations against the real captures,
PROM and the five hash-verified assets, including the complete driver-release
replay with EDID on the real four-child graph (`PASS headless full-release
checks: 8222`). Evidence format 2 records `AllPassed=true` and
`HardwareAccess=false`: these are RAM-only mock/replay jobs.

## Recorded hardware run

Route: headless wrapper/child from a FAT32 Samsung Type-C USB stick
(`GU_USB_MEDIA`, not made a default boot device, no firmware boot entry
registered). Staged package:

| Artifact | Bytes | SHA-256 |
|---|---:|---|
| Wrapper `EFI\BOOT\BOOTX64.EFI` | 41984 | `986475d7addcfd7a76e6be1cb9eea3f72ecb8ef829480b6866424453507aaee1` |
| Child `EFI\WindowsGPUUnlock\UNLOCK-HEADLESS.EFI` | 69120 | `ee3696a3160a7a72906ec70df98bae1c1a2e9f956b134b5dbf0959392b2b4aab` |

One supervised unlock boot was performed from a full shutdown through the
firmware boot menu. It produced `AUTO000000` and `HLS000000`:

```text
cold observed: profile=entryLatchedSs1Full chip=0xb72000a1 memory=0x6000 SS0=0x40000114 SS1=0x1
post-FLR SEC2 reset released, GSP halted, BME=0 pending=0 WPR2=1ffffe00:00000000 SS0=88888888 SS1=00000008
transaction result=0 containment=0 started=1 quiesced=1 fault=0 retained=0 maps=0 FLR=1
FINAL status=0 stage=transaction attempted=1 driver_release=0 clean=1
```

The wrapper log records `full-preparation-result`, `original-unlock-return`,
`full-windows-start`, `verify-complete` and the final Windows `StartImage`
records, all status 0. Windows started directly with a usable display and no
manual recovery. After return, `nvidia-smi` reported the RTX 3090 normally,
driver 621.14, `GPU Recovery Action: None`; no `nvlddmkm`/display/PCI/WHEA error
events were found in the System log since that boot. See
[report-excerpt.txt](report-excerpt.txt) for selected log lines. Raw handle
graphs, PROM/IMG dumps, firmware assets and driver dumps are not included.

## Measurements

Current unlocked state only; no same-machine locked baseline was taken.

The repository benchmark built successfully with CUDA 12.6, but this host's
Smart App Control blocked launching the freshly built unsigned benchmark
executable even after local timestamp signing. The contributor therefore called
the same official CUDA 12.6.37 / cuBLAS 12.6.0.22 DLLs obtained by
`benchmark/setup.ps1` directly through Python `ctypes`, reproducing the four
modes and protocol of `benchmark/compute-benchmark-3090.cu`: n=4096 all-ones
inputs, 2 s warmup, 30 GPU-event-timed samples per mode, output first/last
elements checked equal to 4096. This is an equivalent local harness, not a run
of the repository benchmark executable.

`NVIDIA_TF32_OVERRIDE` was unset. FP32 pedantic used `cublasSgemm`; FP16/BF16
used Tensor-op `cublasGemmEx` with FP32 accumulation and FP32 output; TF32 used
`cublasGemmEx` with `CUBLAS_COMPUTE_32F_FAST_TF32`.

| Mode | Median ms | TFLOPS |
|---|---:|---:|
| FP32 pedantic (control) | 5.428720 | 25.32 |
| FP16 Tensor / FP32 accumulate | 1.102848 | 124.62 |
| BF16 Tensor / FP32 accumulate | 1.067008 | 128.81 |
| TF32 Tensor / FP32 accumulate | 2.117120 | 64.92 |

One 30-sample run per mode in one unlocked boot session. For external context
only, the published `evidence/x570e-3090-usb/summary.json` reports on a different
RTX 3090: locked -> unlocked FP16 70.72 -> 130.31, BF16 70.53 -> 133.15, TF32
36.34 -> 68.17 TFLOPS, with FP32 control 26.71 -> 26.45. This machine's unlocked
values are 3-5 % lower in all four modes including the FP32 control. Those
cross-machine numbers are not a controlled local uplift for this card.

## Not established

Upstream acceptance or support; repeated unlock cold boots; warm restarts; sleep
or hibernate resume; stability; default boot-order behavior; any locally
controlled locked-baseline speedup; any other board, subsystem or BIOS version.
Excluded: PROM image, raw probe and handle-graph logs, driver dumps, firmware
assets, partition/disk identifiers, serials, UUIDs and personal paths.
