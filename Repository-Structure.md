# Repository structure

```text
src/
  main.rs       CLI pipeline and rendering
  lib.rs        public library surface
  lexer.rs      tokens and spans
  parser.rs     syntax validation and recovery
  semantic.rs   scopes, types, CFG, built-ins, state/event rules
  config.rs     rule disable/severity configuration
  diagnostic.rs Diagnostic, Severity, Kind, Span
  builtins.rs   vendored metadata loader/index
data/           pinned built-in and deprecated-function snapshots
corpus/         project-authored regression fixtures + manifest
tests/          CLI, grammar, corpus, state, vector integration tests
scripts/        metadata extraction, documentation tests, release smoke scripts
docs/           end-user documentation only
.github/        CI, release workflow, PR template
```

## Ownership boundaries

* `src/lexer.rs` owns tokenization and lexical spans.
* `src/parser.rs` owns syntax and bounded recovery.
* `src/semantic.rs` owns all semantic findings and control-flow reasoning.
* `src/config.rs` owns rule filtering/severity overrides.
* `src/main.rs` owns process concerns; it does not implement language rules.
* `data/` and `LICENSES/` retain their own upstream provenance and license notices.

Repository `docs/` is intentionally user-facing. Maintainer internals belong here in the Wiki.
