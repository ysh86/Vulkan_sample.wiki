Welcome to the Vulkan_sample wiki!

## Benchmark
* GFLOPS: fma vec4x64x16=4096[times] x 2[mull,add] x W:1024 x H:1024x2 -> 17.18[GFLOP/dispatch]
* VRAM: uint32 x W:1024 x H:1024x2 = 8[MiB] -> 8 x 3[src0,src1,dst] -> 24[MiB/dispatch]

## Vulkan 1.x
| dGPU | OS | vk (driver) | fma [GFLOPS] (msec) | VRAM [GB/s] | PCIe [GB/s] | GFLOPS% (boost) | VRAM% |
|---------|----|--------------|----------------------|-------------|-------------|-----------------|-------|
| NVIDIA GeForce RTX 2060 Super        | Win 11 24H2 | 1.4.303 (576.52) | 6377(43.1/16) | 391.0 | 19.50 | 99(89) | 87 |
| NVIDIA GeForce RTX 2060 Super        | Win 10/11 | 1.2.142 (456.71)   | 6359(2.70)    | 364.1 | 18.19 | 99(89) | 81 |
| NVIDIA GeForce RTX 2060 Super        | Linux  | 1.2.155 (460.73)    | 6383(2.69) | 364.8 | 18.19 | 100(89) | 81 |
| NVIDIA GeForce GTX 1060 6GB          | Win 10 | 1.2 () | () |  |  | () |  |
| NVIDIA GeForce GT 1030               | Win 10 | 1.2.142 (456.71) | 1229(14.0) | 38.33 | 4.176 | 126(105) | 80 |
| AMD Radeon RX 550 640SP              | Win 11 24H2 | 1.3.217 (2.0.233)| 1498(183/16) | 76.92 | 8.038 | 106(98) | 80 |
| AMD Radeon RX 550 640SP              | Win 11 | 1.2.188 (2.0.198)   | 1498(11.5) | **65.54** | 7.838 | 106(98) | **68** |
| AMD Radeon RX 550 640SP              | Win 10 | 1.2.133 (2.0.137)   | 1498(11.5) | **62.20** | 7.819 | 106(98) | **65** |

| iGPU | OS | vk (driver) | fma [GFLOPS] (msec) | VRAM [GB/s] | pinned [GB/s] | GFLOPS% | VRAM% |
|---------|----|--------------|----------------------|-------------|-------------|-----------------|-------|
| Intel UHD Graphics 730 (Rocket Lake Gen12) | Win 11 24H2 | 1.3.275 (0.405.1238)| 495(555/16) | 41.03 | 40.52 | 99 | 80 |
| Intel UHD Graphics 730 (Rocket Lake Gen12) | Win 11 | 1.2.184 (0.402.1613)| 268(64.0) | 39.76 | 37.50 | **54** | 78 |
| Intel UHD Graphics 610 (Comet Lake Gen9.5) | Win 11 | 1.2.187 (0.402.1730)| 200(86.0) | **23.47** | 22.86 | 99 | **46** |
| Intel HD Graphics 530 (Skylake Gen9), DDR4 | Win 11 25H2 | 1.3.215 (0.404.2115)| 420(655/16) | 26.28 | 25.21 | 95 | 77 |
| Intel HD Graphics 530 (Skylake Gen9), DDR3 | Win 11 24H2 | 1.3.215 (0.404.2115)| 420(655/16) | 19.54 | 19.39 | 95 | 76 |
| Intel HD Graphics 530 (Skylake Gen9) | Win 11 | 1.2.170 (0.402.1274)| 381(45.1) | 20.83 | 18.69 | 94 | 81 |
| Intel HD Graphics 530 (Skylake Gen9) | Win 10 | 1.2.154 (0.402.743) | 381(45.1) | 21.30 | 19.06 | 94 | 83 |
| QUALCOMM Adreno 530                  | Android 10 | 1.1.87 (512.384.0) | 124(138.9) | 5.387 | 5.131 |  |  |
| Arm Mali-G31 MP2                     | Android TV 10 | 1.1.117 (21.0.0) | 4.60(3736) | 4.130 | - |  |  |