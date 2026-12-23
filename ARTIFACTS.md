# Using the Tau35 model archive

Tau35 is an experimental research series. The original [v0.1.0-preview](https://github.com/juniper234/tau35/releases/tag/v0.1.0-preview) remains unchanged. The [expanded ITM1–5 archive](https://github.com/juniper234/tau35/releases/tag/itm1-5-expanded-archive), ITM6–8 historical GGUFs and [ITM9 pilot](https://github.com/juniper234/tau35/releases/tag/itm9-pilot-archive) are now published. SHA-256 verification establishes file identity, not successful inference, benchmark performance, or production suitability.

| Iteration | Artifact | Availability and requirements |
| --- | --- | --- |
| ITM1 | Unmodified upstream checkpoint reference and recoverable-attention profile | Original preview; obtain pinned upstream weights separately. Tau35 attention runtime required for experiment. |
| ITM2 | Four SafeTensors learned MLA factor sets | Original preview; matching lab MLA runtime and upstream weights required. Not standalone models. |
| ITM3 | Exact-prefix cache profiles (native and optional MLA) | Original preview; unchanged upstream weights or matching ITM2-R3 factors and runtime. |
| ITM4 | H1/N1 adapters and F16 text-model exports | Original preview adapters; [expanded archive](https://github.com/juniper234/tau35/releases/tag/itm1-5-expanded-archive) adds full 752M text-model snapshots, configurations and layout profiles. H1 requires custom hybrid global/sliding-window attention and cache runtime. No new inference test. |
| ITM5 | Frozen step-359 H1/C1 adapters; compact step-128 parent and matched stage-24 ordinary-/half-rate adapters | Original preview plus expanded archive; matching lab loader, base and layout required. Later adapters are not independently qualified standalone models. |
| ITM6 | `tau35-itm6-final-q4_k_m.gguf` | [ITM6–8 archive](https://github.com/juniper234/tau35/releases/tag/itm6-8-recovered-archive), original byte-identical GGUF. |
| ITM7 | `tau35-itm7-final-q4_k_m.gguf` | ITM6–8 archive; original byte-identical GGUF. |
| ITM8-W4 | `tau35-itm8-w4-q4_k_m.gguf` | ITM6–8 archive; final historically exported candidate, original byte-identical GGUF. |
| ITM9 | Recovered final pilot F16 tensors (958M, 1,915,186,944 bytes) | [Experimental weights-only archive](https://github.com/juniper234/tau35/releases/tag/itm9-pilot-archive); SHA-256 matches the original. Matching config/tokenizer and loading/inference not independently verified. Incomplete training checkpoint excluded. |

## ITM6–8 file fingerprints

Each is 541,903,648 bytes (542 MB), GGUF v3, 335 tensors, Q4_K_M, with embedded Qwen3.5 tokenizer metadata. The GGUF context metadata advertises 262,144 tokens; usable context quality and runtime compatibility have not been validated by the recovery.

| File | SHA-256 |
| --- | --- |
| `tau35-itm6-final-q4_k_m.gguf` | `e37defe58cf656808c15a8370029265184941f7576444a33a75dc3e89d8f8ec6` |
| `tau35-itm7-final-q4_k_m.gguf` | `2f459370008d2e8d1e4d21192c0707679a8f9c481c9500dc4c5388061240058d` |
| `tau35-itm8-w4-q4_k_m.gguf` | `cc70417ad6a481febd85b87ee42f4cb605d9221907a384bd20a4f5f6db07975b` |

## Base model and attribution

The original preview pins [Qwen/Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B/tree/2fc06364715b967f1860aea9cf38778875588b17), revision `2fc06364715b967f1860aea9cf38778875588b17`. The original upstream model is referenced rather than redistributed; the expanded archive bundles verified tokenizer and license material. The recovered GGUF headers identify Qwen3.5-0.8B, Apache-2.0 and the Qwen3.5-0.8B-Base repository in embedded provenance. The modified artifacts are historical Tau35 experiments, not unmodified upstream model distributions. Retain upstream licence, required notices and modification attribution for each artifact. Verify applicable lineage and notice requirements before publication.

## Verify downloads

For the original preview, extract and run `python scripts/verify_models.py` using Python 3.10 or newer. Its file checksums are in `models/manifest.json`. For each newer archive, use its per-release `SHA256SUMS.txt` and manifest, e.g. `sha256sum -c SHA256SUMS.txt` on Linux, `shasum -a 256 -c SHA256SUMS.txt` on macOS, or `Get-FileHash -Algorithm SHA256 -LiteralPath <file>` on Windows PowerShell and compare the result. The original preview excludes full merged exports. Training data, optimizer state and raw benchmark generations are not included in the new release packages.

See [RESEARCH-LOG.md](RESEARCH-LOG.md) for observed historical experiment results and limitations. Do not present ITM8's reported 42.94% as a recalculated metric. Model recovery verified bytes, not fresh inference.
