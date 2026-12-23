# Tau35 ITM9 — Expanded depth and initial pilot

[← Repository overview](README.md) · [← ITM8](ITM8.md) · [Back to the research log](RESEARCH-LOG.md)

[Download the historical ITM9 weights-only prerelease](https://github.com/juniper234/tau35/releases/tag/itm9-pilot-archive).

**Change from ITM8:** Test whether more capacity could address the remaining reasoning limitations. A December 11 handover describes an approximately 958M-parameter candidate with five additional layers and an initial 30M-token pilot. The research roadmap also covered improved context fidelity, reliable benchmarks and ordinary structured tool tasks.

**Observed:** The handover described a completed pilot, not a completed qualification. The final pilot model tensors were subsequently archived and their original whole-file SHA-256 verified. Structural inspection identified 540 F16 tensors totaling 957,560,000 stored scalar parameters across 29 language-model layers and associated components. The accompanying training checkpoint archive is incomplete. Artifact integrity does not establish successful model loading, the matching tokenizer/configuration, a completed training run, or improved conversational behavior.

**Decision and lesson:** ITM9 is an archived research candidate, not a validated successor or a benchmark winner. The recovered pilot F16 artifact is preserved in a separate [weights-only prerelease](https://github.com/juniper234/tau35/releases/tag/itm9-pilot-archive). More depth and more computing do not automatically produce better answers. The final promotion gate remains unmet in the available records.

## Verification and limitations

See [ARTIFACTS.md](ARTIFACTS.md) for format, provenance, checksums and runtime caveats. Historical measurements are not newly reproduced.
