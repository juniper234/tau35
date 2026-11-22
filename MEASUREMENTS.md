# Measured memory, latency and quality

Tau35's archived comparisons used the original Qwen3.5-0.8B text backbone on a local RTX 2060 Super. The units below are peak allocated GPU memory within each reported experiment. The figures describe each specific configuration.

## itm4 hybrid at 32k

- Peak allocated VRAM was **2,218.4 MiB** for H1 and **2,555.7 MiB** for the native comparator, a **13.2%** reduction.
- H1 had slower cold first tokens at 8k and 32k. Measured append and cross-session reuse improved in some 32k scenarios. The runtime bridge missed its latency criterion, which limits attribution.
- In the amended 128-task pilot, H1 scored **69/128**, the adapted native N1 scored **93/128**, and the unchanged native comparator scored **44/128**. H1 lost 11 of the original native model's 24 history successes, including all native multihop successes.
- Both saved trained profiles passed local chat, fresh-process restart and same-model delivery checks.

## itm3 exact-prefix reuse

In the saved 32k test, exact repeats from a cached prefix completed in roughly **4.3–4.9 seconds**, versus **21.4 seconds** for a fresh run. Cold checkpoint creation and unrelated requests incur more work. The cache uses the exact prefix identity.

## itm1 recoverable attention

At 64k, moving full KV history to CPU and bounding the GPU working set lowered allocation from **3,493.6 MiB** to **1,651.3 MiB**. Inference for 128 output tokens took **248.0–257.2 seconds**, versus **58.3 seconds** native. The measured configurations each scored **23/44** on the controlled quality suite.

## itm5 research checkpoints

The H1 and C1 step-359 training checkpoints are preserved. The H1 step-359 evaluation is paused midway through generation, with **275 of 528 verified responses**. Final grading, comparison and repeat results are pending.
