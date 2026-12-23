# Hy4-Flash recipes for Tessera

Recipes by Bertholomus AI for running Tencent Hy4-Flash (220B-A12B) with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

## Tested recipes

Install tesserax 0.8.18 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@latest
```

Then copy the command for your hardware. The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

<!-- recipes:start -->
| Hardware | Recipe | KV tokens | Sessions | Needs tesserax |
|---|---|---|---|---|
| Mac Studio, 256 GB | [Hy4-Flash k4](mac-studio-256gb/) | 4,194,304 bf16 | 16 | 0.8.18 or newer |

**Mac Studio, 256 GB: Hy4-Flash k4**

```bash
tesserax --recipe git+https://github.com/bertholomus/hy4-flash-exlr8-tessera#250af51a63683e6cf2b2c2a50297313cc3eb02ed serve
```

Tested: 2026-12-22 on an M5 Ultra with tesserax 0.8.18. 16 sessions ran for 138 minutes: 905 requests finished, with prompts up to 158K tokens and memory never under 37% free. Another 11 prompts of about 128K waited over an hour and hit our test client's time limit.
<!-- recipes:end -->

## Older recipes, being retested

These were measured on 2026-12-02 with tesserax 0.5.1. Each one moves to the table above when it passes a new load test. **The 5M KV size for one DGX Spark is too big on current tesserax**; see [its page](dgx-spark-1x/README.md).

| Target | Recipe | Manifest | INT4 KV Pool | Decode (`code / prose / struct / count`) | Concurrency (`C1 / C2 / C4 / C8`) | Prefill (`8K / 32K / 128K`) | Quality & 128K Needle |
|---|---|---|---|---|---|---|---|
| **1× RTX PRO 6000 (96 GB)** | [`rtx-pro-6000-1x/`](rtx-pro-6000-1x/README.md) | `bit350-v3` | **3M (`3× 1M`, `4` slots)** | **217.1 / 99.5 / 262.3 / 290.7 tok/s** | **155.7 / 223.4 / 248.6 / 308.2 tok/s** | **3,006 / 3,700 / 3,271 tok/s** | **GSM8K 98.0% · HumanEval 95.7% · 128K PASS** |
| **1× DGX Spark (128 GB)** | [`dgx-spark-1x/`](dgx-spark-1x/README.md) | `k4` | **5M (`5× 1M`, `5` slots)** | **47.6 / 22.4 / 59.9 / 67.0 tok/s** | **32.9 / 50.2 / 49.4 / 73.8 tok/s** | **809 / 950 / 936 tok/s** | **Count-200 3/3 · 128K PASS · 0 suspect** |
| **2× DGX Spark TP=2 (256 GB)** | [`dgx-spark-2x/`](dgx-spark-2x/README.md) | `k4` | **11M (`11× 1M`, `12M` proven)** | **71.7 / 32.4 / 92.7 / 102.9 tok/s** | **48.9 / 81.5 / 100.5 / 122.5 tok/s** | **1,154 / 1,508 / 1,525 tok/s** | **Count-200 3/3 · 128K PASS · 0 suspect** |

## Quality against memory

![Hy4-Flash KL divergence against memory](docs/kl-curve.png)

## More

- Weights: [kindlingai/Hy4-flash-exlr8-k2-k3-k4](https://huggingface.co/kindlingai/Hy4-flash-exlr8-k2-k3-k4)
- The same model on gr8: [hy4-flash-exlr8-gr8](https://github.com/bertholomus/hy4-flash-exlr8-gr8)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files are Apache-2.0. The model weights use the Tencent Hy License 1.0.
