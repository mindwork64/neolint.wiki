# Overview

Neolint validates LSL source with a deliberately bounded pipeline:

```text
source -> lexer tokens -> syntax validation -> conservative semantic passes -> diagnostics
```

The library exposes three entry points: `lex`, `parse`, and `analyze`. The CLI adds configuration, file/directory/stdin input handling, human/JSON rendering, and exit-code policy.

## Scope

* Seven LSL value types: `integer`, `float`, `string`, `key`, `list`, `vector`, `rotation`.
* Global declarations and user functions; `default` and named states; canonical event handlers.
* Statements, expressions, assignments, casts, jumps, loops, and state changes.
* Stable `LEX`, `PAR`, and `SEM` diagnostic families.
* Deterministic, offline analysis using vendored built-in metadata.

## Non-goals

* A full AST or a compatibility-complete LSL compiler.
* Executing scripts or proving runtime behavior.
* Guessing type/value/API behavior that cannot be proven from tokens and metadata.
* GUI, IDE, LSP, web service, or autofix.
* Treating unknown simulator extensions as known LSL.

A clean lint result is not a guarantee that the official compiler or a simulator accepts the script.
