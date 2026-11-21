# Lexer

`src/lexer.rs` is a single-pass scanner over UTF-8 source. It emits a token stream ending in `Eof` and zero or more `LEX` diagnostics.

## Token model

`Token { kind, lexeme, span }`:

* `kind` — keyword, identifier, literal, punctuation/operator, or `Eof`.
* `lexeme` — exact source slice; string tokens retain quotes and escapes.
* `span` — zero-based UTF-8 byte offsets plus one-based start/end line/column.

Keyword recognition uses a static keyword table. Numeric scanning supports decimal integers, hexadecimal `0x`/`0X`, floats, and exponents. Hex values are converted later with 32-bit two's-complement semantics.

## Comments and errors

* `//` line comments and `/* ... */` block comments are skipped.
* `LEX000` — unsupported character outside strings/comments (identifiers are ASCII-only).
* `LEX001` — unterminated string; the opening literal span is used.
* `LEX002` — unterminated block comment.

Recovery retains tokens before an error and continues scanning. Malformed numeric forms may become separate tokens; semantic analysis then treats them conservatively.

## Boundaries

Unicode is accepted in comments and string content, not identifiers. The lexer is not a full preprocessor and does not normalize escapes into runtime values.
