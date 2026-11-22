# itm1 · Recoverable attention

The first iteration explored what the unchanged Qwen3.5-0.8B base could do with a different attention path. The base checkpoint record pins the exact model. This experiment produced no separate weights.

In the 64k profile, peak allocated VRAM fell from 3,493.6 to 1,651.3 MiB. Generation was slower and task results varied. See the [measurement notes](MEASUREMENTS.md).

Download the [preview archive](https://github.com/juniper234/tau35/releases/tag/v0.1.0-preview) and open `models/itm1/` for this iteration’s files.
