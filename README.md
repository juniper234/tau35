<p align="center">
  <img src="tau35-hero.svg" alt="Tau35, AblitAI Lab research archive. Nine iterations, 542 MB final Q4_K_M model, 42.94% historical reported four-suite macro. Conceptual 35 kDa tau-fragment motif." width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/juniper234/tau35/releases/tag/itm6-8-recovered-archive"><img alt="Download ITM8-W4" src="https://img.shields.io/badge/Download-ITM8--W4-527fcd?style=for-the-badge"/></a>
  <a href="https://github.com/juniper234/tau35/releases"><img alt="All releases" src="https://img.shields.io/badge/Archives-All_releases-151b2a?style=for-the-badge"/></a>
  <a href="RESEARCH-LOG.md"><img alt="Nine iteration research log" src="https://img.shields.io/badge/Research-ITM1--9-151b2a?style=for-the-badge"/></a>
</p>

<p align="center">
  <a href="#download-the-models">Downloads</a> ·
  <a href="#research-progression">Research progression</a> ·
  <a href="#what-the-results-show">Results</a> ·
  <a href="ARTIFACTS.md">Artifact guide</a> ·
  <a href="MEASUREMENTS.md">Methodology</a>
</p>

# Tau35

**An independent research series exploring what a small language model can achieve on limited local compute.**

Tau35 began with a practical question: can a small local model retain useful context while consuming less GPU memory? Across nine iterations, that question expanded into attention mechanisms, persistent inference state, learned adaptation, compact reasoning, evaluation discipline and model capacity. The underlying research began from Qwen3.5-0.8B.

The name references the 35 kDa C-terminal fragment of human tau protein (residues 187–441 of 2N4R tau), not the Greek letter. The visual identity uses a conceptual molecular-fragment motif, not an experimentally determined protein structure.

The project preserves successful **and unsuccessful** experiments. ITM8-W4 is the final historical exported candidate; ITM9 is a larger experimental pilot, not a proven successor. These are research artifacts, not a production assistant or a claim of state-of-the-art performance.

## Download the models

<table>
<tr><td width="33%"><strong>ITM6</strong><br/>Multitask adaptation<br/><code>Q4_K_M · 542 MB</code><br/><br/><a href="https://github.com/juniper234/tau35/releases/download/itm6-8-recovered-archive/tau35-itm6-final-q4_k_m.gguf">Download GGUF ↓</a></td><td width="33%"><strong>ITM7</strong><br/>Compact deliberate reasoning<br/><code>Q4_K_M · 542 MB</code><br/><br/><a href="https://github.com/juniper234/tau35/releases/download/itm6-8-recovered-archive/tau35-itm7-final-q4_k_m.gguf">Download GGUF ↓</a></td><td width="33%"><strong>ITM8-W4</strong> · Final candidate<br/>Balanced domain merge<br/><code>Q4_K_M · 542 MB</code><br/><br/><a href="https://github.com/juniper234/tau35/releases/download/itm6-8-recovered-archive/tau35-itm8-w4-q4_k_m.gguf">Download GGUF ↓</a></td></tr>
</table>

Each GGUF above is 541,903,648 bytes, recovered bit-for-bit and independently checked against its original SHA-256. GitHub's asset digests match the original files. See the [ITM6–8 release notes and checksums](https://github.com/juniper234/tau35/releases/tag/itm6-8-recovered-archive).

