# strata-models

Mirror of on-device Gemma 4 LiteRT-LM models (`.litertlm`) used by Strata's phone translation.
One GitHub release per model build; each file is split into parts under 2 GiB.

Reassemble: `cat <name>.litertlm.part-* > <name>.litertlm` and check `sha256sum` against `SHA256SUMS` in the release.

`ai-models.json` is the catalog (id, family, backend, SoC list, part URLs + sha256 + sizes).

Licence: Apache-2.0 (Gemma 4) — see `LICENSE` and `NOTICE`. Sources are listed in `NOTICE`.

## Builds

| Release | Backend | SoC (`Build.SOC_MODEL`) | Source |
|---|---|---|---|
| gemma-4-e2b-it-v1 | GPU / CPU | any | litert-community (Google) |
| gemma-4-e4b-it-v1 | GPU / CPU | any | litert-community (Google) |
| gemma-4-e2b-it-npu-sm8850-v1 | NPU | SM8850, SM8950 | mortenfc (text-only, QAIRT 2.52) |
| gemma-4-e2b-it-npu-sm8750-v1 | NPU | SM8750 | mortenfc (text-only, QAIRT 2.52) |
| gemma-4-e2b-it-npu-sm8650-v1 | NPU | SM8650 | mortenfc (text-only, QAIRT 2.52) |
| gemma-4-e4b-it-npu-sm8850-v1 | NPU | SM8850 | mortenfc (text-only, QAIRT 2.50) |
| gemma-4-e4b-it-npu-sm8750-v1 | NPU | SM8750 | mortenfc (text-only) |
| gemma-4-e2b-it-npu-tensor-g5-v1 | NPU | Tensor G5 | litert-community (Google) |
| gemma-4-e2b-it-npu-tensor-g6-v1 | NPU | Tensor G6 | litert-community (Google) |
| gemma-4-e2b-it-npu-s5e9965-v1 | NPU | S5E9965 (Exynos 2600) | mortenfc (text-only) |

NPU at runtime needs: `com.google.ai.edge.litert:litert-npu-runtime-qualcomm` / `-google-tensor` (dispatch libs) and, for Qualcomm,
`com.qualcomm.qti:qnn-runtime:2.52.0` (libQnnHtp, libQnnSystem, libQnnHtpV75/V79/V81 Stub+Skel); pass
`Backend.NPU(nativeLibraryDir = applicationInfo.nativeLibraryDir)`.
