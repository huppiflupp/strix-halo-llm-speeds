# Two coding-agent tasks: Mistral 5 Nano against Qwen3.8 Flash-Next (2026-12-20)

Both models ran on the same machine (Ryzen AI Max+ 395, 128 GB, 85 W) as a coding agent. **Two runs per task and
model**, so this is a small sample, and both tasks are Python with a clear specification.

## Setup

| | Mistral 5 Nano (NemoChonk-Nano-95B-A7B-Preview) | Qwen3.8 Flash-Next (UD-Q4_K_XL) |
|---|---|---|
| Engine | Crucible v0.51.0, `--lookup 7` | Gufo 0.43.0, DFlash2 drafter |
| Context | 262144, 1 session | 262144, 1 session |
| Sampling | temperature 1.0, top_p 1.0, min_p 0.005, MTP depth 5 | temperature 1.0, top_p 0.95, top_k 20 |
| `reasoning_effort` | **low** | **medium** |
| GPU memory (GTT) | 52-53 GiB | 85-94 GiB |

The effort levels differ: each model ran with the level used here in practice. Part of the difference in time
and tokens can come from that.

Agent: Qwen Code 0.24.0 in a container without network access, 8 CPUs, 6 GB RAM, all tool calls approved,
limit 40 minutes per run. A small proxy set the sampling fields and logged every request.

## Tasks

1. **Repair.** A copy of the `markdown-it-py` parser (about 7,000 lines, renamed) with seven injected bugs. 636 of the
   652 CommonMark examples pass at the start. The agent has the example runner. Afterwards I ran the examples with
   the original runner, plus 40 hidden Markdown files compared with the unmodified library.
2. **Build.** Write a parser and Hindley-Milner type inference for a small functional language in one module, with own
   tests. Checked with 14 hidden tests.

## Results

| Task, run | Mistral 5 Nano | | Flash-Next | |
|---|---|---:|---|---:|
| Repair 1 | 652/652, hidden 40/40 | **4 min 16 s** | 652/652, hidden 40/40 | 40 min (limit) |
| Repair 2 | 652/652, hidden 40/40 | **16 min 8 s** | 652/652, hidden 40/40 | 40 min (limit) |
| Build 1 | hidden 14/14 | **10 min 8 s** | hidden 14/14 | 40 min (limit) |
| Build 2 | hidden 14/14 | **22 min 5 s** | hidden 14/14 | 25 min 31 s |
| Finished and committed | 4 of 4 | | 1 of 4 | |
| Output tokens per run | 14k / 23k / 28k / 48k | | 112k / 114k / 113k / 91k | |
| Decode speed | 64-67 tok/s | | 55-63 tok/s | |

Also measured: 12 tool-call cases in two rounds, both models 24/24 (1.7 s and 2.9 s per case). In a chat that
grows from about 32k to 44k tokens (48k for Flash-Next), both start to answer 1.1-1.4 s after each new message.

## What it shows

* **Both models solve both tasks.** The difference is when they stop. Flash-Next had a correct result in
  all three runs that hit the limit, but kept working and did not commit.
* **"All tests pass" is not "all bugs fixed".** I checked Mistral's two repairs against the original code. Both runs missed the same
  injected bug (backslash before a space in a link destination), because no example fails on it any more once the others are fixed.
  In the emphasis code both runs worked around two bugs instead of removing them: 4 of 20,000 random emphasis strings still render differently.
  I did not do this check for Flash-Next.
* **Sub-agents do not pay off with one session.** Flash-Next started three sub-agents in each repair run. With a single server
  session their requests wait for each other. In repair run 2 the median time to the first token was 20 s.
* **Crucible v0.51.0 lost the cached conversation.** In three of Mistral's four runs the engine read the whole
  conversation again several times (5, 14 and 14 times, 8-52 s each). Waiting for the first token took 29 %, 63 % and 43 % of those runs.
  This fits [issue #207](https://github.com/jaedync/crucible-strix-halo/issues/207), fixed in v0.51.2, but the cause is
  **not proven here**: a smaller synthetic replay did not trigger the loss with either version.

## Repeat with Crucible v0.51.2

Options added: `--conversation-cache-mib 8192 --kv-idle-shrink-seconds 0 --kv-min-segments 4`.

| Task, run | Result | Time | Cache losses |
|---|---|---:|---:|
| Repair 1 | 652/652, hidden 40/40 | 3 min 53 s | 0 of 20 requests |
| Repair 2 | 652/652, hidden 40/40 | 5 min 51 s (before: 16 min 8 s, 14 losses) | 0 of 24 requests |
| Build 1 | hidden 14/14 | 9 min 21 s (before: 10 min 8 s, 5 losses) | 0 of 22 requests |

The second build run was stopped early because the machine was needed, so it has no result. Three runs without a
loss fit the explanation above, but the new version and the new options were changed together, so this does not show
which of them helped. Runs also differ in length by chance.
