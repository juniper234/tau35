# Tau35 research log — ITM1 to ITM9

This document summarizes the project's research sequence through December 2026. It is a retrospective of the documented evaluations, not a new model release or a claim of independently reproduced performance. The original ITM1–5 preview, [expanded ITM1–5 archive](https://github.com/juniper234/tau35/releases/tag/itm1-5-expanded-archive), recovered ITM6–8 Q4_K_M exports and [ITM9 pilot archive](https://github.com/juniper234/tau35/releases/tag/itm9-pilot-archive) are publicly downloadable. The existing ITM1–5 preview files and measurement definitions remain unchanged.

## Scope and method

The research began with attention/cache efficiency and moved gradually toward quality and training experiments. The earlier runtime experiments used an RTX 2060 Super. Later model experiments ran on a local V100 workstation. For each experiment, distinguish runtime memory and latency, generated-answer quality, learned adaptation, artifact integrity and promotion decisions. Local development and holdout scores are not interchangeable with standardized benchmark leaderboard scores.

## ITM1 — Recoverable attention history

**Change from stock:** Preserve full attention history outside GPU memory and keep a bounded active cache on-device, without modifying the upstream weights.

**Measured:** At 64K context, peak allocated GPU memory fell from 3,493.6 to 1,651.3 MiB (52.7%). Generation of 128 tokens took 4.25–4.41× the native time. The selected quality and parity checks did not show a corresponding loss of correctness in the tested configurations.

**Decision and lesson:** The memory result was useful, but the movement of history between CPU and GPU made this an unattractive general-purpose default. Device memory, wall time and correctness need to be judged together.

[Original ITM1 notes](ITM1.md) · [Measurement definitions](MEASUREMENTS.md)

## ITM2 — Sliding-window and latent attention

**Change from ITM1:** Replace expensive movement of history with a GPU-resident compressed representation or a recent-token window.

**Measured:** Narrow windows lost older details. In the final r3 comparison, the optimized graph path ran within about 2% of native timing, but achieved 18/28 on the fresh panel versus native's 21/28. The regression panel recorded 65/104 versus 66/104.

**Decision and lesson:** The experimental compression did not justify replacing native attention. A valid conversion or fast kernel does not prove that the retained representation preserves downstream quality.

[Original ITM2 notes](ITM2.md)

## ITM3 — Exact persistent prefix reuse

**Change from ITM2:** Instead of approximating history, persist exact reusable state for a matching prefix and skip computation already performed.

**Measured:** At 32K context, cached repeats were 4.3–4.9 s compared with 21.4 s fresh. The archived record reports the required warm-reuse timing checks passed, with multi-turn and restart checks. Fresh or unrelated prompts could incur extra checkpointing cost.

**Decision and lesson:** Prefix reuse is a useful serving optimization, not a new trained language model. A cache hit and miss are distinct workloads, and benchmarks must identify which one is being timed.

[Original ITM3 notes](ITM3.md)

## ITM4 — Trainable hybrid attention

**Change from ITM3:** Test whether learned adaptation can recover quality lost when replacing some global attention with local sliding-window attention.

**Measured:** In the historical 128-case comparison, trained hybrid scored 69/128 versus original native 44/128 and adapted native 93/128. At 32K, hybrid memory was 2,218.4 MiB versus native 2,555.7 MiB (13.2% lower). Cold latency worsened; eleven previously successful native history cases were lost.

**Decision and lesson:** No default promotion. Comparing a trained variant only to unadapted stock would overstate its advantage. The equally adapted native comparison is essential.

**Recovered artifacts:** Both historical H1 and N1 F16 text-model exports were recovered and independently hash-checked against their original profiles: 1,504,822,456 bytes each, with 320 tensors and 752,393,024 stored scalar values. The H1 model relies on the custom hybrid attention/cache layout. No new inference qualification was performed.

[Original ITM4 notes](ITM4.md)

## ITM5 — Matched adaptation and retention

**Change from ITM4:** Move toward controlled training comparisons with an identified parent model, matched exposure and separate retention and rule-change tests.