| Archive | Contents | Status |
| --- | --- | --- |
| [Original ITM1–5 preview](https://github.com/juniper234/tau35/releases/tag/v0.1.0-preview) | Runtime profiles, learned factors, and historical adapters | Published |
| ITM1–5 expanded archive | Two full ITM4 F16 text snapshots and three later ITM5 adapters | Recovered; public upload pending |
| [ITM6–8 historical GGUFs](https://github.com/juniper234/tau35/releases/tag/itm6-8-recovered-archive) | Three exact Q4_K_M exports | Published; hash-verified |
| ITM9 experimental pilot | 958M F16 final pilot tensors | Recovered; public upload pending. Configuration/tokenizer unverified. |

The early artifacts are not nine standalone models. Several iterations modify runtime behavior or contain adapter/factor tensors that require the matching base, layout and loader. Read the [artifact guide](ARTIFACTS.md) first. No training data, incomplete checkpoint, or private backup is included.

### Verify a downloaded file

Download `SHA256SUMS.txt` from the same release, then run:

```bash
sha256sum -c SHA256SUMS.txt
```

On Windows, use `Get-FileHash -Algorithm SHA256 -LiteralPath <file>` and compare its SHA-256 with the release manifest. These checks verify byte identity, not model quality. The GGUF headers contain tokenizer metadata and an advertised 262,144-token context; effective context and runtime compatibility have not been independently qualified after recovery.

## Research progression

<img src="iteration-map.svg" alt="Nine iterations across runtime efficiency, learned adaptation, and quality and scale" width="100%"/>

| Iteration | Unique development addition | Evidence and lesson |
| --- | --- | --- |
| [ITM1](ITM1.md) | Recoverable attention history | 52.7% lower peak allocated VRAM at 64K; serious latency cost. |
| [ITM2](ITM2.md) | Compressed latent attention | Near-native optimized timing; fresh-panel quality fell. |
| [ITM3](ITM3.md) | Exact persistent prefix reuse | 4.3–4.9s cached repeat vs 21.4s fresh at 32K; cache hit is a separate workload. |
| [ITM4](ITM4.md) | Trainable hybrid attention | 13.2% lower peak allocated VRAM at 32K; more history failures than adapted native. |
| [ITM5](ITM5.md) | Controlled matched adapter training | Matched exposure and retention tests; completion was not promotion. |
| [ITM6](ITM6.md) | Joint multitask single-pass control | RC1 reached 65.36% on local disjoint holdout; two-pass recurrence did not earn its extra cost. |
| [ITM7](ITM7.md) | Compact deliberate reasoning | Local holdout improved to 66.41%; multi-step math remained weak. |
| [ITM8-W4](ITM8.md) | Balanced domain merge | Domain gains and regressions coexist; final historical candidate. |
| [ITM9](ITM9.md) | Expanded depth / 30M-token pilot | Approximately 958M stored parameters; research-only pilot, no quality promotion. |

[Explore the full research log →](RESEARCH-LOG.md)

## What the results show

### Efficiency was not free

| Experiment | Historical observed result | What changed |
| --- | --- | --- |
| ITM1, 64K | **52.7%** lower peak allocated VRAM: 1,651.3 vs 3,493.6 MiB | 128-token generation took 4.25–4.41× as long |
| ITM3, 32K | **4.3–4.9 s** cached repeat vs 21.4 s fresh | Requires an exact reusable prefix; misses may be slower |
| ITM4-H1, 32K | **13.2%** lower peak allocated VRAM: 2,218.4 vs 2,555.7 MiB | Slower cold latency and weaker history-task accuracy |

Those early runtime measurements were made on an RTX 2060 Super. Review [the original measurement notes](MEASUREMENTS.md) to understand memory and timing definitions before comparing them to other hardware or engines.

### More targeted training did not improve everything

<img src="w4-scorecard.svg" alt="Historical ITM7 to ITM8-W4 scorecard: GSM8K unchanged; MATH improved 1.50 points; ARC-Challenge declined 2.25 points; MMLU-Pro improved 4.67 points" width="100%"/>

| Suite | ITM7 | ITM8-W4 | Change |
| --- | ---: | ---: | ---: |
| GSM8K | 40.50% | 40.50% | +0.00 pp |
| MATH | 21.00% | 22.50% | +1.50 pp |
| ARC-Challenge | 73.50% | 71.25% | −2.25 pp |
| MMLU-Pro | 34.00% | 38.67% | +4.67 pp |
| Four-suite macro (reported) | 42.25% | **42.94%** | +0.69 pp reported |
| Five-suite macro incl. local holdout (reported) | 47.08% | 47.87% | +0.79 pp reported |

> **Interpretation:** These are historical project-internal sampled benchmark panels, not official full standardized results or independent reproductions. The arithmetic mean of W4's listed four suite scores is 43.23%, but the original report records 42.94%; we retain the lower historical reported value and flag the discrepancy instead of implying it has been resolved. The five-suite measure includes a project-local holdout and is not a conventional public leaderboard score.

### The main lesson

Quality must be evaluated with compute, memory, runtime compatibility, artifact integrity and repeatability together. Lower memory can be offset by latency; deeper models can regress on conversation or retention; a promising score on one seed can fail to reproduce. The goal is an auditable record of the experiments, not a claim that every subsequent iteration improved.

## Repository guide

| Entry | Purpose |
| --- | --- |
| [Research log](RESEARCH-LOG.md) | Chronological experiments, measurements, decisions and limitations |
| [Artifact guide](ARTIFACTS.md) | What each release includes, required runtime and verification |
| [Measurements](MEASUREMENTS.md) | Original methodology and RTX 2060 Super results |
| [Releases](https://github.com/juniper234/tau35/releases) | Original published research artifacts and verified checkpoints |
| [ITM1](ITM1.md) · [ITM2](ITM2.md) · [ITM3](ITM3.md) · [ITM4](ITM4.md) · [ITM5](ITM5.md) · [ITM6](ITM6.md) · [ITM7](ITM7.md) · [ITM8](ITM8.md) · [ITM9](ITM9.md) | Individual development records |

## Attribution and research scope

Tau35 is an independent project by Jun Kai Ong / AblitAI Lab. It is based on Qwen3.5-0.8B, with additional experimental adaptations. See the upstream Apache-2.0 license and per-release attribution. The unmodified upstream weights are obtained from their original source, and modified research artifacts are distinguished from the base model. All claims here describe the recorded experiments, and later recovery restored exact files rather than re-running evaluation.

<p align="center"><sub>ABLITAI LAB &nbsp; / &nbsp; SMALL MODEL RESEARCH &nbsp; / &nbsp; SINGAPORE</sub></p>
