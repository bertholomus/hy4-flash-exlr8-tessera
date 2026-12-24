# Hy4-Flash recipes for Tessera

<!-- banner:start -->
![Hy4-Flash recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running Hy4-Flash with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [Answer quality](#answer-quality) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1 session | Many sessions | Prefill | Context | KV tokens |
|---|---|---|---|---|---|---|
| 1x DGX Spark | [Hy4-Flash k4](#1x-dgx-spark-hy4-flash-k4) | **48.4** | **96.2** (8 sessions) | **1,527** (32K) | 1M | 3,145,728 int4 |
| 2x DGX Spark, 256 GB | [Hy4-Flash k4](#2x-dgx-spark-256-gb-hy4-flash-k4) | **72.1** | **154.2** (8 sessions) | **2,479** (32K) | 1M | 8,388,608 int4 |
| Mac Studio, 256 GB | [Hy4-Flash k4](#mac-studio-256-gb-hy4-flash-k4) | **100.3** | **155.4** (8 sessions) | **1,464** (32K) | 1M | 4,194,304 bf16 |
| 1x RTX PRO 6000, 96 GB | [Hy4-Flash bit350-v3](#1x-rtx-pro-6000-96-gb-hy4-flash-bit350-v3) | **213.4** | **448.9** (8 sessions) | **4,738** (32K) | 1M | 3,145,728 int4 |

Speeds are tok/s. One session writes code; many sessions are the total of all of them; prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

Each recipe says which tesserax it needs at least. Version 0.8.20 works with all of them:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights. Keep them on a local SSD, because Hy4-Flash reads its 84 GB lookup tables while it answers.

<!-- recipes:start -->
### 1x DGX Spark: Hy4-Flash k4

[![Hy4-Flash k4 on 1x DGX Spark: 48.4 tok/s for one session, 96.2 tok/s in total for 8 sessions, 1,527 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-1x.svg)](dgx-spark-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/hy4-flash-exlr8-tessera#eff2fe62887906c4c3c10a107a845d68423a78b5 serve
```

Needs tesserax 0.8.18 or newer. Tested: 2026-12-22 with tesserax 0.8.18. 16 sessions ran for 65 minutes: 356 requests finished with no errors, with prompts up to 158K tokens and at least 10 GiB of memory free. With all 16 sessions busy, the longest wait was 58 minutes. Also checked on 0.8.20.

**[Recipe and full results](dgx-spark-1x/)**

### 2x DGX Spark, 256 GB: Hy4-Flash k4

[![Hy4-Flash k4 on 2x DGX Spark, 256 GB: 72.1 tok/s for one session, 154.2 tok/s in total for 8 sessions, 2,479 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-2x.svg)](dgx-spark-2x/)

Needs 2 tesserax processes, one per machine or GPU. See [dgx-spark-2x/README.md](dgx-spark-2x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/hy4-flash-exlr8-tessera#88c530a08617848091ef9bf9ba0f4229d5d77673`.

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 54 minutes: 501 requests finished with no errors, with prompts up to 158K tokens and at least 15 GiB of memory free on each Spark. With all 16 sessions busy, the longest wait was 49 minutes.

**[Recipe and full results](dgx-spark-2x/)**

### Mac Studio, 256 GB: Hy4-Flash k4

[![Hy4-Flash k4 on Mac Studio, 256 GB: 100.3 tok/s for one session, 155.4 tok/s in total for 8 sessions, 1,464 tok/s prefill, 1M tokens of context](docs/cards/mac-studio-256gb.svg)](mac-studio-256gb/)

```bash
ulimit -n 10240   # macOS allows 256 open files by default, and loading can need more
tesserax --recipe git+https://github.com/bertholomus/hy4-flash-exlr8-tessera#250af51a63683e6cf2b2c2a50297313cc3eb02ed serve
```

Needs tesserax 0.8.18 or newer. Tested: 2026-12-22 on an M5 Ultra with tesserax 0.8.18. 16 sessions ran for 138 minutes: 905 requests finished, with prompts up to 158K tokens and memory never under 37% free. Another 11 prompts of about 128K waited over an hour and hit our test client's time limit.

**[Recipe and full results](mac-studio-256gb/)**

### 1x RTX PRO 6000, 96 GB: Hy4-Flash bit350-v3

[![Hy4-Flash bit350-v3 on 1x RTX PRO 6000, 96 GB: 213.4 tok/s for one session, 448.9 tok/s in total for 8 sessions, 4,738 tok/s prefill, 1M tokens of context](docs/cards/rtx-pro-6000-1x.svg)](rtx-pro-6000-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/hy4-flash-exlr8-tessera#92536dca78d2cfd29eea215a54d591a583aca6e1 serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 with tesserax 0.8.20. 8 sessions ran for 43 minutes: 783 requests finished with no errors, with prompts up to 158K tokens and at least 5.2 GiB of GPU memory free. With all 8 sessions busy, the longest wait was 39 minutes.

**[Recipe and full results](rtx-pro-6000-1x/)**
<!-- recipes:end -->

## Connect your app

Any app that speaks the OpenAI API works. Start the recipe with `--host 0.0.0.0 --port 8000`, then use `http://<your-machine>:8000/v1` as the address and `hy4-flash` as the model name.

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "hy4-flash", "messages": [{"role": "user", "content": "Write a haiku about winter."}]}'
```

<!-- quality:start -->
## Answer quality

### BusinessMark

[![BusinessMark results](docs/businessmark.svg)](https://github.com/kindlingai/businessmark/blob/main/leaderboard/LEADERBOARD.md)

[BusinessMark](https://github.com/kindlingai/businessmark) gives the model office jobs such as bookkeeping and booking calls. The strictest number is the first one: a job counts only when all 3 tries are right. Both runs used INT4 KV, as the Spark and RTX PRO 6000 recipes here do. bit350-v3 solved one job more than k4, but 24 jobs are too few to say which one is better. The bit350-v3 result is our own run with this repo's recipe. The k4 result comes from the BusinessMark leaderboard.

### RealMark

![RealMark results](docs/realmark.svg)

[RealMark](https://github.com/kindlingai/realmark) times the short back-and-forth steps an agent makes on a long history, with 1, 2 and 4 sessions.
<!-- quality:end -->

<!-- weights:start -->
## The weights

![How close these weights stay to the original](docs/weights.svg)

| Weights | Used on | GPU memory | KL divergence | Same next word as the original |
|---|---|---|---|---|
| **EXLR8 k4** | DGX Spark, Mac Studio | 78.1 GiB | 0.211 | 88.2% |
| **EXLR8 bit350-v3** | RTX PRO 6000 | 69.4 GiB | 0.156 | 88.2% |

In this test the smaller bit350-v3 came out closer to the original than k4. These are our own numbers. [QuantMark](https://github.com/kindlingai/quantmark), a benchmark for quantized weights, has not scored this model yet.

**What the names mean.** [EXLR8](https://github.com/kindlingai/exlr8) is Kindling AI's weight format. It stores the experts, which are most of the model, in a few bits each. k4 means 4 bits per expert weight, and bit350 means 3.5 on average.
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/Hy4-flash-exlr8-k2-k3-k4](https://huggingface.co/kindlingai/Hy4-flash-exlr8-k2-k3-k4)
- The same model on gr8: [hy4-flash-exlr8-gr8](https://github.com/bertholomus/hy4-flash-exlr8-gr8)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files are Apache-2.0. The model weights use the Tencent Hy License 1.0.
