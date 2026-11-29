# Engine selection and Compare

## Selection

The engine is selected through CLI or project configuration:

| Value | CLI | Config |
| --- | --- | --- |
| AST | default or --engine ast | engine = ast |
| Legacy | --engine legacy | engine = legacy |
| Compare | --engine compare | engine = compare |

AST became the default in v1.1.0 and remains the default in the current v1.3.0 release. Legacy remains available for compatibility. Compare is a differential-analysis mode.

## Execution model

AST and Compare use prepared-source analysis. With preprocessing disabled, this means identity preparation, not macro expansion. Full preprocessing is selected independently through --preprocess or --dialect firestorm.

Explicit Legacy with preprocessing disabled keeps the historical direct path. When preprocessing is enabled, all engines consume the prepared input.

## Compare behavior

Compare lexes the prepared input once and runs both engines against the same token stream. It fingerprints semantic findings in the common parity range SEM001–SEM023. Findings are classified by rule and direction; bounded detail samples prevent an unbounded report.

The user-facing diagnostic stream remains the Legacy stream. The comparison report is separate. Compare is not a merged third implementation and does not make AST-only rules appear in Legacy.

## AST-only rules

The following checks belong only to AST:

- SEM024 — variable declared but never read.
- SEM025 — parameter declared but never read.
- SEM026 — user function not reachable from an event handler or global initializer through matched direct calls.

These rules intentionally do not belong to the SEM001–SEM023 differential parity contract.

## Why keep two engines?

The separation preserves historical behavior and provides a reference for regression comparison. It also avoids turning a migration tool into a permanent production dependency. Legacy retirement is a separate decision and is not part of the v1.3.0 release scope.

See [AST semantic analyzer](AST-Semantic-Analyzer), [Legacy semantic analyzer](Semantic-Analyzer) and [Design decisions and limitations](Design-Decisions-and-Limitations).
