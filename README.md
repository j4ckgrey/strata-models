# strata-models

Mirror of on-device Gemma 4 LiteRT-LM models (`.litertlm`) used by Strata's phone translation.
One GitHub release per model build; each file is split into parts under 2 GiB.

Reassemble: `cat <name>.litertlm.part-* > <name>.litertlm` and check `sha256sum` against `SHA256SUMS` in the release.

`ai-models.json` is the catalog (id, family, backend, SoC list, part URLs + sha256 + sizes).

Licence: Apache-2.0 (Gemma 4) — see `LICENSE` and `NOTICE`. Sources are listed in `NOTICE`.
