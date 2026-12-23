# Tau35 ITM6 — Linux reconstruction, multitask adaptation and ordinary/recurrent control

[← Repository overview](README.md) · [← ITM5](ITM5.md) · [ITM7 →](ITM7.md)

[Download ITM6–8 verified GGUFs](https://github.com/juniper234/tau35/releases/tag/itm6-8-recovered-archive)

**Change from ITM5:** Move the work to a Linux/V100 environment, reconstruct the evaluation pipeline and use a conventional joint multi-task single-pass route as a strong comparator. Compare recurrence and knowledge distillation against the ordinary route.

**Measured:** Phase-1.1 attained 75.00% on the local 512-case development set. On a subsequent hard-256 panel the ordinary and looped routes each reached 58.98%, up from the preceding 44.53% baseline. The later final report selected RC1:

| Candidate | Local disjoint holdout-384 | Hard-256 | Development retention-512 |
| --- | ---: | ---: | ---: |
| RC1 (ordinary, one pass) | 65.36% | 58.98% | 75.20% |
| All24-KD | 64.58% | 60.16% | 72.27% |
| Looped KD (two passes) | 63.54% | 58.20% | 73.44% |

A distinct-seed RC1 repeat was 61.46% on holdout-384 and 73.63% on the development set, within the project's pre-set five-percentage-point tolerance. Historically, the standalone merged HF export and F16, Q8_0 and Q4_K_M GGUF artifacts were produced; the report records 132/132 exact reload checks for the patched F16 linear tensors and CPU smoke tests of quantized exports. These are historical checks; the original Q4_K_M export is now checksum-verified and publicly downloadable. Other formats have not been recovered for this release.

**Decision and lesson:** Promote the simpler RC1 as the historical local reference. Distillation improved some harder development items, but an improvement there did not carry into the disjoint holdout. The extra recurrence did not earn its compute cost.

## Verification and limitations

See [ARTIFACTS.md](ARTIFACTS.md) for format, provenance, checksums and runtime caveats. Historical measurements are not newly reproduced.
