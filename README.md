<h1 align="center">Welcome to my profile, wanderer...</h1>

<p align="center">
  <b>Zancx</b> | AI Inference, GPU Kernel & Multimodal Agent Systems Engineer
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++20" />
  <img src="https://img.shields.io/badge/Apple_Silicon-Metal_3.1%2B-111111?style=flat-square&logo=apple&logoColor=white" alt="Apple Metal" />
  <img src="https://img.shields.io/badge/CUDA-Blackwell_sm__120-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA Blackwell" />
  <img src="https://img.shields.io/badge/SIMD-AVX--512_%7C_AVX2-ED1C24?style=flat-square&logo=amd&logoColor=white" alt="AVX-512 / AVX2" />
  <img src="https://img.shields.io/badge/Quantization-NVFP4_%7C_MoE-6E40C9?style=flat-square" alt="NVFP4 MoE" />
  <img src="https://img.shields.io/badge/Training-Multimodal_LoRA-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="Multimodal LoRA" />
</p>

I push local Mixture-of-Experts LLMs and multimodal agents way past what consumer silicon and old enterprise gear are supposed to do.

From writing zero-dependency Apple Metal and AVX-512/AVX2 NVFP4 kernels from scratch, to squeezing 35B MoE models onto 12 GB Blackwell GPUs and Unified Memory Macs, to fine-tuning native vision-and-action LoRAs for real-time desktop control, I love making frontier AI fly on real hardware. Feel free to explore, fork, or open an issue!

---

## Flagship Projects

### [Obsidian (`v0.6.0`)](https://github.com/sudo-zancx/obsidian) - Zero-Dependency C++20 & Apple Metal MoE Engine
Native `.basalt` v2 NVFP4 Mixture-of-Experts inference engine built from scratch for **Apple Silicon Unified Memory (M5 Max 36 GB / 48 GB)** with 16 KiB zero-copy `mmap` and zero format conversion:
- **Hardware `simdgroup_matrix` (`16x32x32`) NVFP4 MoE MMA:** cut MoE compute `2.3x-2.9x`, pushing live agent prefill to **`454.6 tok/s`** across `672K+` real-world tokens with `kMaxBatch=128` batched GDN & QSA kernels
- **100% GPU-Resident MoE Experts:** fits `Qwen4-35B-A3B` (`32.02 GiB`) cleanly on 36 GB and 48 GB Macs via Layer-1 PLE NVMe-LRU streaming (`1,152 B/token`)
- **Long Context & Speculative Decoding:** zero-sync GPU Radix Top-2048 QSA + FWHT-256 NVFP4 elastic KV cache (**512K** on 36 GB, **1M** on 48 GB) paired with single-command-buffer GPU DFlash2 drafting (`~79-90 tok/s` decode)
- **Production Server:** hardened multi-slot HTTP/1.1 + SSE server (OpenAI + Anthropic APIs, vision & video input, `/metrics`, fuzz-tested under ASan + UBSan)

