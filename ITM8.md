# Tau35 ITM8 — Balanced domain merge (W4)

[← Repository overview](README.md) · [← ITM7](ITM7.md) · [ITM9 →](ITM9.md)

[Download ITM6–8 verified GGUFs](https://github.com/juniper234/tau35/releases/tag/itm6-8-recovered-archive)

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

## Verification and limitations

See [ARTIFACTS.md](ARTIFACTS.md) for format, provenance, checksums and runtime caveats. Historical measurements are not newly reproduced.
