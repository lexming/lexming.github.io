---
title: Qwen4-35B-A3B on a single NVIDIA L40S
created: 2026-12-14
modified: 2026-12-14
tags:
  - llm
---
I tuned [_llama.cpp_](https://llama.app/) to run `Qwen4-35B-A3B-GGUF/UD-Q4_K_XL` from [Unsloth](https://unsloth.ai/docs/models/qwen4) on a single NVIDIA L40S with 48GB of VRAM.

* **Software:** `llama.cpp-1.1.1-gfbf-2026.1-CUDA-13.3.0` (see [easybuild-easyconfigs#27662](https://github.com/easybuilders/easybuild-easyconfigs/pull/27662))
* **Hardware:** NVIDIA L40S (48GB VRAM) on AMD EPYC 9335 (8x CPU cores with 48GB RAM)
* **Model:** `unsloth/Qwen4-35B-A3B-GGUF/UD-Q4_K_XL` 
* **Harness:** [_OpenCode_ v2](https://opencode.ai/)
* **Task**: Agentic coding

## Optimal execution

Optimal `llama-server` configuration found across 12 benchmark achieves **167.9 t/s** decode vs 100.5 t/s with default settings. Main changes from default:
* use full-precision F16 KV cache
* use external n-gram table on RAM
* enable speculative decoding with Qwen4 MTP drafter
* explicitly set context size and batch size to improve decoding

Execution command for a 1 seat run on 8 CPU cores with 48GB of RAM and a single L40S:

```bash
llama-server \
    --parallel 1 \
    --threads-http 4 \
    --threads 4 \
    --port $LLAMA_PORT \
    --ctx-size 262144 \
    --model hf_models/unsloth/Qwen4-35B-A3B-GGUF/UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf \
    --ple hf_models/unsloth/Qwen4-35B-A3B-GGUF/engram/Qwen4-35B-A3B-engram-Q8_0.gguf_file \
    --load-mode none --lazy-mode off -ot per_layer_token_embd=CPU \
    --spec-type draft-mtp --spec-draft-n-max 3 \
    --cache-ram 16384 \
    --ubatch-size 1024 --batch-size 4096 \
    --temp 1.0 \
    --top-p 0.95 \
    --top-k 20 \
    --min-p 0.0
```

Measured performance for this configuration:

| Metric                       | Value                                                                                                    |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- |
| Mean decode throughput       | **167.9 t/s** (vs 100.5 t/s default settings)                                                            |
| Decode by context bucket     | 176.7 t/s @ 16–32k · 163.6 @ 32–64k · 160.4 @ 64–96k · 166.2 @ 96–128k · **175.7 @ 128–192k** (p90: 214) |
| Prefill (1k–4k-token chunks) | 0.19 ms/token ≈ **5 260 t/s**                                                                            |
| Speculative acceptance       | mean accepted length 2.86 tokens/round; acc/pos (0.78, 0.60, 0.48)                                       |
| VRAM                         | 32.5 GiB projected of 45 GiB (~12.5 GiB headroom)                                                        |
| Draft overhead               | 3.5 ms/round (MTP head); total round ≈ 16.3 ms at 128–192k ctx                                           |

Key settings, in order of impact:

1. **The 20.75 GiB n-gram table must reside on RAM.** Reading from disk collapses decode to 10.1 t/s (vs 107.7 t/s on RAM) and prefill to 12–20 ms/token. Use `--load-mode none` (or `mmap`) with `--lazy-mode off` to keep it fully resident.
2. **Speculative decoding with MTP (max length 3) is the winning drafter**: MTP increases decoding by +67% over the baseline (100.5 t/s; built-in n-gram table and no speculation) and +56% over no speculation with the same external n-gram table (167.9 vs 107.7 t/s). 
   MTP beats an external DFlash2 drafter in **every context bucket, by +32–46%** (best DFlash2: 118.7 t/s vs 167.9 t/s). Its draft–target accuracy gap caps accepted length at ~2.2–2.4 vs MTP's ~2.9.
3. **F16 KV cache beats Q8 for decode on this build/model** — a clean A/B test (identical config except KV type) shows **+27% overall, +32–37% at 96k+ context** for f16. The q8_0 flash-attention decode path is slower than f16 despite half the KV bytes, and the penalty grows with context. KV quantization here saves VRAM we do not need. This is probably some kind of bug on this version of _llama.cpp_.
4. **Limited 256k context size and increased batch/cache sizes improve prefill.**  Setting `--ubatch-size 1024`, `--batch-size 4096`, `--cache-ram 16384` improves prompt processing progressively (0.25 → 0.19 ms/token on 1k–4k chunks) and makes repeated-prefix tasks nearly free (median prompt-cache hit ≈ 99.5%).
5. **Thread count barely affects decode** (GPU-bound) but does affect prefill (CPU-side table lookups for large chunks).
## External n-gram table

The model consumes a per-layer token-embedding (so-called n-gram/engram/PLE) table. Two versions exist:

- **Built-in** (default): ~10.7 GiB included inside the main Qwen4 GGUF.
- **External**: 20.75 GiB for the [Q8_0 version from Unsloth](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/main/engram). Results in higher precision and *faster* decode (see below).

Once downloaded, the external n-gram can be enabled with `--ple Qwen4-35B-A3B-engram-Q8_0.gguf_file`. It gets appended as an extra model shard and **replaces** the built-in table. 

At 20.75 GiB the external table cannot coexist with the 23.3 GiB transformer plus KV cache within the 45 GiB of VRAM available on a single L40s. Hence the n-gram table is located in RAM memory with `-ot per_layer_token_embd=CPU`. The decoder reads random rows of this table for **every token** (n-gram-style lookup), so its residency behavior dominates everything else.

### External Q8 vs built-in table

The main benefit of using an external n-gram table is freeing gigabytes of VRAM for the KV cache and the drafter. Nonetheless, it can also slightly increase performance if placed on RAM, both in decoding and prefill.

| Metric                | external Q8 (20.75 GiB) | built-in (~10.7 GiB) |
| --------------------- | ----------------------- | -------------------- |
| Decode mean tg        | **158.2 t/s**           | 142.3 t/s            |
| Prefill, 1k–4k chunks | 0.24 ms/token           | 0.43 ms/token        |

The larger Q8 external table is *faster* in both decode (+11%) and prefill (~1.8×), which is consistent with the smaller built-in table requiring per-lookup dequantization on the CPU side, out weighting its smaller footprint.

The previous results have MTP enabled. A clean no-speculation pair shows the same trend: 107.7 t/s (external) vs 100.5 t/s (built-in) decode (+7%) and 0.22 vs 0.40 ms/token on 1k–4k-token prefill chunks. 
### Disk vs RAM

Comparison of keeping the table on disk with `--lazy-mode on` vs table fully loaded into RAM before serving with `--lazy-mode off`. No speculative decoding in either.

| Metric                     | table on disk (lazy on)            | table in RAM (lazy off) | factor    |
| -------------------------- | ---------------------------------- | ----------------------- | --------- |
| Decode (mean tg)           | **10.1 t/s** (observed range 8–20) | **107.7 t/s**           | **10.7×** |
| Prefill, 1k–4k chunks      | 14.88 ms/token                     | 0.22 ms/token           | **68×**   |
| Prefill, 0–256 chunks      | 18.50 ms/token                     | 1.85 ms/token           | 10×       |
| Tasks completed in ~19 min | 15                                 | 167                     | 11×       |

The disk-resident run collapsed immediately after its first task (first prompt eval: 3424 t/s; second prompt: 28 t/s) and never recovers. The storage on the test compute node is not really optimized for random access across a 20.75 GiB table. Under Slurm cgroup memory limit the kernel reclaims the table's page-cache pages, causing a continuous fault/re-read storm. Prefetching at load does not save it either (the log shows `enabling prefetch` was active, yet pages were still lost under pressure).

Therefore, the table must be fully on RAM. Both `--load-mode none` (private anonymous allocation) and `mmap` with `--lazy-mode off` (pre-faulted page cache) achieve this. Option `--load-mode none` is the more robust of the two because anonymous resident memory is immune to page-cache reclaim under memory pressure. Note that _llama.cpp_ warns about this: _tensor overrides to CPU are used with mmap enabled - consider using --load-mode none_.

## KV-cache precision

Unexpectedly, full-precision f16 KV-cache beats a quantized cache at Q8.

| Context bucket | Decode q8_0 KV | Decode f16 KV | f16 gain |
| -------------- | -------------- | ------------- | -------- |
| 32–64k         | 147.6 t/s      | 163.6 t/s     | +11%     |
| 64–96k         | 142.3 t/s      | 160.4 t/s     | +13%     |
| 96–128k        | 121.2 t/s      | 166.2 t/s     | **+37%** |
| 128–192k       | 133.2 t/s      | 175.7 t/s     | **+32%** |
| overall mean   | 132.4 t/s      | 167.9 t/s     | **+27%** |

Tests with MTP enabled. But the same effect appears with DFlash2 where q8_0 =  87.7 t/s vs f16 = 118.7 t/s overall; and the *decay shape* with context is much flatter on f16.

### Negligible cost at small context length

The main benefit of q8_0 KV is halving KV size. This should allow fitting longer context in VRAM and *should* help a bandwidth-bound decode. However, we have enough space on the GPU for a 256k context, so there is little to gain. 

The quantized flash-attention decode path must dequantize K/V tiles, and for small verification batches (3–5 tokens) the kernel is latency/dequantization-bound rather than bandwidth-bound, **growing in overhead with context length**. Prefill is unaffected though, which is why the trap is easy to miss unless decode at long context is measured.

## Speculative-decoding drafter

Speculative decoding enables a cheap *drafter* to step in and propose _k_ tokens to the model. Then the target model verifies them in one batched forward, accepting those that match. Any discarded tokens will be evaluated by the model normally, so a drafter does not change the result but can improve decoding by shortcutting some tokens, having a throughput ≈ (accepted tokens per round) / (round cost).

Three options have been evaluated:

- **none** (plain autoregressive decode)
- **MTP** (`--spec-type draft-mtp`): Qwen4 built-in multi-token-prediction head
- **DFlash2** (`--spec-type draft-dflash2`): external 5-block draft model `Qwen4-35B-A3B-DFlash2-hc_mean-Q8_0` from [dymoo](https://huggingface.co/dymoo/Qwen4-35B-A3B-DFlash2)

> [!note]
> I selected the DFlash2 drafter based on _means_ to be compatible with _llama.cpp_ v1.1.1 in use. The alternative attention mix drafter is not yet compatible.

| Configuration                   | Decode mean tg | vs baseline |
| ------------------------------- | -------------- | ----------- |
| no speculation, external n-gram | 107.7 t/s      | -           |
| DFlash2 n4, f16                 | 118.7 t/s      | +10%        |
| **MTP n3, f16**                 | **167.9 t/s**  | **+56%**    |

At matched long context the MTP advantage is larger. For instance, in the 128–192k bucket, MTP n3 means at **175.7 t/s** vs DFlash2 n4 f16 at 120.3 t/s.

### Acceptance statistics

Comparison of token acceptance for each drafter:

| Drafter | n_max | mean acc. length | acc. position 1 | acc. position 2 | acc. position 3 | acc. position 4 | acc. postion 5+ |
| ------- | ----- | ---------------- | --------------- | --------------- | --------------- | --------------- | --------------- |
| MTP     | 2     | 2.38–2.45        | 0.78            | 0.61            |                 |                 |                 |
| MTP     | 3     | 2.86–2.98        | 0.80            | 0.62            | **0.51**        |                 |                 |
| DFlash2 | 7     | 2.36             | 0.60            | 0.34            | 0.19            | 0.11            | < 0.10          |
| DFlash2 | 4     | 2.22–2.33        | 0.60            | 0.35            | 0.20            | 0.13            |                 |

This explains the performance of MTP vs DFlash2, its tokens are accepted much more often. Where the optimal results are obtained with MTP on max length 3.
## Improving prefill

Prefill matters here because the benchmark runs an agentic coding task that replays 100k–200k token prompts.

### Context size

Context size is limited to what is need for the task at hand. The smaller the context the faster prefill obviously. But usually agents also perform better with smaller context sizes. So the strategy is to keep context restraint and keep it up-to-date via compactions.

In this case, context size was limited to 256k with `--ctx-size 262144`. Although there is enough VRAM to work with a context up to ~600k.

### Batch size

Larger physical batches raise prefill chunk throughput. By increasing to `--ubatch-size 1024 --batch-size 4096` from the default (512/2048), prefill improves on average from 4k t/s at defaults to 5-6k t/s. Decode is unaffected (verification batches are ≤ 5 tokens).

### CPU threads

Decode is GPU-bound and thread-insensitive (4 vs 16 threads changed bucketed decode speeds by only a few %, within noise). Prefill *does* use the threads: the CPU-side engram-table computation for large chunks runs on the pool, and 4 → 16 threads improved 1k–4k-chunk prefill from 0.22 to 0.20 ms/token.

### Prompt cache

The benchmark runs re-send ever-growing session contexts. Measured per-task cache hit ratios are **99.2–99.7% median** in every run (e.g. a 168567-token prompt with 168461 tokens served from cache). The RAM cache stores saved slot states between tasks; 16 GiB comfortably holds the multi-GiB states of 200k-token sessions (each checkpoint ~70–90 MiB, prompt saves ~85–240 MiB), whereas an 8 GiB limit risks evicting the largest sessions and forcing full re-prefills. With `--mem 48G` this is affordable; note the cache is *system RAM*, not VRAM.
