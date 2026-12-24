# Hy4-Flash on one RTX PRO 6000

Runs Hy4-Flash bit350-v3 with 3,145,728 tokens of INT4 KV shared by up to 8 sessions, up to 1M tokens of context per session, and the built-in DFly2 drafter. It reads pictures too.

## Run it

You need one RTX PRO 6000 (96 GB), about 230 GB free on a fast local disk, the NVIDIA CUDA toolkit, and tesserax 0.8.20 or newer. tesserax compiles its GPU code with the toolkit and does not start without it. Our test PC has 128 GB of memory.

Keep the weights on a local NVMe disk. Hy4-Flash reads its 84 GB lookup tables while it answers. With those tables on a network drive, we got only about 4 tok/s.

The main [README](https://github.com/bertholomus/hy4-flash-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./rtx-pro-6000-1x serve
```

The first start downloads about 225 GB. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

RTX PRO 6000 Blackwell Max-Q at 325 W, tesserax 0.8.20, 2026-12-23, thinking off. These are from the benchmark after the load test.

| Test | Result |
|---|---|
| One session, code | 213.4 tok/s |
| One session, prose | 117.4 tok/s |
| One session, structured output | 271.1 tok/s |
| 2 / 4 / 8 sessions, total | 254.2 / 367.9 / 448.9 tok/s |
| Reading an 8K / 32K / 128K prompt | 4,605 / 4,738 / 4,424 tok/s |

Right after the start, before the load test, 2 and 4 sessions were much slower: 67 and 147 tok/s in total. The other results were about the same.

## Long chats with thinking on

Thinking makes some follow-ups slower. In our BusinessMark run with thinking on, 143 of 1,254 requests in chats over 8,000 tokens read the whole chat again. At 70K to 100K tokens that took about 25 seconds. The other requests of that size started in under a second.

To turn thinking off, send `"chat_template_kwargs": {"enable_thinking": false}` with the request.

## Load test

8 sessions ran for 43 minutes with a mix of short, 8K, 32K and 128K prompts and pictures.

- 783 requests finished with no errors, after reading 26.6 million prompt tokens.
- The lowest free GPU memory was 5.2 GiB, and it stayed level.
- Of 256 answers we could check, 249 were right. All 38 picture answers were right.
- The longest wait was 39 minutes, and 2 requests took more than 30 minutes. tesserax serves short prompts first, so very long prompts can wait a long time when all 8 sessions are busy.
