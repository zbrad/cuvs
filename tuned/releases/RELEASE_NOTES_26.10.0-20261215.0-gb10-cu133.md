# cuVS 26.12.00 — NVIDIA GB10 (DGX Spark, Blackwell, SM 12.1) (CUDA 13.3) — v26.10.0-20261215.0-gb10-cu133

**Package**: `libcuvs-26.10.0-20261215.0-gb10-cu133.tar.gz` · aarch64 · SM_121a · built and tested at `2f487a058` · paired with RAFT release `v26.12.0-20261215.0-gb10-cu133`

## This release

The same cuVS code as `v0.20261015.0-gb10-cu133` (upstream main as of 2026-10-09, whose VERSION is 26.12.00), rebuilt against
the new zbrad/raft release `v26.12.0-20261215.0-gb10-cu133`.

- **Per-toolkit library names.** The package ships `libcuvs-gb10-cu133.so`, `libcuvs_c-gb10-cu133.so`, `libraft-gb10-cu133.so`,
  `librmm-cu133.so`, `librapids_logger-cu133.so` and `libkvikio-cu133.so`; the previous cu133 release shipped the rapids chain as
  `librmm-tuned.so`, `librapids_logger-tuned.so`, `libkvikio-tuned.so` and `libcuvs_c-tuned.so`. Consumers built against
  `v0.20261015.0-gb10-cu133` must be rebuilt against this release.
- **Tag format**: `v<upstream>-<YYYYMMDD>.<seq>-<variant>-<cuda>`. The tag names 26.10.0, the newest upstream release this
  snapshot follows: upstream's `v26.12.00` release tag is not merged into this build yet.
- Built with the toolkit's build venv (Python 3.14, CMake 4.4.4, Ninja); the host's CMake is 3.30, and consumers of this
  package need **CMake 4.0 or newer** too.

**Supersedes** `v0.20261015.0-gb10-cu133`, which stays published for consumers that pin its URL.

## Tested

- Full suite (`tuned/full_test.sh`, 2026-12-15, 03:12Z–03:48Z): **37/37 gtest binaries passed** (log attached). The known-flaky
  `KmeansFitBatchedTests/KmeansFitBatchedTestF.Result/4` (NVIDIA/cuvs#2657) is excluded from the gate and passed this run.
- Smoke-tested as packaged: the tarball was extracted and three binaries run against it (`UTIL_TEST` 23, `NEIGHBORS_ANN_BRUTE_FORCE_TEST` 78,
  `PREPROCESSING_TEST` 226, none skipped); `libcuvs`, `libkvikio`, `librmm` and `librapids_logger` resolve to files inside the
  package, and a consumer configures against the package alone (log attached). Not the full suite.

**Not in this release:** Python wheels (cuVS has none here).