### [basalt-rtx5070-opt](https://github.com/sudo-zancx/basalt-rtx5070-opt) - Qwen4-35B-A3B on RTX 5070 12 GB
Reproducible optimization suite, source patches, 5-run benchmarks, and Windows `sm_120` release factory built on top of [`jesdga95/basalt`](https://github.com/jesdga95/basalt):
- **+35.8% conversational / +21.8% prose** (100% exact-quality production profile: `125.2 / 241.4 / 99.6 tok/s`, **-35.2% PCIe swap traffic**)
- **2.38x conversational / 382.3 tok/s structured** (experimental `--route-tail-skip 2` + renormalized pruning, 3/3 quality audit pass)
- Custom packed-integer AVX2/AVX-512 NVFP4 kernels, swap de-thrashing, DFlash2 `T=16` calibration, and dual-256K Elastic KV support

### [freefall-lora-data](https://github.com/sudo-zancx/freefall-lora-data) - Multimodal GUI Control LoRA (`v2`) for Qwen4-35B-A3B
End-to-end multimodal dataset pipeline and LoRA (`r=64, alpha=128`, 252 dense + vision `mmproj` adapters) trained across `16,573` 4-frame VideoCUA + macOS click trajectories spanning 26 desktop applications, merged natively into `.basalt` NVFP4:

| Locked Zero-Leakage Metric (`eval_100`) | Base Qwen4-35B-A3B | Freefall LoRA v1 | Freefall LoRA v2 |
| :--- | :---: | :---: | :---: |
| **Real macOS UI BBox Hit (`eval_100`)** | 35.0% | 72.0% | **76.0%** |
| **Real macOS UI BBox Hit (`eval_40`)** | 35.0% | 72.0% | **80.0%** (`4.0 px` median err) |
| **Tool Call Exact Match** | 57.5% | **95.0%** | **94.0%** |
| **Click Within 100 px** | 33.3% | 82.2% | **85.6%** (`6.0 px` median err) |

---

## Open-Source Contributions

| Repository | Contribution | Status | Impact |
| :--- | :--- | :---: | :--- |
| [`jesdga95/basalt`](https://github.com/jesdga95/basalt/pull/2508) | **PR #2508:** Official #1 Windows RTX 5070 `community-1` benchmark | **Merged** | `369.0 tok/s` overall decode, `526.6` struct, `9,312 tok/s` 64K prefill |
| [`jesdga95/basalt`](https://github.com/jesdga95/basalt/pull/2507) | **PR #2507:** Bitwise-exact AVX-512 `TokBlk` pre-packing & SIMD UE4M3 decode | **Merged** | `-8.92%` to **`-12.09%`** gate/up latency on Zen 5 (46/46 tests) |
| [`jesdga95/basalt`](https://github.com/jesdga95/basalt/pull/2479) | **PR #2479:** Bitwise-exact AVX2 UE4M3 scale decode & parallel abs LUT | **Merged** | `-32.4%` T=1 / **`-39.5%`** T=2 kernel latency (24/24 tests) |
| [`jesdga95/basalt`](https://github.com/jesdga95/basalt/issues/2435#issuecomment-7658187773) | **Issue #2435:** Empirical DFlash2 norm-calibration & acceptance audit | **Published** | `4.92 -> 6.27 tok/win` (`+27.4%` speculative acceptance) |
| [`ggml-org/llama.cpp`](https://github.com/ggml-org/llama.cpp/pull/34582) | **PR #34582:** Enable CPU NVFP4 KV cache support | **Open** | Unlocks NVFP4 KV quantization on CPU backends |
| [`ggml-org/llama.cpp`](https://github.com/ggml-org/llama.cpp/pull/34614) | **PR #34614:** Match `mmproj` fit margins by device pointer | **Open** | Fixes multi-device multimodal fit-margin matching in `llama-server` |
| [`skuza-oss/vodka`](https://github.com/skuza-oss/vodka/pull/1451) | **PR #1451:** Name every sparse buffer class in `LARP_RT_WHOLE` logs | **Open** | Cleaner D3D12 sparse memory diagnostics |

---

## Dual-Node Local AI Lab

Running autonomous coding and multimodal agent fleets 100% locally via a power-aware, sticky-session router across Blackwell + Apple Silicon:

```mermaid
flowchart LR
    Agents["Autonomous Agents & Tool Loops"] --> Router["Power-Aware Sticky-Session Router"]
    Router -->|"Primary / High-Throughput"| PC["Blackwell Node: RTX 5070 12 GB + Ryzen 9 9900X<br/>Basalt sm_120 + AVX-512 | Freefall v2 NVFP4"]
    Router -->|"Parallel / Long-Context 512K"| Mac["Apple Silicon Node: M5 Max 36 GB<br/>Obsidian v0.6.0 Metal MMA | Freefall v2 NVFP4"]
```

- **Blackwell Desktop Node:** NVIDIA GeForce RTX 5070 12 GB (`sm_120`, native NVFP4) + AMD Ryzen 9 9900X (12C Zen 5 AVX-512) + MSI X870E + 32 GB DDR5-6000 (`60.6 GB/s`) + PCIe 5.0 x16 (`56.7 GB/s` H2D)
- **Apple Silicon Mobile Node:** MacBook Pro M5 Max (36 GB Unified Memory) running **Obsidian `v0.6.0`** with hardware `simdgroup_matrix` MMA and GPU DFlash2
- **Earlier Lab Roots:** Local MoE offloading for **Qwen3-30B** at 20 tok/s on constrained gear, plus a heterogeneous **Mesh System** linking a **Dell R710 + Mac Mini M4 + RTX 2060 Desktop**

---

## Things to know
> - I love Rick and Morty
> - I love sound systems (5.1, Dolby Atmos, etc.)
> - Undoubtably the best film I've ever watched is War Machine (yes the stupid war film with the Reacher in it)