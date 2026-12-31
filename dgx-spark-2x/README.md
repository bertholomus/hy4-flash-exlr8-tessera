# Hy4-Flash on two DGX Sparks

Runs Hy4-Flash k4 split across two DGX Sparks with 10,354,688 tokens of INT4 KV shared by up to 16 sessions, up to 1M tokens of context per session, and the built-in DFly2 drafter. It reads pictures too.

## Run it

You need two DGX Sparks (128 GB each) joined by their fast network ports (ConnectX), about 175 GB of free disk on each, and tesserax 0.8.20 or newer on both. To install it:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Each Spark runs its own tesserax process. From a clone of this repo on both Sparks, pre-fetch the weights before starting `serve`:

```bash
# On both Sparks
tesserax --recipe ./dgx-spark-2x fetch
```

Replace `<spark1-ip>` and `<spark2-ip>` with the addresses of the fast network ports, then start both ranks:

```bash
# On the second Spark
tesserax --recipe ./dgx-spark-2x serve \
  --rank 1 --peers <spark1-ip>:19462,<spark2-ip>:19462 \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5

# On the first Spark, which answers requests on port 8000
tesserax --recipe ./dgx-spark-2x serve \
  --rank 0 --peers <spark1-ip>:19462,<spark2-ip>:19462 \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5 --port 8000
```

Multi-rank `serve` pauses at `sync peers` right after fetching small weight headers until both Sparks join. Pre-fetching first keeps one Spark from timing out while the other downloads.

`--verbs` names the network devices to use, each with its GID index. These are the values from our test. Yours may differ: `ibv_devices` lists the names and `show_gids` lists the indexes.

To run it without a clone, replace `./dgx-spark-2x` with the `git+https://...` address in the main [README](https://github.com/bertholomus/hy4-flash-exlr8-tessera#readme). The first start downloads the weights on each Spark, then can take up to 30 minutes to get ready without printing anything. Let it finish. Add `--host 0.0.0.0` to the command on the first Spark to reach the server from other machines.

## Measured speed

tesserax 0.8.20, 2026-12-23, thinking off. We ran the benchmark before and after the long load test; these are the lower numbers.

| Test | Result |
|---|---|
| One session, code | 72.1 tok/s |
| One session, prose | 38.4 tok/s |
| One session, structured output | 95.0 tok/s |
| 2 / 4 / 8 sessions, total | 92.0 / 114.9 / 154.2 tok/s |
| Reading an 8K / 32K / 128K prompt | 2,433 / 2,479 / 2,346 tok/s |

## Load test

16 sessions ran for 54 minutes with a mix of short, 8K, 32K and 128K prompts and pictures. New requests stopped after 40 minutes; the rest of the time finished the queue.

- 501 requests finished with no errors, after reading 14.1 million prompt tokens.
- The lowest free memory was 15 GiB on the first Spark and 17 GiB on the second. It stayed level for the last half hour.
- Of 172 answers we could check, 171 were right. All 26 picture answers were right.
- The longest wait was 49 minutes, and 9 requests took more than 30 minutes. tesserax serves short prompts first, so very long prompts can wait a long time when all 16 sessions are busy.

An older version of this recipe set 11,534,336 KV tokens with 11 sessions. We have not tested that size on current tesserax, so please use this one.
