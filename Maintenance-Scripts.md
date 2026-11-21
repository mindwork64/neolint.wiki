# Maintenance scripts

## `scripts/update-lsl-builtins.sh`

Maintainer-only metadata refresh. Fetches the pinned `secondlife/lsl-definitions` generated builtin list and updates `data/lsl-builtins.txt` / `data/lsl-deprecated.txt` using the documented extractor. It is not invoked by normal linting.

## `scripts/extract-lsl-deprecated.py`

Extracts only the canonical LSL `deprecated` property. It intentionally ignores SLua deprecation metadata/replacement hints. Tested by `scripts/test_extract_lsl_deprecated.py`.

## `scripts/release-smoke.sh` / `.ps1`

Native release-binary smoke checks used by the release workflow and locally. They verify help/version, a valid corpus file, an expected SEM020 diagnostic, and JSON fields.

## `scripts/test_documentation.py`

Checks diagnostic-code coverage, README documentation links, release target names, dual-license metadata/files, and versioned documentation consistency. It is part of normal CI.

## Operational rules

Do not run metadata updates or release publication as part of ordinary code changes. Preserve upstream attribution and the separate Linden Research license notice. Keep normal linting offline and deterministic.
