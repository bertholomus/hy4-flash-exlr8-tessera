# Hy4-Flash on one DGX Spark

Runs Hy4-Flash k4 with 3,145,728 tokens of INT4 KV shared by up to 16 sessions, up to 1M tokens of context per session, and the built-in DFly2 drafter. It reads pictures too.

## Run it

You need one DGX Spark (128 GB), about 175 GB of free disk, and tesserax 0.8.18 or newer.

The main [README](https://github.com/bertholomus/hy4-flash-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./dgx-spark-1x serve
```

The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

tesserax 0.8.18, 2026-12-22, thinking off. We ran the benchmark before and after the long load test; these are the lower numbers.

| Test | Result |
|---|---|
| One session, code | 48.4 tok/s |
| One session, prose | 25.6 tok/s |
| One session, structured output | 61.8 tok/s |
| 2 / 4 / 8 sessions, total | 56.7 / 73.8 / 96.2 tok/s |
| Reading an 8K / 32K / 128K prompt | 1,494 / 1,527 / 1,472 tok/s |

## Long chats with thinking on

Thinking makes long chats slower to continue. In our RealMark run with thinking on, 35 of 122 requests read the whole chat again, mostly right after a long answer. That took about 48 seconds at 71K tokens and 96 seconds at 139K. With thinking off, no request did this, and a follow-up in a 100K chat started in about a second.

To turn thinking off, send `"chat_template_kwargs": {"enable_thinking": false}` with the request.

## Load test

16 sessions ran for 65 minutes with a mix of short, 8K, 32K and 128K prompts and pictures. New requests stopped after 40 minutes; the rest of the time finished the queue.

- 356 requests finished with no errors, after reading 10.7 million prompt tokens.
- The lowest free memory was 10 GiB, and it stayed level.
- Of 124 answers we could check, 123 were right. All 16 picture answers were right.
- The longest wait was 58 minutes, and 9 requests took more than 30 minutes. tesserax serves short prompts first, so very long prompts can wait a long time when all 16 sessions are busy.

We checked it again on tesserax 0.8.20 (2026-12-23) with a shorter test. 16 sessions finished 126 requests with no errors, 44 of 45 checked answers and all 5 picture answers were right, and at least 10 GiB of memory stayed free. Speed was about the same.

An older version of this recipe set 5,242,880 KV tokens. That is too much for one Spark on current tesserax, so please use this one.
