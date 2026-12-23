# Hy4-Flash recipes for Tessera

Recipes by Bertholomus AI for running Tencent Hy4-Flash (220B-A12B) with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

## Tested recipes

The table shows the oldest tesserax each recipe works with. To install 0.8.20:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

<!-- recipes:start -->
| Hardware | Recipe | KV tokens | Sessions | Needs tesserax |
|---|---|---|---|---|
| 1x DGX Spark | [Hy4-Flash k4](dgx-spark-1x/) | 3,145,728 int4 | 16 | 0.8.18 or newer |
| 2x DGX Spark, 256 GB | [Hy4-Flash k4](dgx-spark-2x/) | 8,388,608 int4 | 16 | 0.8.20 or newer |
| Mac Studio, 256 GB | [Hy4-Flash k4](mac-studio-256gb/) | 4,194,304 bf16 | 16 | 0.8.18 or newer |

**1x DGX Spark: Hy4-Flash k4**

```bash
tesserax --recipe git+https://github.com/bertholomus/hy4-flash-exlr8-tessera#eff2fe62887906c4c3c10a107a845d68423a78b5 serve
```

Tested: 2026-12-22 with tesserax 0.8.18. 16 sessions ran for 65 minutes: 356 requests finished with no errors, with prompts up to 158K tokens and at least 10 GiB of memory free. With all 16 sessions busy, the longest wait was 58 minutes. Also checked on 0.8.20.

**2x DGX Spark, 256 GB: Hy4-Flash k4**

Needs 2 tesserax processes, one per machine or GPU. See [dgx-spark-2x/README.md](dgx-spark-2x/README.md) for the commands. The recipe is `git+https://github.com/bertholomus/hy4-flash-exlr8-tessera#88c530a08617848091ef9bf9ba0f4229d5d77673`.

Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 54 minutes: 501 requests finished with no errors, with prompts up to 158K tokens and at least 15 GiB of memory free on each Spark. With all 16 sessions busy, the longest wait was 49 minutes.

**Mac Studio, 256 GB: Hy4-Flash k4**

```bash
tesserax --recipe git+https://github.com/bertholomus/hy4-flash-exlr8-tessera#250af51a63683e6cf2b2c2a50297313cc3eb02ed serve
```

Tested: 2026-12-22 on an M5 Ultra with tesserax 0.8.18. 16 sessions ran for 138 minutes: 905 requests finished, with prompts up to 158K tokens and memory never under 37% free. Another 11 prompts of about 128K waited over an hour and hit our test client's time limit.
<!-- recipes:end -->

## Older recipe, being retested

This one was measured on 2026-12-02 with tesserax 0.5.1. It moves to the table above when it passes a new load test. Its KV size may be too big for current tesserax.

| Target | Recipe | Manifest | INT4 KV Pool | Decode (`code / prose / struct / count`) | Concurrency (`C1 / C2 / C4 / C8`) | Prefill (`8K / 32K / 128K`) | Quality & 128K Needle |
|---|---|---|---|---|---|---|---|
| **1× RTX PRO 6000 (96 GB)** | [`rtx-pro-6000-1x/`](rtx-pro-6000-1x/README.md) | `bit350-v3` | **3M (`3× 1M`, `4` slots)** | **217.1 / 99.5 / 262.3 / 290.7 tok/s** | **155.7 / 223.4 / 248.6 / 308.2 tok/s** | **3,006 / 3,700 / 3,271 tok/s** | **GSM8K 98.0% · HumanEval 95.7% · 128K PASS** |

## Quality against memory

![Hy4-Flash KL divergence against memory](docs/kl-curve.png)

## More

- Weights: [kindlingai/Hy4-flash-exlr8-k2-k3-k4](https://huggingface.co/kindlingai/Hy4-flash-exlr8-k2-k3-k4)
- The same model on gr8: [hy4-flash-exlr8-gr8](https://github.com/bertholomus/hy4-flash-exlr8-gr8)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files are Apache-2.0. The model weights use the Tencent Hy License 1.0.
