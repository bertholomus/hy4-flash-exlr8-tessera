# Hy4-flash EXLR8 for Tessera (1× RTX PRO 6000 · 1× DGX Spark · 2× DGX Spark TP=2)

Turnkey [Tessera](https://github.com/kindlingai/tessera) recipes by **Bertholomus AI** for **Tencent Hy4-flash (220B-A12B)** — 155.5B MoE backbone, 63.5B Engram table, 0.43B native BF16 vision tower, and 0.85B built-in **DFly2** continuous-batched drafter (**`BatchDfly`**) — delivering **3× / 5× / 11× full-1M concurrent contexts** with **INT4 KV**, **MXFP8 weights**, **BF16 compute**, and **zero environment variables**.

- **Weights (official mirror):** [`kindlingai/Hy4-flash-exlr8-k2-k3-k4`](https://huggingface.co/kindlingai/Hy4-flash-exlr8-k2-k3-k4) @ `e423a8517d2ea804d40bece8ec4929e6ff7f73b9` (byte-identical to [`bertholomus/Hy4-flash-exlr8-k2-k3-k4`](https://huggingface.co/bertholomus/Hy4-flash-exlr8-k2-k3-k4) @ `5ebe6f55`)
- **Engine:** [`kindlingai/tessera`](https://github.com/kindlingai/tessera) `main` (`a3bbeebd` / `v0.5.1+`, incorporating PRs [#1741](https://github.com/kindlingai/tessera/pull/1741), [#1742](https://github.com/kindlingai/tessera/pull/1742), [#1743](https://github.com/kindlingai/tessera/pull/1743), [#1612](https://github.com/kindlingai/tessera/pull/1612), and [#1694](https://github.com/kindlingai/tessera/pull/1694))
- **KindlingAI catalog:** Also published in [`kindlingai/recipes`](https://github.com/kindlingai/recipes) and [`kindlingai/tessera-models`](https://github.com/kindlingai/tessera-models)
- **gr8 companion recipe:** [`bertholomus/hy4-flash-exlr8-gr8`](https://github.com/bertholomus/hy4-flash-exlr8-gr8)

## Verified Silicon Results (Zero Env Vars)

| Target | Recipe | Manifest | INT4 KV Pool | Decode (`code / prose / struct / count`) | Concurrency (`C1 / C2 / C4 / C8`) | Prefill (`8K / 32K / 128K`) | Quality & 128K Needle |
|---|---|---|---|---|---|---|---|
| **1× RTX PRO 6000 (96 GB)** | [`rtx-pro-6000-1x/`](rtx-pro-6000-1x/README.md) | `bit350-v3` | **3M (`3× 1M`, `4` slots)** | **217.1 / 99.5 / 262.3 / 290.7 tok/s** | **155.7 / 223.4 / 248.6 / 308.2 tok/s** | **3,006 / 3,700 / 3,271 tok/s** | **GSM8K 98.0% · HumanEval 95.7% · 128K PASS** |
| **1× DGX Spark (128 GB)** | [`dgx-spark-1x/`](dgx-spark-1x/README.md) | `k4` | **5M (`5× 1M`, `5` slots)** | **47.6 / 22.4 / 59.9 / 67.0 tok/s** | **32.9 / 50.2 / 49.4 / 73.8 tok/s** | **809 / 950 / 936 tok/s** | **Count-200 3/3 · 128K PASS · 0 suspect** |
| **2× DGX Spark TP=2 (256 GB)** | [`dgx-spark-2x/`](dgx-spark-2x/README.md) | `k4` | **11M (`11× 1M`, `12M` proven)** | **71.7 / 32.4 / 92.7 / 102.9 tok/s** | **48.9 / 81.5 / 100.5 / 122.5 tok/s** | **1,154 / 1,508 / 1,525 tok/s** | **Count-200 3/3 · 128K PASS · 0 suspect** |

## KL Divergence vs. VRAM (Recipe Spots)

![Hy4-flash EXLR8 KL Divergence vs VRAM](docs/kl-curve.png)

## Recipe Cards

### 1× RTX PRO 6000 Blackwell (96 GB) — `3× 1M` INT4 KV
[![1x RTX PRO 6000 Card](rtx-pro-6000-1x/docs/card.png)](rtx-pro-6000-1x/README.md)

### 1× DGX Spark (GB10, 128 GB) — `5× 1M` INT4 KV
[![1x DGX Spark Card](dgx-spark-1x/docs/card.png)](dgx-spark-1x/README.md)

### 2× DGX Spark TP=2 (256 GB, ARX RoCEv2) — `11× 1M` INT4 KV
[![2x DGX Spark Card](dgx-spark-2x/docs/card.png)](dgx-spark-2x/README.md)

## Quickstart

Install Tessera and run any recipe directly:

```bash
curl -fsSL https://github.com/kindlingai/tessera/releases/latest/download/install.sh | sh

# 1x RTX PRO 6000 (96 GB)
tesserax --recipe ./rtx-pro-6000-1x/recipe.toml serve --host 0.0.0.0 --port 8100

# 1x DGX Spark (128 GB)
tesserax --recipe ./dgx-spark-1x/recipe.toml serve --host 0.0.0.0 --port 8100
```

See [`dgx-spark-2x/README.md`](dgx-spark-2x/README.md) for the two-node RoCEv2 TP=2 launch commands.

## License

Recipe files are Apache-2.0. Model weights are governed by the Tencent Hy License 1.0.
