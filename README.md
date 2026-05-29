Official implementation of
**"Proteus: Lookup-Free Trellis-Coded Quantization by Lattice-Breaking Compute Codes for 2-Bit LLMs"** (ICML 2026).

> **TL;DR.** Proteus is a *strictly lookup-free*, compute-generated trellis-coded
> quantization (TCQ) framework for ultra-low-bit (2-bit) weight-only PTQ. Its
> `MUL-BAL` generator replaces stored codebooks with a short integer-arithmetic chain
> plus a per-layer affine Gaussianizer, producing overlap-robust, near-Gaussian code
> values with **zero runtime table loads**. On Llama 2 (7B–70B) at 2-bit, Proteus
> improves perplexity and zero-shot accuracy over strong TCQ/PTQ baselines while
> reducing dequantization memory traffic.

---

## 🚧 Status: code release in progress

We are currently cleaning up and documenting the implementation for public release.
**This repository is a placeholder** and will be populated soon.

⭐ **Star / Watch** this repository to be notified when the full release lands.

If you need early access for reproduction or review, please open an
[issue](../../issues) or contact the authors (see [Contact](#contact)).

---

## What this release will include

Following the commitments in our paper and author response, the release will provide:

1. **CUDA kernels.**
   - The Proteus lookup-free 2-bit dequantization + GEMV/GEMM decode kernel
     (`MUL-BAL` arithmetic decode on the INT32 pipe).
   - A **fair, batch-size-extended QTIP baseline kernel** that preserves QTIP's exact
     codebook decode path, with identical optimizations applied to both kernels
     (e.g., 512 threads / 128 regs-per-thread for large batch, full-buffer reduction,
     decode-once-reuse). This is the strongest QTIP baseline reported in the paper.

2. **Profiling scripts and raw logs.**
   - Nsight Compute profiling scripts used to collect the microarchitectural metrics
     in the paper (MIO Throttle, Short/Long Scoreboard, SM throughput, instruction
     mix) at batch sizes `1 / 16 / 32 / 64`.
   - Raw NCU metric logs so the reported numbers can be reproduced end to end.

3. **End-to-end quantization pipeline.**
   - **Stage I** — layer-wise discrete generator search over the pre-vetted candidate
     pool + Hessian-weighted Viterbi/BlockLDLQ TCQ assignment.
   - **Stage II** — lightweight per-channel scale compensation (discrete structure
     frozen).
   - **Stage III** — optional global few-shot distillation that tunes only per-layer
     affine statistics, keeping packed indices and the bitshift-trellis decoder fixed.
   - The fixed 3-candidate generator pool (transfers without modification to
     Llama-2/3 and Qwen2.5/3).

---
## Contact

For questions, please open an [issue](../../issues) or contact the first author:
**Zhengwu Yang** (`2586753502@qq.com`).

