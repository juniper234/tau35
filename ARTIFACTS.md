# Using the model archive

This preview contains research artifacts for all five Tau35 iterations. It preserves the original binary hashes and identifies the expected base and architecture. The compatible Tau35 runtimes are outside this archive. Use these files to inspect and compare saved artifacts.

## Base model

The original base is [Qwen/Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B/tree/2fc06364715b967f1860aea9cf38778875588b17). The revision is pinned in `models/upstream.json` in the archive, along with the checksums of the reference base and tokenizer files. Obtain those files upstream. The upstream Apache 2.0 license is included in the archive.

## Saved formats

- **itm1 and itm3** use the upstream base unchanged. itm3 records an optional MLA profile that uses the itm2-r3 factors.
- **itm2** factors use the Tau35 MLA runtime. They are research tensors, in SafeTensors format.
- **itm4** N1 and H1 are saved LoRA tensors. H1 requires Tau35's global/sliding-window attention and cache layout. The configuration records and profiles describe those assumptions.
- **itm5** H1 and C1 are the frozen step-359 adapter tensors. Their evaluator uses the exact H1 and all-global C1 layouts. They need the matching lab loader and base.

The release carries learned factors and adapters. The upstream base weighs much more and is retrieved separately. Full merged exports, training data, raw benchmark generations and optimizer state are outside this preview.

## Check downloads

Download and extract the model archive from the [preview release](https://github.com/juniper234/tau35/releases/tag/v0.1.0-preview). Run this from the extracted folder with Python 3.10 or newer:

```sh
python scripts/verify_models.py
```

Individual files and their SHA-256 values are listed in `models/manifest.json`. The JSON profiles document the research layouts. Original runtime paths and merged-weight entries in these profiles identify the historical configurations.
