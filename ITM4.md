# itm4 · Hybrid attention

| Arm | Attention | Published artifacts |
| --- | --- | --- |
| N0 | All-global | Base reference profile |
| H0 | Global and sliding-window | Base reference profile |
| N1 | All-global | Adapted profile, configuration and LoRA tensors |
| H1 | Global and sliding-window | Adapted profile, configuration and LoRA tensors |

H1 uses global attention in layers 11 and 23, a window of 4,096 tokens and a 256-token prefix. The adapted arms use the [pinned base](ARTIFACTS.md#base-model). H1 also needs the matching Tau35 attention runtime. [Measurements](MEASUREMENTS.md) describe the memory, latency and quality results.

Download the [preview archive](https://github.com/juniper234/tau35/releases/tag/v0.1.0-preview) and open `models/itm4/` for this iteration’s files.
