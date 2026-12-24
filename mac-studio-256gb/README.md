# Hy4-Flash on a 256 GB Mac Studio

Runs Hy4-Flash k4 with 4,194,304 tokens of BF16 KV shared by up to 16 sessions, 1M tokens of context per session, and the built-in DFly2 drafter.

## Run it

You need a Mac Studio with 256 GB of memory, about 175 GB of free disk, and tesserax 0.8.18 or newer.

The main [README](https://github.com/bertholomus/hy4-flash-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
ulimit -n 10240
tesserax --recipe ./mac-studio-256gb serve
```

The first line matters on a Mac. macOS lets a Terminal window open 256 files at a time, and loading the weights can need more. If tesserax stops with "Too many open files", this is why.

The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

M5 Ultra, tesserax 0.8.18, 2026-12-22, thinking off. We ran the benchmark before and after the long load test; these are the lower numbers.

| Test | Result |
|---|---|
| One session, code | 100.3 tok/s |
| One session, prose | 49.3 tok/s |
| One session, structured output | 123.6 tok/s |
| 2 / 4 / 8 sessions, total | 106.3 / 144.3 / 155.4 tok/s |
| Reading an 8K / 32K / 128K prompt | 1,472 / 1,464 / 1,246 tok/s |

Both runs passed count to 200 (3 of 3) and found the hidden fact in a 128K prompt.

## Load test

16 sessions ran for 138 minutes with a mix of short, 8K, 32K and 128K prompts and pictures.

- 905 requests finished. Memory never went under 37% free and stayed level.
- Of 297 answers we could check, 294 were right. All 51 picture answers were right.
- 11 prompts of about 128K waited more than an hour and hit our test client's time limit. tesserax serves short prompts first, so very long prompts can wait a long time when all 16 sessions are busy.
- We ran this test on 0.8.18 with a higher KV limit (8,576,000). The server used 4,198,400 tokens, so this recipe sets 4,194,304.
- We checked this exact recipe again on 0.8.20 (2026-12-23) with 16 sessions for 24 minutes. All 139 requests finished, with at least 48% of memory free. Of 50 answers we could check, 49 were right.
