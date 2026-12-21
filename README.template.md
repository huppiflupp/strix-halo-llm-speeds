# LLM speeds on AMD Strix Halo — every model I measured

**Sortable version: <https://huppiflupp.github.io/strix-halo-llm-speeds/>** — click a column
header, search, filter by device. GitHub cannot sort tables in a README.

One list of all language models tried on one machine, with their generation speed in
tokens per second. {{SUMMARY}}

**Machine:** AMD Ryzen AI MAX+ 395, Radeon 8060S iGPU (gfx1151, RDNA 3.5) + XDNA2 NPU,
128 GB LPDDR5X-8000 unified memory, Nobara Linux 44, kernel 7.1–7.2.
**Period:** August – 23 October 2026.

> **Read this first.** The numbers come from different harnesses and are **not** a ranking
> to the decimal. The *How* column says which one produced a figure; the legend is
> [below](#how-the-numbers-were-measured). Models that were tried but produced **no number**
> are in [their own table](#tried-but-no-number).

## The list

One row per model, with its **fastest configuration** (mean over the prompts of that run).
Differences of one or two percent between runs are noise, so the list keeps the figure from
the running service where there is one. Every other measurement of the same model is in
[All measurements per model](#all-measurements-per-model).

{{LIST}}

Generation speed is memory-bound on this machine: what counts is how many bytes are read
per token, not the parameter count in the name. Every model above 40 tok/s is either small
(8B or less) or a mixture-of-experts with few active parameters; dense models from 27B
upwards stay below 15 tok/s unless speculative decoding (MTP, DSpark) helps.

## Tried, but no number

{{NO_NUMBER}}

Figures for other models that appear in my notes (GLM-4.5-Air at 25.0 tok/s,
Qwen3-235B-A22B at 17.2 tok/s) are **third-party measurements** quoted for comparison. They
were not measured here and are therefore not in the list.

## All measurements per model

Models with more than one measurement, fastest first. Click a name to open its table.

{{VARIANTS}}

## Notes on single models

**GLM-5.3-Flash.** Needs `-fa off` (PR #27754; the MLA latent is cast to F16). Wikitext
perplexity 4.49 (4 chunks of 2048, GPU). Occupies 89 GiB loaded, 95 GiB with MTP, so it only
runs alone; the larger quants (UD-Q2_K_XL 109 GB, UD-IQ3_XXS 120 GB) exceed what this machine
can hold. MTP acceptance 54–80 %. For comparison, unsloth reports 86.5 tok/s with MTP on one
B200. The first load attempt on 2026-09-21 failed because the architecture was not yet in
the build.

**Qwen3.6-35B-A3B and Qwen3-30B-A3B, measurements of 2026-09-29.** Perplexity check
(wikitext-2, 4 × 2048): for Qwen3.6 the lab build, master and master + #29182 all give 6.3139
at `-ub 512`; master 6.3124 and master + #25666 6.3154 at `-ub 4`. Qwen3-30B: 6.6888 (lab) and
6.6770 (master, master + #29182), 6.6844 / 6.6861 at `-ub 4` with / without the new MMVQ path.
None of the new paths computes wrongly.

**Qwen3.8-Flash-Next.** Occupies 90–94 GiB when loaded and only runs alone. With the full 262,144-token context and MTP it still fits alone: 78.2 GiB GTT plus 27.1 GiB host RAM,
about 10 GiB left (probe 2026-09-29); a second 262k slot does not fit. Greedy output
with MTP differs from greedy output without it (from token 15–53 on). Checked on 2026-09-29
token by token: at every divergence the MTP token is the target model's close second choice,
and the target model alone picks that same token at 23 of 38 positions once the last three
tokens run as one batch, as in MTP verification. The divergence is batch-dependent rounding
in Vulkan, not an MTP defect.

**DeepSeek-V4-Flash.** Perplexity (wikitext): UD-IQ3_XXS 4.57, UD-IQ2_XXS 5.21. IQ2 plus draft
model occupied 108 of 124 GB and hung the amdgpu driver once; it is a measurement setup, not
an operating mode. The Lucebox rows with 4 of 6 experts reduce the expert routing and are
not the same model.

**Mistral-Small-4-119B (2026-10-02).** Stock llama.cpp generates only 0.82 tok/s on Vulkan,
whatever the settings. The cause is one line: for `mistral4`, `build_moe_ffn` marks the
`ffn_down_exps` MUL_MAT_ID as F32 precision ("src1 can exceed F16 range"), and the Vulkan
backend's `supports_op` refuses MUL_MAT_ID at F32 precision. The op falls back to the CPU in
all 36 layers, and the scheduler copies about 0.9 GB of expert weights per layer and token
(perf: 33 % memmove, the rest OpenMP barriers). The GPU itself needs only ~34 ms per token.
Still the same in upstream 254b17730 of 2026-10-02; Metal got its own fix in #29029.
Letting Vulkan take the op anyway (env-gated one-line patch) gives 35.3 tok/s and 409 tok/s
prompt, perplexity 4.3256 against 4.3248 on the CPU path (wikitext-2, 4 chunks), so no
visible overflow on that text. Mistral's own EAGLE draft is EAGLE-1 with two MLA layers in
FP8, vLLM only; llama.cpp supports EAGLE-3 with Llama layers only. Ministral-3-3B as a draft
model shares the vocabulary except tokens 36/37 (`[MODEL_SETTINGS]`), needs a relaxed vocab
check and makes it slower (21–27 tok/s). `ngram-mod` helps on code (59.5 tok/s) and hurts on
free text (30.7). 92 GiB in use, runs only alone.
Quality check on 2026-10-02 against gpt-oss-120b, same coding task as the MiMo duel
(`bench/code-duell`: an expression evaluator with Python semantics, no `eval`/`ast`; 47 fixed
cases, 500 random expressions; 3 attempts each, at most 16,000 tokens). With
`reasoning_effort: high` neither model finished: all six attempts used the whole budget for
thinking and returned no code. With Mistral at `none` (its only other setting; temperature 0.3)
against gpt-oss at `medium`: Mistral 0 of 3 usable (one stopped mid-function, one had a syntax
error, one passed 30/47 fixed and 85/500 random cases); gpt-oss 3 of 3 working in 1–2 minutes
(46–47/47, 449–500/500). Both early stops were reported as a normal end, which might also
point at an overflow from the patch; not investigated. **Decision: model deleted on
2026-10-02.** It is slower than gpt-oss-120b (35 against ~50 tok/s), takes 92 instead of
63 GiB, needs a patched llama.cpp and did clearly worse on the coding task.

**Qwen3.5-122B-A10B (2026-10-02).** Pulled again (unsloth MTP GGUF, UD-Q4_K_XL, 78.6 GB)
because DGX Spark users call it the best quality model for one Spark, especially for tool
calls. Perplexity 3.64; 22.1 tok/s without MTP, 31 with MTP (22.7 poem, 33.2 explanation, 37.0
code), 523 tok/s prompt; 73–76 GiB in use, runs only alone. Coding task (`bench/code-duell`,
thinking on, 16,000 tokens): 1 of 3 near-perfect (46/47, 499/500), one 34/47 and 280/500, one
out of budget, 7–8 minutes each; gpt-oss-120b at `medium` solved 3 of 3 in 1–2 minutes.
Tool-call test (`bench/toolcall`: 12 cases with mock tools, two rounds, everything else
stopped first): Qwen3.5-122B, gpt-oss-120b and Qwen3.6-35B-A3B all 22/24. Both Qwen models
sent an e-mail to "Thomas" without an address instead of asking; gpt-oss asked, but fetched
only one of two cities in a single step. Tool-call correctness was perfect for all three
otherwise, so the test does not separate them. **Decision: model deleted on 2026-10-02.** No
advantage over gpt-oss-120b, which is faster (~50 against 31 tok/s) and smaller (63 against
76 GiB).

**Service builds against upstream (2026-10-02).** The four service models, each with its frozen
lab build and switches against upstream 254b17730 of the same day (llama-bench, `-fa 1`, the
service's `-ub`, everything else stopped):

| model | prompt 2048, lab → upstream | generation, lab → upstream | perplexity, lab / upstream |
|---|---|---|---|
| Qwen3.6-35B-A3B (hybrid) | 1841 → 1324 (−28 %) | 63.0 → 63.1 | 6.3064 / 6.3064 |
| Qwen3.8-27B coder (hybrid2) | 450 → 335 (−26 %) | 12.3 → 12.3 | 6.2792 / 6.2810 |
| gpt-oss-120b (gptoss) | 1399 → 1407 | 53.7 → 53.8 | 1096 / 1112 |
| Qwen3-30B-A3B (gptoss) | 1642 → 1262 (−23 %) | 94.9 → 93.4 | 6.6888 / 6.6770 |

With MTP on the server (three greedy prompts): Qwen3.6 53/93/103 tok/s (lab) against 58/88/97
(upstream), the coder 15/25/30 in both. Upstream has not caught up with the lab's prompt
kernels (the concat tiling of E040, the packed matmul); generation is the same. The services
stay on their frozen builds. gpt-oss-120b's perplexity on raw wikitext is about 1100 in both
builds, so it is not a build difference; why it is that high on plain text was not checked
(the model does solve the coding task, see the Mistral note).

**colibri Qwen3.6 with the tiled Vulkan GEMMs (2026-10-02).** colibri #1834 (tiled GEMM with
cooperative matrix) and #1837 (prefill projections per block of rows), measured end to end
with the `Kreuzzelg/qwen36-35b-a3b-colibri-i4-gs64` container, a 583-token prompt and all
experts in RAM, Performance mode (120 W). Vulkan prefill doubles, 22.9 → 48.5 tok/s, and so reaches the CPU's 48.9 but
not beyond it: the device GEMMs take only 0.73 s of the ~12 s, the rest is routed-expert work
on the CPU. Generation is 29.6 tok/s on the CPU and 20.4 with Vulkan, the same before and
after. For comparison, llama.cpp runs the same model at 1841 tok/s prompt and 63 tok/s
generation (97 with MTP). On the operation level the new kernel is 12.6x faster at M=256
(see the colibri discussion #1590).

**Inkling 2 Mini (Thinking Machines, 2026-12-03).** A 26B MoE with 3.4B active parameters and a looped trunk:
layers 6–17 run three times per token, so about 5.4B parameters are computed per token. 20 of its 24 layers use
sliding-window attention (1,024 tokens), which keeps the KV cache at about 32 KiB per token in f16: the full
1M-token context would take 32 GiB (17 GiB with a q8_0 cache). It runs on llama.cpp master (32da68d), Vulkan.

| Quant | Size | KL divergence vs NVFP4 | Same top token | Coding duel (2 runs) |
|---|---:|---:|---:|---|
| **NVFP4 (the original format)** | 17.6 GB | – | – | **53 + 51 = 104/110** |
| Q8_0 | 27.8 GB | 0.0026 | 97.8 % | 43 + 34 = 77/110 |
| Q4_K_M | 18.7 GB | 0.0060 | 96.8 % | 40 + 55 = 95/110 |
| UD-Q4_K_XL on Gufo 0.39.0 + DFlash2 (NVFP4 experts kept) | 17.6 GB | – | – | 52 + 53 = 105/110, 15 and 10.5 min per run (llama.cpp NVFP4: 31–37 min) |

KL divergence: `llama-perplexity` on wikitext-2, 60 chunks of 2048 tokens, NVFP4 perplexity 5.714. For scale, the
**same NVFP4 file and build with only a different batch size** (`-ub 256` instead of 512) also gives a KL divergence
of 0.0025 and 97.9 % same top token, while a repeat with the same settings gives exactly 0. Any change in rounding
order flips some of the 8-of-128 expert choices, and that spreads through the 48 layer passes. So Q8_0 cannot be told
apart from the original, and Q4_K_M is about 2.4 times that floor. The duel spread between the quants is run-to-run
noise, not the quant; Q8_0 lost its points in two reasoning loops on the same task. NVFP4 is the model as released (FP4 values with an FP8 scale per
16), the ggml-org GGUF stores it bit for bit, and it is the smallest and the most accurate file at once. It took
about 37 and 31 minutes for the six duel tasks, against 10–13 minutes for Qwen3.8-Flash-Next.

Speculative decoding helps a lot, and all of it is in master:

| Setting (server, temperature 0) | File rewrite | Text replace | New code |
|---|---:|---:|---:|
| no draft | 31.3 | 31.8 | 32.3 |
| DSpark draft head (unsloth, 0.5 GB), `--spec-draft-n-max 2` | 48.4 | 36.4 | 39.5 |
| `ngram-simple` 16/64 (prompt lookup) | 111.0 | 51.0 | 31.2 |
| **`ngram-simple,draft-dspark`** | **129.3** | **62.6** | 37.8 |

tok/s. With the recommended temperature 1.0 the DSpark head gives 35.3 instead of 31.2 tok/s (acceptance 53–70 %);
a draft length of 3 is slower than 2. Our own lab patch that takes n-gram keys from the prompt only adds 1–3 %, and
our prompt-phase attention patch was not ported: attention is 4 % of a 2,048-token prompt and 13 % at 16k depth.
The larger cost is elementwise work (36 % of prompt processing) from the loop gates and the relative position bias.
We tried to cut that work in the graph (lab experiment E081: one stacked matmul for the loop gates, the clip and
convolution scales folded into the attention scale and norm epsilon, copy-free depth mixing). Plain decoding gets 3 %
faster (33.1 → 34.1 tok/s), but with `ngram-simple,draft-dspark` nothing is left: the 3-token verification batches
are not faster, and the folds change rounding enough that the drafts hit less often. Not worth using.

**Gufo is the better engine for Inkling** (lab experiment E082). Gufo 0.39.0 has its own Inkling path (HIP) and runs the
DFlash2 draft model from incoai. Same prompts, temperature 0, tok/s:

| Engine, setting | File rewrite | Text replace | New code | First token, 2.2k prompt |
|---|---:|---:|---:|---:|
| llama.cpp Vulkan, no draft | 31.4 | 31.9 | 32.4 | 3.8 s |
| llama.cpp Vulkan, DFlash2, draft length 3 | 50.0 | 48.7 | 46.1 | |
| llama.cpp Vulkan, `ngram-simple` + DSpark or DFlash2 | 132–133 | 63–67 | 36–38 | |
| Gufo, no draft | 46.7 | 48.1 | 48.9 | 1.1 s |
| **Gufo, DFlash2** (prompt lookup built in) | **214** | **133** | **84** | 1.1 s |

Gufo runs Unsloth's UD-Q4_K_XL, which keeps the NVFP4 experts. llama.cpp with that same file is no faster than with
NVFP4, so the gap is the engine, not the weights. Gufo's answers are identical with and without a draft. Gufo also
loads the ggml-org NVFP4 file, but then the DFlash2 draft does nothing. llama.cpp master can run DFlash2 too, after
converting incoai's draft with `--target-model-dir`. Without prompt lookup it gives +40–70 %, and the draft length
must be cut to 3: at 7 only 38 % of the drafts are accepted. On top of `ngram-simple` it adds nothing.

**Qwen4-35B-A3B (2026-12-04).** A 35B MoE with 3B active parameters: 30 gated-delta-net layers, 10 attention
layers with a sparse-attention indexer (2,048 selected tokens), hyper-connections (4 streams) and an 11.5 GB per-layer
embedding table. llama.cpp master runs it; the halo-box fork with our lab commits doubles prompt speed. Most of the
decode time went to the dense Q8_0 matrices, so we requantized only the dense trunk and the output head to Q5_K
(experts and the table untouched): 33.1 GiB, KL divergence 0.045 against the original, 91.6 % same top token.

| Build, weights | Prompt (pp2048) | Generation (tg128) | File rewrite | Text replace | New code |
|---|---:|---:|---:|---:|---:|
| llama.cpp master, UD-Q4_K_XL | 1390 | 48.5 | 242 | 151 | 66 |
| halo-box + lab, UD-Q4_K_XL | 2620 | 51.2 | 337 | 204 | 79 |
| **halo-box + lab, dense trunk Q5_K** | 2427 | **60.5** | **351** | 196 | **87** |
| halo-box + lab, UD-Q6_K_XL experts, trunk Q5_K | 2110 | 57.2 | 287 | 179 | 82 |

tok/s; the three right columns are server runs with prompt lookup (`ngram-simple`, keys from the prompt only) plus
the MTP head (2 drafts on halo-box, 3 on master), temperature 0, no thinking.

Coding duel (six tasks, 55 hidden tests, thinking on, temperature 1.0, top_p 0.95, top_k 20):

| Weights, output budget | Seed 1 | Seed 2 | Seed 3 | Time per run |
|---|---:|---:|---:|---|
| trunk Q5_K, 24k tokens | 40 | 42 | | |
| **trunk Q5_K, 48k tokens** | **48** | **49** | **55** | 14–20 min |
| UD-Q6_K_XL experts, 48k tokens | 50 | 47 | 42 | 19–22 min |
| Fable-5-Coding-Distilled (community LoRA), Q4_K_M, 48k tokens | 42 | 33 | 42 | 5–8 min |
| same, `reasoning_effort: xhigh` | 42 | 41 | 42 | 9–13 min |

**Give it at least 48k output tokens.** Qwen4 thinks 11–29k tokens on the harder tasks, writing and checking the
whole program inside its reasoning, and a 24k limit cut the hardest task off every time. With 48k it averages
about 101/110 over two runs (Flash-Next 110, Inkling on Gufo 105, NariQ 99). On the first two tasks we also checked
the causes: the original Q8_0 trunk, running without drafts, and llama.cpp master all land inside the seed spread;
temperature 0.6 is clearly worse (46 against 59 of 63 points). The six-bit experts cost 5–18 % speed and 15 GB
and bring nothing measurable.

**The "Fable 5 coding distill" of Qwen4 is worse, not better** (2026-12-17). `banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF`
is a rank-32 LoRA trained for 50 steps on 400 coding traces cut at 4096 tokens, published without any evaluation. Same server,
drafter and sampling as above: 42, 33 and 42 of 55 against 48, 49 and 55 for the base model. It thinks 5–10 times less
(about 5k tokens per answer instead of up to 29k) and loses most on the tasks where long reasoning pays off (interval
merging 4.7 against 10.3 of 11, path search 2 against 5 of 6). A run takes 6.5 minutes instead of 14–20. Asking for more
thinking (`chat_template_kwargs: {"reasoning_effort": "xhigh"}`, the step above the default `high`) raises it to about
8k tokens per answer and 41.7 points on average, still nine below the base model. Its Q4_K_M has no
imatrix, which explains a point or two at most. Running it needs the PLE table: the one inside our Q5_K file is refused
because the chat template differs, so the table was copied into a file of its own.

**gpt-oss-120b.** Generation sits at 85 % of the memory-bandwidth ceiling (62.9 tok/s). The
EAGLE3 draft model makes it slower.

**GLM-5.2.** Realistic speed is 0.8–1.0 tok/s. `TOPK=4` reduces the expert routing and is
not the same model.

**NPU.** The same Gemma 4 E4B weights are about 5× slower on the NPU than on the iGPU. The
NPU is a second compute unit that runs while the iGPU is busy, not an accelerator.

**Muse Glimmer 1.5 30B (2026-12-20).** Meta's model from 2026-12-18 is dense: 29.6B parameters including a 1.8B
vision encoder, 52 layers of which only 13 attend over the whole context (the others use a 2,048-token window). Meta
ships INT4 weights trained for that format (quantization-aware distillation, group size 256) and a DFlash2 draft model.
Without a draft, llama.cpp reads 14.6 GiB per token at 13.8 tok/s, which is the memory bandwidth limit. Everything above
that comes from drafting. Same prompts as for Inkling and Qwen4, reasoning_effort low (the chat template has no "off"),
temperature 0, tok/s:

| Engine, setting | File rewrite | Text replace | New code | First token, 1.6k prompt | Memory, 1M context |
|---|---:|---:|---:|---:|---:|
| llama.cpp Vulkan, DFlash2, draft length 15 (Meta's default) | 74 | 58 | 47 | 4.8 s | 36 GB |
| llama.cpp Vulkan, DFlash2, draft length 4 | 50 | 48 | 45 | | |
| llama.cpp Vulkan, `ngram-simple` + DFlash2, draft length 8 | 127 | 64 | 35 | | |
| **Gufo + franzmoca/muse-glimmer-gufo-extension 0.1.0** (HIP), DFlash2 | **147** | **135** | **101** | 2.5 s | 32 GB |

The Gufo extension builds into Gufo main (107c2c2, `nix build`; no Gufo release has the extension API it needs yet) and
reads Meta's INT4 safetensors, not the GGUF. Coding duel (six tasks, 55 hidden tests, reasoning_effort low, temperature
1.0, top_p 0.95, top_k 64, seeds 1-3): llama.cpp 55 + 55 + 49, Gufo 55 + 53 + 46, the 46 because one answer opened its
code block with "```pythonimport" (55 once a newline is added). Gufo needs about 3 minutes per duel run, llama.cpp about 6.
The model thinks briefly at low effort: 0.4-2.8k tokens per task, against up to 29k for Qwen4.

**All ai395 services at depth (2026-12-21).** Every service started from its own start script, all others off, one
warm-up prompt, then one fresh prompt per depth (llama.cpp source with a unique prefix, so no cache hit) followed by a German
summary question; 300 output tokens at temperature 0. Cells: prompt read tok/s (tokens / time to first token, client wall
clock) / output tok/s afterwards. Output here is prose with thinking, so drafts help less than in the code probes above.
"–" = beyond the service's context per slot.

| Service | 4k | 32k | 128k | 256k | 512k | 1M |
|---|---:|---:|---:|---:|---:|---:|
| Qwen4-35B-A3B, llama.cpp lab, 1M | 1637 / 55 | 1853 / 61 | 1663 / 53 | 1461 / 52 | 1206 / 50 | 889 / 42 |
| Muse Glimmer 1.5 30B (dense), Gufo, 1M | 599 / 27 | 566 / 24 | 443 / 20 | 330 / 18 | 222 / 15 | 134 / 11 |
| Mistral 5 Nano, Crucible, 262k | 1186 / 49 | 1201 / 44 | 954 / 38 | 772 / 35 | – | – |
| Inkling 2 Mini, Gufo, 262k | 1215 / 47 | 1144 / 39 | 879 / 36 | 663 / 32 | – | – |
| Qwen3.6-35B-A3B, llama.cpp lab, 262k | 1201 / 68 | 1066 / 57 | 584 / 33 | 335 / 19 | – | – |
| Qwen3.6 family service, 2 x 262k | 1204 / 71 | 1061 / 58 | 585 / 35 | 338 / 22 | – | – |
| Qwen3.8-27B Uncensored Q8_0 (dense), llama.cpp, 262k | 359 / 14 | 316 / 13 | 190 / 10 | **GPU crash** | – | – |
| Gemma 4 31B Q5_K_M (dense), llama.cpp, 2 x 32k | 143 / 18 | **GPU crash** | – | – | – | – |
| Qwen3-30B-A3B-2507, llama.cpp, 32k | 1463 / 77 | 760 / 41 | – | – | – | – |
| Qwen3-1.7B, llama.cpp, 2 x 8k | 4960 / 83 | 4397 / 74 | – | – | – | – |

Filling 1M took Qwen4 19 minutes and Glimmer 2 h 9 min. The two dense llama.cpp models crashed the GPU: Gemma 4 31B
at 31k tokens and Qwen3.8-27B at about 250k (after 35 minutes of prompt reading), both times `amdgpu ring comp_1.1.0
timeout` and `ErrorDeviceLost` in llama-server; the kernel reset the compute queue and the machine stayed usable.
Sweep script and raw results: `bench/tiefe-2026-12-21` on ai395 (not in this repo).

**Same sweep on Gufo, the same evening (2026-12-21).** Three of the services were also run on Gufo with the identical
script, to see whether a faster engine exists for them (Gufo 0.44.0 official image; Gemma via the franzmoca
gemma4 extension, nix-built on Gufo main):

| Model on Gufo | 4k | 32k | 128k | 256k | 512k | 1M |
|---|---:|---:|---:|---:|---:|---:|
| Qwen4-35B-A3B UD-Q4_K_XL + DFlash2, 1M | 3165 / 78 | 3123 / 85 | 3034 / 90 | 2914 / 81 | 2771 / 82 | 2486 / 73 |
| Qwen3.8-27B Uncensored Q8_0 + DFlash2, 262k | 437 / 17 | 421 / 17 | 317 / 13 | 235 / 9 | – | – |
| Gemma 4 31B QAT UD-Q4_K_XL + MTP, 128k | 450 / 30 | 396 / 24 | 274 / 15 | – | – | – |
| Gemma 4 26B-A4B UD-Q6_K_XL + MTP, 262k | 2944 / 68 | 2397 / 64 | 1442 / 46 | 922 / 34 | – | – |

No GPU crash on Gufo: Gemma 31B reached 124k (llama.cpp crashed at 31k) and the 27B dense model 259k (llama.cpp crashed
at ~250k). Qwen4 on Gufo reads 1M tokens in 7 minutes instead of 19 and needs 41 GB instead of 56; in the code-rewrite
probes (T 0, thinking off, both engines measured back to back) new code 167 vs 98 tok/s, text 326 vs 229, file rewrite
391 vs 352. Gufo does not load the own Q5_K trunk requant (`output.weight` Q5_K unsupported), so it runs plain
unsloth UD-Q4_K_XL.

## Speech models (Gufo 0.22.0)

Not language models and not measured in tok/s, so **not in the list or in `models.csv`**.
Measured on 2026-10-23 as candidates for a local pronunciation trainer, which today uses
faster-whisper small (CPU) for recognition and Pocket TTS / Kokoro (CPU) for speech.
Gufo 0.22.0 (7b1bf04, container `gufo-runtime`, ROCm), `gufo serve asr|tts`, all other
services stopped.

**Speech recognition: Qwen3-ASR 1.7B** (4.5 GiB GTT), against faster-whisper on the CPU (int8,
greedy, no VAD). WER on 100 FLEURS test sentences per language; "app words" are 104
synthetic clips of single words and short sentences (Kokoro / espeak, 26 of them pitched up
to a child's voice); speed is audio seconds per compute second.

| | Qwen3-ASR 1.7B (Gufo, iGPU) | whisper small (4 threads) | whisper large-v3-turbo (16 threads) |
|---|---:|---:|---:|
| FLEURS German, WER | **2.8 %** | 10.1 % | 4.6 % |
| FLEURS English, WER | **3.9 %** | 6.7 % | 5.9 % |
| FLEURS French, WER | **5.3 %** | 14.8 % | 6.8 % |
| FLEURS speed (× real time) | 10.9–15.2 | 14.7–20.1 | 10.6–14.1 |
| app words, exactly right | **64/104** | 49/104 | 58/104 |
| of them child voice | **18/26** | 12/26 | 17/26 |
| app words, median time per clip | **157 ms** | 335 ms | 755 ms |

whisper small loops on some one-word clips (whole repeated sentences); Qwen3-ASR does not.
The API returns text only, no word timestamps or word probabilities.

**Speech synthesis: Qwen3-TTS 1.7B** (12 Hz; CustomVoice 5.7 GiB, Base with voice cloning
6.0 GiB GTT). 24 texts (6 German tutor sentences, 9 English and 9 French words or short
sentences), streamed PCM, second of two rounds. Intelligibility = WER of whisper
large-v3-turbo transcribing the output; first audio = time to the first PCM chunk (CPU
baseline: whole utterance, no streaming).

| | WER de / en / fr | first audio (median) | speed (× real time) |
|---|---|---|---|
| baseline: Pocket TTS "eve" (de), Kokoro bf_emma / ff_siwis (en / fr), CPU | 10 / 13 / 20 % | de 888 ms, en 129 ms, fr 164 ms | 4.5–5.9 |
| Qwen3-TTS Base, cloned from the three baseline voices | **3 / 9 / 15 %** | 225–250 ms | 1.7–2.2 |
| Qwen3-TTS CustomVoice "serena" | 6 / 4 / 65 % | 181–185 ms | 2.1–2.4 |
| Qwen3-TTS CustomVoice "ryan" | 3 / 4 / 250 % | 181–183 ms | 2.2–2.4 |

The CustomVoice speakers cannot speak French: "dix-sept" turned into 37 s of babble with
"ryan". Cloning works in all three languages, but once the end of the reference clip leaked
into the output. Single-word WER is coarse (6–9 texts per language, digits vs. spelled-out
numbers count as errors).

## The same model on other machines

Not Strix Halo, and therefore **not in the list or in `models.csv`**: Qwen3.6-35B-A3B on the
two other machines that serve it under the same alias, measured on 2026-10-02 for comparison.
The question was whether an old workstation with an 11 GB card can take part as a third
backend. It can.

| Machine | Quant, file size | llama.cpp, configuration | Generation tok/s | Prompt tok/s |
|---|---|---|---:|---:|
| **245k**: Core Ultra 5 245K, RTX 5080 16 GB | UD-IQ3_XXS, 13.1 GB | 4fea119, CUDA, everything in VRAM, MTP | **275** | 4189 |
| 245k (re-measured 2026-11-04) | UD-IQ3_XXS, 13.1 GB | 4fea119, CUDA, `--fit on`, MTP | 255.7 | 4073 |
| 245k | UD-IQ3_XXS, 13.1 GB | same, MTP, `-ub 2048` | 174.1 | 4814 |
| 245k | UD-IQ3_XXS, 13.1 GB | same, no MTP | 171.2 | 4487 |
| Strix Halo (this list, other harness) | UD-IQ4_XS, 17 GB | lab build, Vulkan, MTP, `-ub 2048` | ≈ 97 (63 without MTP) | 1841 |
| **x9**: Xeon E5-2697 v2, 64 GB DDR3-1333, RTX 2080 Ti 11 GB | UD-IQ3_XXS, 13.1 GB | bed0a85, CUDA, `--fit on --fit-target 384`, MTP, `-ub 2048` (the service) | **46.8** | 1105 |
| x9 | UD-IQ3_XXS, 13.1 GB | same, `-ub 512` | 49.2 | 497 |
| x9 | UD-IQ3_XXS, 13.1 GB | `--fit on` (1024 MiB margin), MTP, `-ub 512` | 50.0 | 453 |
| x9 | UD-IQ3_XXS, 13.1 GB | `--fit on`, no MTP, `-ub 512` | 45.2 | 516 |
| x9 | UD-IQ3_XXS, 13.1 GB | `--fit on` (1024 MiB margin), MTP, `-ub 2048`, over the LAN | 39.5 | 1019 |
| x9 | UD-IQ3_XXS, 13.1 GB | `--fit-target 384`, MTP, `-ub 512`, 24 threads instead of 12 | 35.0 | 489 |
| x9 | Q4_K_M, 19 GB | `--fit on`, separate MTP head (`-md`), `-ub 512` | 48.4 | 234 |
| x9 | UD-IQ4_XS, 17 GB | `--fit on`, MTP, `-ub 512` | 39.8 | 304 |

Harness: `llama-server`, `/v1/chat/completions`, temperature 0, prompt cache off, 32,768-token
context, one warm-up request, then **one run each**: 500 new tokens for a coding prompt
(generation) and a 7,362-token prompt of C++ source (prompt speed). The Strix Halo row is
taken from the list above (2,048-token prompt) and was not measured again that day. Script and
raw results: [`other-machines/`](other-machines/).

What the x9 runs show:

* **The model does not fit into 11 GB, and it hardly matters.** `--fit` puts about 10 GB on
  the card (10.3 of 11 GB in use) and leaves the remaining expert weights in RAM.
  With 3B active parameters the CPU share stays small, even on a 2013 Xeon without AVX2 and
  with DDR3. The estimate before measuring was 8–15 tok/s.
* **`-ub 2048` doubles prompt speed** (497 → 1105 tok/s) and costs a few percent of generation.
  With the larger batch the default `--fit` margin of 1024 MiB pushes too much onto the CPU
  (39.5 tok/s); `--fit-target 384` restores it (46.5–46.8).
* **12 threads, not 24.** Hyper-threads make generation slower (35 against 49 tok/s).
* **MTP gains only about 10 %** here (45.2 → 50.0), against roughly 50 % on Strix Halo.
* **Larger quants mainly cost prompt speed**: more of the model sits in RAM, and prompt
  processing drops to 234–304 tok/s, while generation stays at 40–48 tok/s.

What the x9 re-measurement with a newer llama.cpp shows (2026-11-25, `other-machines/2026-11-25-x9.jsonl`):

Same card and workstation, 16,384-token context, `-ngl 99 -fa on -b 2048 -ub 2048 -t 12 -np 1`. The model is a
mixed file used by the x9 service since 2026-10-06 (expert layers 0–11 in Q4_0, the other experts in IQ3_XXS,
the rest in IQ4_XS; 15.6 GB). The harness differs from the table above, so compare only within this table:
generation is all tokens over all time for three texts (English prose, German prose, Python) of 500 tokens each
at temperature 0, prompt speed is the median of three 4,017-token prompts
([`x9-moecache-bench.py`](other-machines/x9-moecache-bench.py)). Two values mean two runs.

| llama.cpp | Experts and loading | Speculation | Generation tok/s | Prompt tok/s |
|---|---|---|---:|---:|
| bed0a85 (2026-10-03) | `--n-cpu-moe 12`, mmap (the service until now) | — | 67.7 / 67.7 | 1260 / 1244 |
| bed0a85 | `--n-cpu-moe 12 -lm none` | — | 65.4 | 1719 |
| 5917b39ff (2026-11-25) | `--n-cpu-moe 12`, mmap | — | 67.2 / 66.4 | 1357 / 1356 |
| 5917b39ff | `--n-cpu-moe 12 -lm none` | — | 68.6 | 1954 |
| 5917b39ff | `--n-cpu-moe 12 --moe-cache-mib 600`, mmap | — | 39.4 | 1401 |
| 5917b39ff | `--n-cpu-moe 20 --moe-cache-mib 2000 -lm none` | — | 69.8 | 1869 |
| 5917b39ff | `--n-cpu-moe 28 --moe-cache-mib 4300 -lm none` | — | 80.2 | 1843 |
| 5917b39ff | `--n-cpu-moe 40 --moe-cache-mib 6000 -lm none` | — | 75.3 | 1615 |
| 5917b39ff | `--n-cpu-moe 40 --moe-cache-mib 7600`, mmap | — | 71.6 | 1279 |
| 5917b39ff | `--n-cpu-moe 40 --moe-cache-mib 7600 -lm none` | — | 83.8 | 1805 |
| 5917b39ff | same, `--moe-cache-cpu-share 0.5` | — | 77.9 | 1787 |
| 5917b39ff | `--n-cpu-moe 40 --moe-cache-mib 8200 -lm none` | — | 86.9 / 86.6 | 1891 / 1890 |
| 5917b39ff | `--n-cpu-moe 40 --moe-cache-mib 6500 -lm none` | MTP, 1 draft (84 % accepted) | 94.6 | 1605 |
| 5917b39ff | same | MTP, 2 drafts (73 %) | 99.5 / 99.7 | 1600 / 1602 |
| 5917b39ff | same | MTP, 3 drafts (62 %) | 96.5 | 1600 |
| **5917b39ff** | **`--n-cpu-moe 40 --moe-cache-mib 7000 -lm none` (the new service)** | **MTP, 2 drafts (73 %)** | **103.9 / 104.3** | **1643 / 1655** |
| 5917b39ff | `--n-cpu-moe 40 --moe-cache-mib 7200 -lm none` | MTP, 2 drafts (73 %) | 106.1 | 1677 |

* **The update alone changes little**: with the old settings, generation is unchanged and prompt speed rises by 8 %
  (14 % with `-lm none` on both builds).
* **The gain comes from the new MoE cache** (`--moe-cache-mib`): all experts stay in RAM and the card keeps the
  most used ones. Together with MTP the service goes from **67.7 to 104 tok/s (+54 %)** and from about 1250 to
  1650 prompt tok/s (+32 %).
* **`-lm none` matters.** It pins the host experts, so uploads run at full link speed: 71.6 → 83.8 tok/s generation
  with a 7600 MiB cache.
* **A small cache is worse than none** (39.4 tok/s with 600 MiB), and letting the CPU compute half of the misses
  did not help on this machine (77.9 against 83.8).
* **MTP now pays**: +20 % (86.9 → 104 tok/s, at a smaller cache). On the old settings it had cost speed (2026-10-06).
* **Leave room on the card.** Out of memory, partly only after loading: 8500 MiB cache without MTP, 7600 MiB with
  MTP. Hence 7000 MiB. A stress test with that setting
  ([`x9-moecache-stress.py`](other-machines/x9-moecache-stress.py)) ran 41 rounds in 464 s with prompts up to
  about 15,200 tokens, no error, peak 10,272 of 11,264 MiB, 92.2 tok/s generation with half of the requests
  sampled at temperature 0.8.
* **Correctness**: perplexity without the cache is the same on both builds (7.2411 against 7.2463 ± 0.14, 64 chunks
  of 512 tokens of wikitext-2). The perplexity run does not exercise the cache; with it, 19 of 20 first-token probes
  have the same top token as the new build without the cache (largest probability difference 0.07).

What the 245k re-measurement (2026-11-04, `other-machines/2026-11-04-245k.jsonl`) shows:

* **The first figure is roughly reproduced.** 255.7 against 275 tok/s generation (-7 %) and 4073 against 4189 prompt tok/s, same build, one run each and no variance estimate, so the gap may be noise; the 7,382-token prompt is the `sampling.cpp` of the local checkout (20 tokens longer than on the x9), run with [`other-machines/x9bench-245k.py`](other-machines/x9bench-245k.py), a copy of `x9bench.py` with other paths and 14 threads.
* **`-ub 2048` is a loss on a 16 GB card, as on the x9**: prompt speed rises (4073 → 4814) but generation drops from 256 to 174 tok/s, because the larger compute buffer pushes experts to the CPU (resident set 1.4 → 7.9 GB).
* **MTP gave +49 %** on the 5080 in this pair of runs (171 → 256 tok/s), against +10 % on the x9 (another machine and day).
* **A dense 24B model needs the whole card.** Devstral Small 2 24B (Q4_K_M, 13.3 GiB) generates 24.6 tok/s with a q8_0 KV cache at 32k context (layers spill to the CPU), 35 with a q4_0 KV cache, and **56 tok/s** once `--fit-target 200` keeps every layer on the GPU (15.4 of 16.3 GiB used). Single requests, so orders of magnitude only. At 48k context the KV cache no longer fits next to the weights.

### Qwen3.8-27B NariQ on the RTX 5080 (245k, 2026-11-30)

The first dense 27B model here that is both capable and reasonably fast on a 16 GB card. NariQ (nari-labs) is a
trellis-coded 3.0 bpw quant: 10.1 GB for the weights, so the whole model plus a long KV cache fits on the RTX 5080.
It only runs in the fork [nari-llama.cpp](https://github.com/nari-labs/nari-llama.cpp) (b12431-nariv0), built here
with CUDA 12.9 for `sm_120a`. NariQ kernels need compute capability 8.0 or newer, so the RTX 2080 Ti on x9 is out.

| Configuration | Generation tok/s | Prompt tok/s |
|---|---:|---:|
| fork as released, f16 KV cache, empty / 32k / 64k context | 65.1 / 55.5 / 49.0 | |
| fork as released, q8_0 KV cache, empty / 32k / 64k / 120k context | 64.0 / 52.5 / 45.5 / 36.2 | 1,634 (pp2048) |
| **+ own patch: q8_0 K/V in the MMA flash-attention kernel**, same depths | **63.8 / 58.1 / 52.5 / 46.3** | |
| fork merged with upstream `aa631e0` (428 commits newer), q8_0 KV, empty context | 64.5 | 1,636 |

`llama-bench`, `-fa 1`, tg32 at the given depth (`-ub 256` for the depth rows), three runs each.

* **Context.** With `--fit-target 512` and one slot: 85k tokens with an f16 KV cache, 143k with q8_0, 243k with
  q4_0 (needle found at 122k and 208k). The service runs 128k with q8_0 and the vision projector on the CPU,
  15.1 of 16.3 GB in use. Leave `--fit` at its default 1024 MiB margin and it moves one layer to the CPU: 15 instead
  of 62 tok/s.
* **Long context was slow because of the attention kernel, not the card.** With a quantized KV cache llama.cpp
  decodes in the vector kernel, where each of the six query heads that share a K/V head dequantizes the same q8_0
  data: about 345 GB/s effective, compute bound. The patch lets the tensor-core kernel convert each K/V tile to FP16
  once while loading it: about 740 GB/s, **+15 % at 64k, +28 % at 120k**, and q8_0 is now faster than an f16 cache
  (49.0 tok/s at 64k). KL divergence against the vector kernel 0.000006, all 4,591 `FLASH_ATTN_EXT` backend tests pass.
  A first version that loaded the rows one by one was slower than before (39.6 tok/s at 64k): with 64 KiB of shared
  memory per block only one block fits on an SM, so every load waited in turn.
* **The upstream merge brings no speed** for this model (+0.8 % at empty context, the rest within noise), since 76 %
  of a decode step is the trellis GEMV, which runs at about 83 % of the card's bandwidth. It does bring server and
  correctness fixes; perplexity is unchanged (7.1263 ± 0.108, wikitext-2, 100 chunks of 512).
* **`-ub 512` is the right batch.** 1024 gives +0.3 % prompt speed for 1.7 GB more compute buffer, 2048 does not fit;
  256 costs 9 % prompt speed and frees room for about 25k more tokens of context.

**How good is it?** On the six-task coding duel with 55 hidden tests that was used for the coder models on Strix Halo
(reasoning effort medium, temperature 1.0, two runs):

| Model | Run 1 | Run 2 | Time for 6 tasks |
|---|---:|---:|---|
| Qwen3.8-Flash-Next (MoE coder, Strix Halo, ~90 GiB) | 55/55 | 55/55 | 614 s / 800 s |
| Qwen4-35B-A3B, trunk Q5_K, 48k output tokens (Strix Halo, ~46 GiB) | 48–55/55 (3 seeds) | | 863–1173 s |
| **Qwen3.8-27B NariQ (RTX 5080, 10 GB)** | 46/55 | 53/55 | 819 s / 654 s |
| GLM-5.3-Flash IQ2_XXS (Strix Halo) | 36/55 (high) | 46/55 (low) | |
| Laguna S 2.1 (Strix Halo) | 46/55 | 26/55 | ~32 / ~47 min |

Its misses were one regex group numbered wrong (which failed eight tests of one task) and one bug fix left
incomplete; every other task was solved, including the INI parser that Laguna and GLM failed. Flash-Next stays the
more reliable coder; NariQ is the best dense model so far, at the same wall-clock time on a single consumer card.

## How the numbers were measured

| Code | Harness | Settings | Comparable with |
|---|---|---|---|
| **A** | Smoke test through Ollama and Lemonade, 2026-09-15 | six short German tasks, 400-token output cap, "tok/s warm", one run per model | other A rows |
| **B** | Candidate run, 2026-09-16 | same six tasks, 2000-token cap, thinking switched off | other B rows, roughly A |
| **C** | `llama-bench` | `-ngl 999 -p 512 -n 128` unless the configuration says otherwise, 2–3 repetitions | other C rows |
| **D** | `llama-server`, `vllm serve` or the running service | fixed prompts, median or mean; with speculative decoding where stated | same model only |
| **E** | colibri (`JustVugg/colibri`) | decode speed as reported by the engine | other E rows |

Caveats that apply to the whole list:

* **A and B are single runs.** They are good for orders of magnitude. Speed spot checks were
  reproducible (gpt-oss-120b 49.0 / 48.2 / 49.3 across three runs).
* **Speculative decoding (MTP, DSpark, EAGLE3) depends on the text.** Code and prose give
  different acceptance rates; the figure is the mean or median over the stated prompts.
* **Prompt speed depends on prompt length and micro-batch.** Compare it only within one model.
* **August HIP (ROCm) figures come from a build that computed wrong results** on gfx1151
  (perplexity 663 instead of 5.6). The corrected build of 2026-09-14 runs at the same speed,
  so the figures stand as speed measurements and nothing more.
* **Nothing else may run during a measurement.** A parallel image generation halved Gemma's
  speed (56.8 → 24.7 tok/s) and the number looked plausible.
* **Software stack matters more than flags.** The same model went from 11.9 to 18.3 tok/s by
  changing the llama.cpp build; all flag and system tuning together brought under 3 %.
* **The list says nothing about quality.** About half the models in the smoke test scored
  6/6; the task results are in the source repositories.
* **One coding-agent task, five models, one run each** (2026-11-04, uncontrolled sampling): a
  picture of who finished, not a ranking; see [`agent-task-test-2026-11-04.md`](agent-task-test-2026-11-04.md).
* **Two coding-agent tasks, Mistral 5 Nano against Qwen3.8 Flash-Next, two runs each** (2026-12-20):
  both solve both, Mistral 5 Nano is done in 4-22 minutes; see [`agent-task-test-2026-12-20.md`](agent-task-test-2026-12-20.md).

## Adding a measurement

`models.csv` is the only place where numbers are entered. The tables in this README and
`index.html` are generated from it:

```bash
python3 build.py        # rewrites README.md and index.html
```

| Column | Meaning |
|---|---|
| `gen_tok_s`, `prompt_tok_s` | numbers, used for sorting; leave `gen_tok_s` empty for a model that produced no number |
| `gen_text`, `prompt_text` | optional display text where the measurement is a range, for example `30–36` |
| `how` | harness code A–E from the table above |
| `best` | `1` for the row that represents the model in the main list, exactly one per model |

Edit `README.template.md` for the prose and `template.html` for the page, not the generated
files.

## Sources

| Repository | What it holds |
|---|---|
| [strix-halo-deepseek-v4](https://github.com/huppiflupp/strix-halo-deepseek-v4) | DeepSeek-V4-Flash protocol, `BENCHMARKS.md`, `GPT-OSS-120B.md`, HIP against Vulkan |
| [strix-halo-npu-linux](https://github.com/huppiflupp/strix-halo-npu-linux) | `MODELS.md`: the 19-model smoke test, NPU against iGPU |
| [colibri fork](https://github.com/huppiflupp/colibri), branch `decode-gpu` | Qwen3.6 GPU decode in colibri |
| ai395-setup (private) | candidate run, colibri and Qwen3.8 measurements |
| strix-halo-kernel-lab (private) | lab book, the gains of the lab builds, the first GLM-5.3-Flash load attempt |

Last consolidated: {{BUILT}}.
