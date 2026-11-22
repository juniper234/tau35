<p align="center"><img src="tau35-banner.png" alt="Tau35 research preview by AblitAI Lab. Black and white halftone waves surround the Tau35 wordmark."></p>

<p align="center">
  <a href="https://github.com/juniper234/tau35/releases/tag/v0.1.0-preview">Download the preview</a> ·
  <a href="https://ablitai.com/projects/tau35/">Project page</a> ·
  <a href="#model-archive">Model archive</a> ·
  <a href="MEASUREMENTS.md">Measurements</a>
</p>

## Less GPU memory for local inference

Tau35 is an AblitAI Lab research project built around Qwen3.5-0.8B. It explores how attention layouts and cache reuse affect memory, latency, and answer quality on a consumer GPU.

| Experiment | Measured result | Tradeoff |
| --- | --- | --- |
| **itm4 H1** at 32k | **13.2% less peak allocated VRAM**, 2,218.4 versus 2,555.7 MiB | Slower cold first tokens and weaker history-task accuracy |
| **itm3** at 32k | **4.3–4.9 s** for cached repeats versus **21.4 s** fresh | Reuse depends on an exact matching prefix |
| **itm1** at 64k | **52.7% less peak allocated VRAM**, 1,651.3 versus 3,493.6 MiB | 128-token generation took **4.25–4.41×** as long |

These results apply to their measured configurations on an RTX 2060 Super. [Measurement notes](MEASUREMENTS.md) describe what each benchmark controlled.

## Model archive

| Iteration | Research focus | Preview artifacts |
| --- | --- | --- |
| [**itm1**](ITM1.md) | Recoverable attention | Unchanged upstream weights reference |
| [**itm2**](ITM2.md) | Sliding-window and latent attention | Profiles and learned factors from r1, r2, and r3 |
| [**itm3**](ITM3.md) | Exact-prefix reuse | Native and MLA profiles |
| [**itm4**](ITM4.md) | Adapted native and hybrid attention | N1 and H1 LoRA adapters, configurations and profiles |
| [**itm5**](ITM5.md) | Broader matched training and evaluation | H1 and C1 step-359 research adapters and checkpoint status |

The [release archive](https://github.com/juniper234/tau35/releases/tag/v0.1.0-preview) contains all eight SafeTensors files. The saved factors and adapters use custom Tau35 runtimes. See the [artifact guide](ARTIFACTS.md) for base weights, expected layouts, and integrity checks.

## Development is paused

Available compute is limiting the remaining evaluation and repeat runs. The latest itm5 evaluation checkpoint has **275 of 528 generated responses**. We plan to continue when more compute is available.
