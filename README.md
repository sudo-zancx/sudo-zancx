# Welcome to my profile, wanderer...

I'm **Zancx**, an AI systems and inference optimization engineer pushing local MoE LLMs way past what consumer and old enterprise hardware is supposed to do.

From squeezing local models onto Dell R710s and home meshes to writing custom AVX2 / AVX-512 NVFP4 kernels and speculative-decoding optimizations for Blackwell GPUs, I love making frontier models fly on real hardware. Feel free to explore, fork, or open an issue!

---

## Featured Work

### [basalt-rtx5070-opt](https://github.com/sudo-zancx/basalt-rtx5070-opt): Qwen4-35B-A3B on RTX 5070 12 GB
Reproducible optimization suite, source patches, 5-run benchmarks, and Windows `sm_120` release factory built on top of [`jesdga95/basalt`](https://github.com/jesdga95/basalt):
- **+35.8% conversational / +21.8% prose** (100% exact-quality production profile: `125.2 / 241.4 / 99.6 tok/s`, **-35.2% PCIe swap traffic**)
- **2.38x conversational / 382.3 tok/s structured** (experimental `--route-tail-skip 2` + renormalized pruning, 3/3 quality audit pass)
- Custom packed-integer AVX2 NVFP4 kernel, swap de-thrashing, DFlash2 `T=16` calibration, and dual-256K Elastic KV support

### Upstream Contributions to [`jesdga95/basalt`](https://github.com/jesdga95/basalt)
- **[PR #2508](https://github.com/jesdga95/basalt/pull/2508):** *Official #1 Windows RTX 5070 `community-1` benchmark* (`369.0 tok/s` overall decode, `526.6` struct, `210.8` conv, `9,312 tok/s` 64K prefill on Ryzen 9 9900X + PCIe 5.0)
- **[PR #2507](https://github.com/jesdga95/basalt/pull/2507):** *Bitwise-exact (`std::memcmp == 0`) AVX-512 `TokBlk` pre-packing, hoisted sign mask, and adaptive SIMD UE4M3 scale decode in `nvfp4_avx512.cpp`* (`-8.92%` T=1 to **`-12.09%`** T=8 gate/up latency on Ryzen 9 9900X, 46/46 tests passing)
- **[PR #2479](https://github.com/jesdga95/basalt/pull/2479):** *Bitwise-exact (`std::memcmp == 0`) vectorized UE4M3 scale decode & parallel abs LUT in `nvfp4_avx2_rows.inc`* (`-32.4%` T=1 / `-39.5%` T=2 gate/up kernel latency, 24/24 tests passing)
- **[Issue #2435](https://github.com/jesdga95/basalt/issues/2435#issuecomment-7658187773):** *Empirical DFlash2 norm-calibration & acceptance-rate audit* (`4.92 → 6.27 tok/win`, `+27.4%`)

### Earlier Builds & Distributed Lab
> Engineering a local inference pipeline for **Qwen3-30B** at 20 tok/s on constrained hardware utilizing MoE offloading.

> Building a **Mesh System** connecting heterogeneous machines (**Dell R710 · Mac Mini M4 · RTX 2060 Desktop**), sharing compute and specialized strengths for distributed local AI.

---

## Current Lab Rig
- **GPU:** NVIDIA GeForce RTX 5070 12 GB (Blackwell `sm_120`, native NVFP4)
- **Platform:** AMD Ryzen 9 9900X (12C Zen 5 AVX-512) · MSI X870E · 32 GB DDR5-6000 (`60.6 GB/s`) · PCIe 5.0 x16 (`56.7 GB/s` H2D)

---

## Things to know
> - I love Rick and Morty
> - I love sound systems (5.1, Dolby Atmos, etc.)
> - Undoubtably the best film I've ever watched is War Machine (yes the stupid war film with the Reacher in it)