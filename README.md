# Welcome to my profile

I'm **Zancx** — an AI systems & inference optimization engineer pushing local MoE LLMs way past what consumer and old enterprise hardware is supposed to do.

From squeezing local models onto Dell R710s and heterogeneous home meshes to writing custom AVX2 / NVFP4 CPU-offload kernels and speculative-decoding optimizations for Blackwell GPUs.

---

## Featured Work

### [basalt-rtx5070-opt](https://github.com/sudo-zancx/basalt-rtx5070-opt) — Qwen4-35B-A3B on RTX 5070 12 GB
Reproducible optimization suite, source patches, 5-run benchmarks, and Windows `sm_120` release factory built on top of [`jesdga95/basalt`](https://github.com/jesdga95/basalt):
- **+35.8% conversational / +21.8% prose** (100% exact-quality production profile — `125.2 / 241.4 / 99.6 tok/s`, **-35.2% PCIe swap traffic**)
- **2.38x conversational / 382.3 tok/s structured** (experimental `--route-tail-skip 2` + renormalized pruning, 3/3 quality audit pass)
- Custom packed-integer AVX2 NVFP4 kernel, swap de-thrashing, DFlash2 `T=16` calibration, and dual-256K Elastic KV support

### Upstream Contributions to [`jesdga95/basalt`](https://github.com/jesdga95/basalt)
- **[PR #2479](https://github.com/jesdga95/basalt/pull/2479)** — *Bitwise-exact (`std::memcmp == 0`) vectorized UE4M3 scale decode & parallel abs LUT in `nvfp4_avx2_rows.inc`* (`-32.4%` T=1 / `-39.5%` T=2 gate/up kernel latency, 24/24 unit tests passing)
- **[Issue #2435](https://github.com/jesdga95/basalt/issues/2435#issuecomment-7658187773)** — *Empirical DFlash2 norm-calibration & acceptance-rate audit* (`4.92 → 6.27 tok/win`, `+27.4%`)

### Earlier Builds & Distributed Lab
> Engineering a local inference pipeline for **Qwen3-30B** at 20 tok/s on constrained hardware utilizing MoE offloading. ( On a GPU-less R710 Enterprise Server.. )

> Building a **Mesh System** connecting heterogeneous machines — **Dell R710 · Mac Mini M4 · RTX 2060 Desktop** — sharing compute and specialized strengths for distributed local AI.

---

## Current Lab Rig
- **GPU:** NVIDIA GeForce RTX 5070 12 GB (Blackwell `sm_120`, native NVFP4)
- **Platform:** Upgrading from Ryzen 5 5600 / DDR4 / PCIe 3.0 → **Ryzen 9 9900X (12C Zen 5 AVX-512) / DDR5-6000 / X870E PCIe 5.0** *(benchmarks & `v0.7.3-opt.2` incoming)*

---

## Things to know
> - I love Rick and Morty
> - I love sound systems (5.1, Dolby Atmos, etc.)
> - Undoubtably the best film I've ever watched is War Machine (yes the stupid war film with the Reacher in it)
