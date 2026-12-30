# Volta Full NVFP4: DeepSeek-V4.1-Flash-1017 on eight V100-SXM2 32 GB cards with every routed expert at exactly NVIDIA's NVFP4 precision, the most-used on the cards and the rest read from host RAM (PP2 x TP4)

![Volta Full NVFP4, a build for an October model, superseded by V-8](docs/img/banner.png)

> **Superseded.** This build of November 2026 is kept as a record and cannot be run from this repository alone; for eight V100 cards use its replacement, [V100 Megaspeed Honeypot V-8](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4).

Built by **Nick Mermiges, Esq.**, founder of [PLI Labs](https://proprietarylegal.ai/labs.html) · [proprietarylegal.ai](https://proprietarylegal.ai)

**Hugging Face:** [Card and files](https://huggingface.co/ProprietaryLegal/Volta-Full-NVFP4-DeepSeek-V4.1-Flash-8xV100)

Weights: every routed expert is from [nvidia/DeepSeek-V4.1-Flash-1017-NVFP4](https://huggingface.co/nvidia/DeepSeek-V4.1-Flash-1017-NVFP4)
(MIT, revision `480550d3`), NVIDIA's NVFP4 pack of [deepseek-ai/DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)
(MIT), folded back to MXFP4 bit for bit. The attention, dense and shared-expert tensors and the IQ4_NL Engram tables
are the [ISTA-DASLab GSQ-RCO GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1017-GSQ-RCO-GGUF) (MIT),
whose routed-expert records the loader drops before any read; the config, the tokenizer and the DSpark drafter (FP8)
are DeepSeek's. There is no prebuilt package of this build. Make the packs from NVIDIA’s files with the scripts here, or link the preconverted experts with the [Hugging Face helper](https://huggingface.co/ProprietaryLegal/Volta-Full-NVFP4-DeepSeek-V4.1-Flash-8xV100/blob/main/tools/packs_from_experts.py). This repository holds no weights, no packs and no compiled libraries, and it downloads nothing.

The archived engine differs from the deployed one. See [the patch check](RUNNING.md#1-the-engine) before downloading.

This repository is the build's recipe and record: the engine changes as two new files and three patches in
[engine/](engine/), the serving profile and launcher in [engine/configs/](engine/configs/), the pack builder, its
bit-equality check, the single-card gates and the CPU tests in [harness/benchmarks/nvfp4_8r/](harness/benchmarks/nvfp4_8r/),
the measurement scripts in [harness/run/](harness/run/), and every measurement in
[docs/measurements.md](docs/measurements.md). Which experts stay on the cards comes from a decode routing tally
(aggregate counts per layer and expert), which is private and not published.

The engine is PLI Labs' [Volta sPLIt engine](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/tree/volta-split-1017): [1CatAI/1Cat-vLLM](https://github.com/1CatAI/1CatRT), the SM70 fork of
vLLM, with the DeepSeek-V4.1-Flash package of [#1277](https://github.com/1CatAI/1CatRT/pull/1277) and Volta sPLIt's
patch series and production patches. This build adds the routed-expert path only. Its experts run on the `sm70_skinny`
QPN backend of [#742](https://github.com/1CatAI/1CatRT/pull/742) with Dennis Vertzyas'
[v100-skinny](https://github.com/dnv2003/v100-skinny) kernels. Attention, the dense layers, the shared expert, the
Engram tables, the drafter, the two-stage split and the switch set are served as the engine serves them.

## Results

The [release record through November 11, 2026](https://github.com/ProprietaryLegal/Volta-Full-NVFP4-DeepSeek-V4.1-Flash-8xV100/blob/86c575248f5c7f67b53405f7c64efd0c24fc4936/README.md#results) gives the tables, power settings and limits of each test.
See [the measurement notes](docs/measurements.md) for the individual runs.

## The served settings

[serve-nvfp4-pp2.yaml](engine/configs/serve-nvfp4-pp2.yaml), started by [run_serve.sh](engine/configs/run_serve.sh).
vLLM's API server runs with pipeline parallel size 2 and tensor parallel size 4 over the eight cards,
`max-model-len 524288`, `max-num-seqs 1`, `max-num-batched-tokens 8192`, `kv-cache-memory-bytes 268435456`,
`gpu-memory-utilization 0.96`, prefix caching and chunked prefill on, CUDA graphs for 1 to 6 rows in full mode, the GGUF
loader for the non-expert tensors, the IQ4_NL Engram table, DSpark speculative decoding with the FP8 drafter and five
draft tokens, the `deepseek_v41` tool-call parser and the `deepseek_v4` reasoning parser, thinking on by default (a
request can pass `chat_template_kwargs {"thinking": false}` or `reasoning_effort`). The routed experts come from the
loader keys:

```yaml
nvfp4_8r_packs: $LANE/packs
nvfp4_8r_tally: <your tally>.npz
nvfp4_8r_reserve_bytes: {0: 4831838208, 20: 8053063680}
nvfp4_8r_residency: two_tier
nvfp4_8r_prefill_warm: native_staged   # prompt reading stages a host expert's NVFP4 record into the card
```

The loader parses the keys once and requires all of them. The launcher sets the engine's production switch set (listed
in the script) and checks the profile's `max-num-seqs` against `NVFP4_SLOTS` (default 1). The engine can also read
MXFP4 Engram rows from NVIDIA's pack (144-byte rows, 110,595,290,400 bytes); they were built and checked but are not the
default, because the IQ4_NL table decodes 4 to 5 times more rows per second in eager mode.

## Requirements

- Eight Tesla V100-SXM2 32 GB cards on two NVLink boards of four. Tensor parallelism stays inside a board; the pipeline
  hand-off between boards goes over PCIe. On our host four PLX switches each sit on their own x16 Gen3 root port with
  two cards at Gen3 x8 (MEASURED from sysfs).
- Host RAM for the experts that do not fit on the cards, pinned: about 101 GB with our tally (ESTIMATE).
- Volta has FP16 `mma.sync.m8n8k4` only: no FP4 or FP8 tensor cores, no `cp.async`, no `ldmatrix`. Every 4-bit format
  is decoded in software into FP16 operands, so 4-bit experts pay by reading fewer bytes, not by faster math.
  v100-skinny measured a read ceiling of about 879 GB/s on a V100-SXM2 and its QPN kernel at 77 % of it at 1 row
  (UPSTREAM). At the official precision the routed experts take about 269 GiB (ESTIMATE: 384 x 35.4M weights x 40 x
  4.25 / 8 bytes), against 256 GiB of card memory in total before attention weights, KV cache and the drafter.
- The Volta sPLIt engine (1Cat-vLLM #1277 with Volta sPLIt's patch series and production patches through 0059) in its own source tree
  and venv (Python 3.12), with this repository's two new files and three patches applied, and its compiled libraries
  (`v41k.so`, `v41idx.so`, `v41pidx.so`, the sparse prefill library) built from that engine's source.
- NVIDIA's NVFP4 pack or the preconverted experts, the archived GGUF and Engram files, DeepSeek's config, tokenizer and drafter, room for the 299,473,305,600
  bytes of packs, and a decode routing tally of your own.
- For the measurement scripts, a checkout of the Volta sPLIt repository: they call its harness scripts read-only.

## Running it

ISTA-DASLab removed revision `ad1e8991` on December 27, 2026. Its replacement uses a different shard layout. The original four IQ2_XXS files and the IQ4_NL Engram file are still in `gguf/` and `engram/` of the [Volta Max uPLIft package](https://huggingface.co/ProprietaryLegal/Volta-Max-uPLIft-FP4-DeepSeek-V4.1-Flash-1017-hot_iq-8xV100-SXM2-PP2xTP4). Use those files for this recipe. The [V-8 template](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/blob/main/config/template.gguf.xz) contains tensor information and four integer tables. It carries no model weights.

[RUNNING.md](RUNNING.md) gives the steps: the engine, the weights and their check, the tally and the packs, the run
directory, the profile, the start and the boot checks, the stop, and the measurement scripts.
[engine/README.md](engine/README.md) describes every engine file, patch and config the steps use.

## What did not work or is not yet good

- **The memory margin is small.** At the final reserves the highest card memory seen was 32,086 MiB on the first stage
  and 31,356 MiB on the second against a limit of about 32,494 MiB, about 0.4 and 1.1 GiB of margin.
- **The first boots failed** on a host mapping requested on card 0 for every worker, prompt staging buffers kept per
  layer, and one reserve shared by both stages. Each was fixed at its cause.
- **One request at a time.** The profile has one prompt slot; a follow-up reads the whole prompt again when it does not
  repeat the previous sequence to within 124 tokens of its end.
- **Not established**: closeness to the unquantized model, answer quality in use, sampling above temperature 0, and the
  tool-loop test, which this build did not run.

## Related builds

Other PLI Labs builds of DeepSeek-V4.1-Flash-1017 on V100 cards: [Volta Max uPLIft](https://github.com/ProprietaryLegal/Volta-Max-uPLIft-FP4-DeepSeek-V4.1-Flash-1017-NVFP4-8xV100-SXM2-PP2xTP4/tree/7ccbffd782da9239582e56ce165b01593d6fe71e) ·
[Volta 12X AmPLIfy (1017 archive)](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4/blob/main/docs/legacy-1017.md) ·
[Volta sPLIt](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/tree/volta-split-1017). The Volta
architecture and kernel research they stand on: [volta-v100-research](https://github.com/ProprietaryLegal/volta-v100-research).

## Work with PLI Labs

[PLI Labs](https://proprietarylegal.ai/labs.html) is the open research arm of Proprietary Legal Intelligence. PLI builds
AI around an organization's own work product: retrieval over its documents, staged workflows, validation of every output
and attorney review before anything goes out. This stack is how we run that privately, on hardware we own. If you want
private, on-prem LLM serving of your own, from choosing the hardware to the measured stack and the workflows on top, we
consult on exactly that: [proprietarylegal.ai](https://proprietarylegal.ai).

## Licence

Original documentation and code are Apache-2.0 ([LICENSE](LICENSE)); see [NOTICE](NOTICE). Patches against third-party
code keep that code's licence. No model weights, packs, wheels, compiled libraries, routing tallies or prompt corpora are
distributed here.

## Credits

This build stands on other people's work: DeepSeek (the model, its official MXFP4 experts, the DSpark drafter and the
Engram design), NVIDIA (the NVFP4 pack whose experts this build serves, its MXFP4 Engram tables and its accuracy table),
1CatAI and the authors of 1Cat-vLLM's SM70 work (yangzhuxinyzx's [#1277](https://github.com/1CatAI/1CatRT/pull/1277),
Peuqui's [#742](https://github.com/1CatAI/1CatRT/pull/742) backend), Dennis Vertzyas
([v100-skinny](https://github.com/dnv2003/v100-skinny), the QPN kernels and the Volta bandwidth findings), ISTA-DASLab
(the GSQ-RCO GGUF), ggml (the GGUF and IQ formats), the vLLM project, and PLI Labs' Volta sPLIt build with every project
it credits. Every source, with what we took from it, is in [CREDITS.md](CREDITS.md). If you build on this repository,
please credit them as well.