**Measured:** A December 4 development record attests completion of two matched 24-update arms using 96 unique examples and 139,008 consumed tokens per arm. Model/scorer identity bookkeeping was checked. That record did not establish a winning quality result or successor promotion.

**Decision and lesson:** Completed training alone is not a completed experiment. Retaining a stable reference, validating evaluation identity and distinguishing failed infrastructure from incorrect answers are all necessary before promoting a checkpoint.

**Recovered artifacts:** The existing ITM5 preview preserves the broad step-359 H1 and C1 adapters. An accepted compact step-128 parent adapter and both matched stage-24 H1 successor adapters were independently verified against recorded SHA-256 values. These are adapter-only artifacts, not promoted merged models; no optimizer state or training data is being released.

[Original ITM5 notes](ITM5.md)

## ITM6 — Linux reconstruction, multitask adaptation and ordinary/recurrent control

**Change from ITM5:** Move the work to a Linux/V100 environment, reconstruct the evaluation pipeline and use a conventional joint multi-task single-pass route as a strong comparator. Compare recurrence and knowledge distillation against the ordinary route.

**Measured:** Phase-1.1 attained 75.00% on the local 512-case development set. On a subsequent hard-256 panel the ordinary and looped routes each reached 58.98%, up from the preceding 44.53% baseline. The later final report selected RC1:

| Candidate | Local disjoint holdout-384 | Hard-256 | Development retention-512 |
| --- | ---: | ---: | ---: |
| RC1 (ordinary, one pass) | 65.36% | 58.98% | 75.20% |
| All24-KD | 64.58% | 60.16% | 72.27% |
| Looped KD (two passes) | 63.54% | 58.20% | 73.44% |

A distinct-seed RC1 repeat was 61.46% on holdout-384 and 73.63% on the development set, within the project's pre-set five-percentage-point tolerance. Historically, the standalone merged HF export and F16, Q8_0 and Q4_K_M GGUF artifacts were produced; the report records 132/132 exact reload checks for the patched F16 linear tensors and CPU smoke tests of quantized exports. These are historical checks; the original Q4_K_M export is now checksum-verified and publicly downloadable. Other formats have not been recovered for this release.

**Decision and lesson:** Promote the simpler RC1 as the historical local reference. Distillation improved some harder development items, but an improvement there did not carry into the disjoint holdout. The extra recurrence did not earn its compute cost.

## ITM7 — Compact deliberate reasoning

**Change from ITM6:** Address overly compressed answers that rushed multi-step arithmetic or failed to verify multiple-choice mappings. Test targeted compact reasoning data and combine complementary adapters using a 50/50 model merge.

**Measured:** The final local report compared the model on original and fresh panels (1,300 public-benchmark items sampled across four suites and a 384-item disjoint project-local holdout). In the documented protocol, final ITM7 scored 47.08% on the five-suite macro and 66.41% locally. GSM8K remained below stock (162/400 vs 184/400). This deficit concentrated in multi-step problems rather than answer formatting alone.

| Suite | ITM7 | Stock Qwen3.5-0.8B |
| --- | ---: | ---: |
| GSM8K (400) | 40.50% | 46.00% |
| MATH-500 subset (200) | 21.00% | 17.00% |
| ARC-Challenge (400) | 73.50% | 61.75% |
| MMLU-Pro STEM subset (300) | 34.00% | 16.67% |
| Project-local holdout (384) | 66.41% | 17.71% |
| Four-suite macro (excluding local holdout) | 42.25% | 35.36% |
| Five-suite macro (including local holdout) | 47.08% | 31.83% |

The report documents greedy decoding, thinking disabled and a fixed evaluation configuration. These are sampled panels, not official full benchmark results, and the local holdout is not a public benchmark. The historical export included standalone HF and GGUF variants.

**Decision and lesson:** ITM7 became a stable local comparison point. Concision can be useful but aggressive output shortening can undermine longer reasoning. Stock remains an important comparator.

## ITM8 — Balanced domain merge (W4)

