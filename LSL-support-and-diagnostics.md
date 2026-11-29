# LSL support and diagnostics

This page is the Wiki entry point to the current language-support contract. The canonical supported-syntax matrix and known exclusions live in the repository documentation and are maintained alongside regression tests. The complete diagnostic catalog is synchronized in this Wiki and the [public Pages catalogue](https://mindwork64.github.io/neolint/diagnostics/).

- [Language support guide](https://github.com/mindwork64/neolint/blob/main/docs/language-support.md)
- [Full diagnostic catalog](https://github.com/mindwork64/neolint/blob/main/docs/diagnostics.md)
- [Firestorm preprocessing profile](https://github.com/mindwork64/neolint/blob/main/docs/firestorm-preprocessor.md)
- [CLI and JSON contract](https://github.com/mindwork64/neolint/blob/main/docs/cli-reference.md)

## Engine coverage

AST is the default and uses a typed syntax tree. Legacy remains available as a compatibility path. Compare reports differences for common SEM001–SEM023 semantic rules. AST-only rules SEM024–SEM026 are not part of Legacy parity.

## Dialect behavior

Standard LSL preprocessing is available through --preprocess. The Firestorm profile is selected with --dialect firestorm and enables full preprocessing. Optional switch and lazy-list syntax gates are distinct settings; a dialect choice alone does not automatically enable every gate.

A clean lint result is not proof of official compiler acceptance or simulator runtime behavior.
