# Library API

The crate is usable without the CLI:

```rust
use neolint::{analyze, lex, parse};

let (tokens, lexical) = lex(source);
let syntax = parse(&tokens);
let semantic = analyze(&tokens);
```

## Public surface

| Item | Purpose |
| --- | --- |
| `lex(&str) -> (Vec<Token>, Vec<Diagnostic>)` | Tokenize UTF-8 source and return lexical diagnostics. |
| `parse(&[Token]) -> Vec<Diagnostic>` | Validate syntax and recover at bounded boundaries. |
| `analyze(&[Token]) -> Vec<Diagnostic>` | Run conservative semantic checks. |
| `Token`, `TokenKind` | Lexer output model. |
| `Diagnostic`, `DiagnosticKind`, `Severity`, `Span` | Stable finding model. |
| `LintConfig` | Parse/apply disable and severity overrides. |
| `builtins::definitions()` | Process-wide vendored metadata index. |

The crate has no runtime dependencies and performs no network I/O. `lex` retains an `Eof` token; both parser and semantic pass expect that sentinel.

## Guarantees

* Deterministic output for the same token stream.
* Stable diagnostic codes and one-based line/column positions.
* Unknown/ambiguous semantic information is represented as "unknown", not a guessed type.
* Language problems are diagnostics, not Rust `Result` errors.
* Recovery is bounded; malformed input does not cause infinite loops or panics in tested cases.

Rust API docs: <https://docs.rs/neolint> (when published) and local `cargo doc --no-deps`.
