# Design decisions and limitations

## Decisions in the v1.1.0 stable release

- AST is the default analysis engine.
- Legacy remains available as an independent compatibility engine.
- Compare is a migration/maintenance aid, not a third merged engine.
- A shared lexer feeds the selected parser.
- Preparation is explicit: identity mapping by default for AST, full preprocessing only when requested.
- Source provenance is unit-scoped; prepared spans are resolved through the owning SourceMap.
- Preprocessor diagnostics retain JSON kind syntax for v1 compatibility and use the additive origin field.
- Resource limits are explicit and tested at boundaries.
- Unknown extension APIs and unresolved types/values are not guessed.

## Accepted limitations

- Neolint is not the official LSL compiler or simulator.
- Some simulator extensions are intentionally unknown.
- Semantic inference is conservative and does not attempt full compiler type inference.
- Control-flow and call-graph checks are bounded and intentionally fail closed in unreliable cases.
- Remote/network includes are not loaded.
- No autofix or runtime execution is provided.
- Legacy remains separate; removing it requires a future compatibility decision.

## Performance interpretation

The committed benchmark suite measures both small and synthetic stress workloads on a single Linux x86_64 host. It is not a cross-platform performance guarantee. An IDE-like save-and-lint experiment on a 1,234-line Firestorm script measured median save+CLI-lint cycles of approximately 9.33 ms Legacy, 9.92 ms AST and 10.94 ms Compare on the same host. These are fresh-process measurements, not incremental editor analysis.

See [Performance characteristics](Performance-Characteristics), [AST stabilization evidence](https://github.com/mindwork64/neolint/blob/main/docs/architecture/ast-stabilization.md) and [Language support](LSL-support-and-diagnostics).