**Change from ITM7:** Compare model merges and short follow-on training runs to recover some harder domain performance without discarding ITM7's retention and reliability.

**Measured:** The recorded ITM8-W4 scorecard showed small gains and clear regressions rather than a universal improvement:

| Suite | ITM7 | ITM8-W4 | Change (percentage points) |
| --- | ---: | ---: | ---: |
| GSM8K | 40.50% | 40.50% | 0.00 |
| MATH | 21.00% | 22.50% | +1.50 |
| ARC-Challenge | 73.50% | 71.25% | −2.25 |
| MMLU-Pro | 34.00% | 38.67% | +4.67 |
| Four-suite macro (reported; see reconciliation note) | 42.25% | 42.94% | +0.69 reported |
| Five-suite macro (including local holdout) | 47.08% | 47.87% | +0.79 |

**Aggregation caveat:** We conservatively retain the lower reported W4 four-suite macro of 42.94%. The arithmetic mean of the four listed rounded suite scores is 43.23%; the discrepancy remains unexplained in the available records. Treat 42.94% as a historical reported value, not a verified recalculation. The five-suite macro is also a reported internal value, not an independent benchmark.

The historical W4 export was about 752M parameters; a Q4_K_M file was approximately 542 MB. Its F16 reload checks were exact on 132 linear tensors. That does not establish F16-to-Q4 quality parity, browser inference performance or conversational reliability. A promising candidate result failed to reproduce on another seed.

**Decision and lesson:** Keep W4 as the final historically exported candidate, not as a universal model upgrade. The gains were modest and domain-dependent. A stable baseline and repeated evaluation are more informative than additional indiscriminate training. The exact historical ITM8-W4 Q4_K_M export was recovered from the December 13 portfolio handover archive, along with the ITM6 and ITM7 exports. This is preservation of the original checkpoints, not a retraining run or a fresh benchmark.

## ITM9 — Expanded depth and initial pilot

**Change from ITM8:** Test whether more capacity could address the remaining reasoning limitations. A December 11 handover describes an approximately 958M-parameter candidate with five additional layers and an initial 30M-token pilot. The research roadmap also covered improved context fidelity, reliable benchmarks and ordinary structured tool tasks.

**Observed:** The handover described a completed pilot, not a completed qualification. The final pilot model tensors were subsequently archived and their original whole-file SHA-256 verified. Structural inspection identified 540 F16 tensors totaling 957,560,000 stored scalar parameters across 29 language-model layers and associated components. The accompanying training checkpoint archive is incomplete. Artifact integrity does not establish successful model loading, the matching tokenizer/configuration, a completed training run, or improved conversational behavior.

**Decision and lesson:** ITM9 is an archived research candidate, not a validated successor or a benchmark winner. The recovered pilot F16 artifact is preserved in a separate [weights-only prerelease](https://github.com/juniper234/tau35/releases/tag/itm9-pilot-archive). More depth and more computing do not automatically produce better answers. The final promotion gate remains unmet in the available records.

## Closing observations

The work did not yield a universal replacement for stock Qwen3.5-0.8B. It did yield concrete measurements, useful exact-prefix reuse experiments, controlled positive and negative results, and a clearer understanding of what small-model adaptations cost in quality, stability and compute.

The next research project should establish a fresh baseline, define one target capability and explicit retention gates, fix the evaluation protocol, repeat key experiments on another seed, and preserve independently verifiable checkpoints before increasing scope.

The public ITM1–5 documentation and preview are preserved as-is. Results for ITM6–9 are historical internal evaluations summarized for review and discussion; the underlying datasets and private backup locations are not included. The three historical ITM6–8 GGUF exports are recovered byte-for-byte and documented in the ITM6–8 archive. Each has 541,903,648 bytes; the SHA-256 values match the original recorded release fingerprints. The complete ITM9 pilot final weights are published in a separate [weights-only prerelease](https://github.com/juniper234/tau35/releases/tag/itm9-pilot-archive). The incomplete training checkpoint is not included. No inference or benchmark rerun was performed for this recovery.

