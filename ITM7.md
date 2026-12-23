# Tau35 ITM7 — Compact deliberate reasoning

[← Repository overview](README.md) · [← ITM6](ITM6.md) · [ITM8 →](ITM8.md)

[Download ITM6–8 verified GGUFs](https://github.com/juniper234/tau35/releases/tag/itm6-8-recovered-archive)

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

## Verification and limitations

See [ARTIFACTS.md](ARTIFACTS.md) for format, provenance, checksums and runtime caveats. Historical measurements are not newly reproduced.
