# Built-in metadata

`src/builtins.rs` parses vendored snapshots once into `LslDefinitions`:

* `data/lsl-builtins.txt` — function/event prototypes and constants.
* `data/lsl-deprecated.txt` — canonical deprecated function names.
* `data/README.md` — provenance, pinned revision, attribution.
* `LICENSES/LINDEN-RESEARCH-MIT.txt` — separate upstream MIT notice.

## Format

`lsl-builtins.txt` lines are either generated prototypes (`return name(type arg, ...)`, `event name(...)`, `const type NAME = value`) or comments. The loader preserves parameter order, return type, event markers, and constant values. Deprecated names are a separate newline list.

## Lookup policy

* Built-in functions drive SEM002/SEM004 arity/type checks.
* Events drive SEM003 and state/event rules.
* Integer constants participate in type inference and constant condition evaluation.
* Deprecated functions drive SEM013; SLua-only metadata is not imported.
* God-only built-ins are excluded from SEM021 namespace collisions.

## Update procedure

Metadata is updated only by a maintainer action through `scripts/update-lsl-builtins.sh`; normal analysis never downloads data. Each refresh must preserve the pinned upstream revision and license attribution. `scripts/test_extract_lsl_deprecated.py` validates deprecation extraction.

See repository `data/README.md` and the separate upstream notice. The project's MIT OR Apache-2.0 license does not relicense vendored Linden Research data.
