# Architecture and design decisions

## Pipeline

The CLI reads explicit files, stdin or recursively discovered .lsl files. Each source is passed through:

1. Source-aware lexer.
2. Syntax parser.
3. Conservative semantic analysis.
4. Rule configuration (disable/severity overrides).
5. Human or JSON diagnostic output.

The core is also exposed as a Rust library.

## Lexer

* Preserves UTF-8 byte offsets and one-based line/column positions.
* Handles CRLF as one logical newline.
* Supports LSL identifiers, keywords, decimal and hexadecimal numeric literals, string literals, operators, comments, list and vector/rotation delimiters.
* Identifiers are currently ASCII-only; Unicode in comments and strings is accepted.
* Malformed lexical input returns diagnostics rather than panicking.

## Parser

* Validates globals, user-defined functions, states, event handlers, statements and expressions.
* Enforces verified LSL grammar constraints and stable PAR diagnostic IDs.
* Syntax-only: it does not currently produce a complete AST.
* Semantic analysis must not assume that a complete AST exists.
* The grammar matrix is maintained in the [grammar document](https://github.com/mindwork64/neolint/blob/main/docs/lsl-grammar.md). Context-specific vector/rotation and state-change decisions have dedicated documentation.

## Semantic analysis

Semantic analysis is based on tokens, lexical scopes, expression type inference and a token-derived control-flow graph. It intentionally avoids speculative conclusions.

Key principles:

* Unknown extension functions/events must not be mistaken for syntax errors.
* Unknown expressions stay unknown; they are not assigned guessed types.
* SEM012 is a warning because scripting environments can expose additional names.
* SEM011 skips unsupported/malformed CFG forms when it cannot safely reason about them.
* Diagnostics distinguish lexical, syntax, semantic and lint kinds.

## Built-in metadata

Canonical LSL data comes from secondlife/lsl-definitions, pinned at:

```text
eb8354a3984ea31123ea3f69259ed99b9edb3f05
```

Checked-in snapshots:

* data/lsl-builtins.txt
* data/lsl-deprecated.txt

The upstream SLua definitions are not part of the LSL symbol table. Deprecated metadata uses the canonical LSL deprecated field; SLua-only hints are excluded. Normal lint runs do not access the network.

Refresh is an explicit maintainer action:

```sh
bash scripts/update-lsl-builtins.sh
```

## Architecture non-goals for v1.0

* No full AST unless a demonstrated requirement makes it necessary.
* No GUI, TUI, web server, IDE integration or LSP.
* No automatic source rewriting.
* No attempt to replace the official Second Life compiler.
* No unverified support claims for every simulator-specific extension.

## Reference sources

* LSL Portal: [https://wiki.secondlife.com/wiki/LSL_Portal](https://wiki.secondlife.com/wiki/LSL_Portal)
* Official LSL Reference: [https://create.secondlife.com/script/lsl-reference/](https://create.secondlife.com/script/lsl-reference/)
* Canonical data: [https://github.com/secondlife/lsl-definitions](https://github.com/secondlife/lsl-definitions)
* Pinned historical compiler grammar evidence: Sei-Lisa/LSL-compiler revision 62a75b11f084be6aa94cab4a5a57b39909c4dfa9. This is historical compiler evidence, not a guarantee of every current server runtime behavior.

## Update from merged PR #35 — 2026-11-20

The lexer accepts decimal and `0x`/`0X` hexadecimal integer literals using the existing integer token kind. Hex lexemes and source spans are preserved; `e`/`E` are hexadecimal digits. SEM011 and expression type inference interpret values in the 32-bit range as signed two's-complement integers. Leading zeros are allowed. Values above `0xFFFFFFFF` remain syntactically valid integer tokens but are unknown to the constant evaluator; they are not silently wrapped during hex parsing.

Merge commit: `8eb7fec0d4e98685290f02f9851d95d853aad213` — [PR #35](https://github.com/mindwork64/neolint/pull/35); post-merge CI run #267 passed.
