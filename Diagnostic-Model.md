# Diagnostic model

`src/diagnostic.rs` defines the stable output contract.

```rust
pub struct Diagnostic {
    pub code: &'static str,
    pub severity: Severity,
    pub kind: DiagnosticKind,
    pub message: String,
    pub span: Span,
}
```

* `code` — stable family/code (`LEX000`, `PAR007`, `SEM004`).
* `severity` — `error`, `warning`, or `info`; configuration may override it.
* `kind` — `lexical`, `syntax`, `semantic`, or `lint`.
* `message` — human-readable explanation.
* `span` — zero-based UTF-8 byte offsets plus one-based start/end lines and columns.

`Diagnostic::lexical` constructs an error-level lexical finding. Human output is `file:line:column: severity[code]: message`; JSON serializes `file`, `code`, `severity`, `kind`, `message`, `line`, `column`, `end_line`, `end_column`, `start`, `end`.

## Ordering and configuration

Diagnostics are emitted in deterministic pass/source order. `LintConfig::apply` removes disabled codes and then applies severity overrides in place. The CLI decides exit code 1 only from remaining `Severity::Error` findings; warnings and info are non-failing by default.

## Source ranges

`Span` documents the intended positions. `start`/`end` are byte offsets, not character indexes or display columns. One-based columns are suitable for human/JSON display. EOF diagnostics point at the EOF sentinel.
