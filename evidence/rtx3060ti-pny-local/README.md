# Local fork evidence — PNY GeForce RTX 3060 Ti 8GB GDDR6 (`10de:2486`)

This directory holds evidence collected for the local fork on ONE machine:

| Item | Value |
| :--- | :--- |
| GPU | PNY GeForce RTX 3060 Ti 8GB GDDR6 (GA104, `10de:2486`, subsys `196e:1373`, 200 W, VBIOS `94.04.38.80.11`) |
| Machine | ASUS TUF B450M-PRO GAMING (BIOS 3802), Ryzen 7 5700X, Windows 11 build 26300 |
| Driver | 621.47 |
| Local profile | `LOCAL-248610de-1373196e-ca2745e4` |

## Successful cold boot (2026-12-24 21:23:44)

`REPORT.TXT` produced by the child on the USB stick (14,577 bytes, SHA-256
`2a36dfb77569fc2dc5873baec80ae5b7360f001c65adf98a39f1a6acfe686c37`):

- `CHECK stage=assets status=0` and 5 verified assets
- `pre-FLR selectors: ss0=0x88888888 expected=0x88888888 ss1=0x8 expected=0x8`
- `transaction result=0 containment=0 started=1 quiesced=1 fault=0 retained=0 maps=0 FLR=1`
- `FINAL status=0 stage=transaction attempted=1 driver_release=0 clean=1`

Windows then started with driver 621.47 working and `nvidia-smi` responding. The
raw report is kept verbatim in [`AUTO000000-REPORT.txt`](AUTO000000-REPORT.txt);
it is not needed to reproduce the build.

## Tensor throughput — unlocked session (exploratory)

`benchmark-unlocked-run1.json` is the raw stdout of
`benchmark/compute-benchmark-3060ti.cu` (4096 x 4096 GEMM, 30 samples, 2 s warmup,
ones inputs, mathematical reference checked). It ran in the same unlocked boot
session (21:23:44), with CUDA runtime 13050, cuBLAS 130400 and driver 621.47:

| Mode | Median (ms) | TFLOPS |
| :--- | ---: | ---: |
| `fp32_pedantic` | 14.676864 | 9.36 |
| `fp16_tensor_fp32_accumulate` | 2.224096 | 61.80 |
| `bf16_tensor_fp32_accumulate` | 2.607616 | 52.71 |
| `tf32_tensor_fp32_accumulate` | 4.487664 | 30.63 |

Caveats:

- The GPU was shared with local desktop/AI processes (e.g. `basalt.exe`). Later
  runs during the same session showed heavy contention and were discarded.
- **The stock baseline (normal boot without the unlock stick) has not been
  measured yet.** The utility script's fixed ~55 TFLOPS figure is a generic GA104
  baseline used for its uplift estimate, not a measured 3060 Ti value. The
  acceptance criterion is the uplift between stock and unlocked using the same
  executable and comparable GPU-idle conditions.
- Nothing here proves behaviour on other cards, BIOS versions, USB sticks or
  other machines.

## Benchmark source and build

Source: `benchmark/compute-benchmark-3060ti.cu` (same four-mode protocol as
`compute-benchmark-3070ti.cu`, device-name gate changed to `NVIDIA GeForce RTX 3060 Ti`).

```powershell
# From a VS Build Tools x64 environment with CUDA Toolkit 13.2 installed:
nvcc -O2 -arch=sm_86 -L"%CUDA_PATH%\lib\x64" -o benchmark\build\compute-benchmark-3060ti.exe benchmark\compute-benchmark-3060ti.cu -lcublas
# Make sure cublas64_13.dll is on PATH (CUDA Toolkit bin\x64) and run with the GPU idle:
.\benchmark\build\compute-benchmark-3060ti.exe
```
