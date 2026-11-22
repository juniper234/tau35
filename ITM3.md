# itm3 · Exact-prefix caching

This iteration reuses the [pinned base](ARTIFACTS.md#base-model) and experiments with caching unchanged prompt prefixes. Compare the native profile and the MLA profile. The MLA variant uses the [itm2 r3 factors](ITM2.md).

The cached 32k repetitions reached their first token in 4.3–4.9 seconds compared with 21.4 seconds fresh. A matching prompt prefix was required.

Download the [preview archive](https://github.com/juniper234/tau35/releases/tag/v0.1.0-preview) and open `models/itm3/` for this iteration’s files.
