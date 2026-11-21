# Diagnostic reference

This catalogue is derived from the current source and tests. Severity is the default before configuration. There is intentionally no `PAR002`.

## Lexical

| Code | Severity / kind | Condition | Tests / boundary |
| --- | --- | --- | --- |
| `LEX000` | error / lexical | Unsupported character outside comments/strings. | `src/lexer.rs::tests`; ASCII-only identifiers. |
| `LEX001` | error / lexical | Unterminated string literal. | `src/lexer.rs::tests`; points at opening quote. |
| `LEX002` | error / lexical | Unterminated block comment. | `src/lexer.rs::tests`. |

## Parser

All parser diagnostics are errors with kind `syntax`.

| Code | Condition | Tests |
| --- | --- | --- |
| `PAR001` | Expected global declaration or state definition. | `src/parser.rs::tests` |
| `PAR003` | Expected parameter type. | parser/grammar tests |
| `PAR004` | Expected event handler inside state. | parser/grammar tests |
| `PAR005` | Missing expression after binary operator. | parser tests; one primary diagnostic |
| `PAR006` | Expected expression, including empty `for` condition. | parser/grammar tests |
| `PAR007` | Required token missing/unexpected. | parser tests |
| `PAR008` | Typed declaration in `for` initializer. | parser tests |
| `PAR009` | Global declaration after state definitions. | parser tests |
| `PAR010` | Invalid assignment target. | parser tests |
| `PAR011` | Invalid increment/decrement target. | parser tests |
| `PAR012` | Component access on a non-variable. | parser/vector tests |
| `PAR013` | Missing/out-of-order `default` state. | parser tests |
| `PAR014` | Duplicate `default` state. | parser tests |

Recovery behavior: [Parser error recovery](Parser-Error-Recovery). Parser diagnostics do not require an AST.

## Semantic and lint

| Code | Default | Condition | Important boundary/tests |
| --- | --- | --- | --- |
| `SEM001` | error / semantic | Duplicate top-level variable/function name. | `src/semantic.rs::tests` |
| `SEM002` | error / semantic | Wrong argument count for canonical built-in. | metadata-driven |
| `SEM003` | error / semantic | Wrong parameter count/type for canonical event. | event signatures |
| `SEM004` | error / semantic | Provable built-in argument type mismatch. | unresolved types skipped |
| `SEM005` | error / semantic | Wrong user-function argument count. | — |
| `SEM006` | error / semantic | Provable user-function argument type mismatch. | unresolved RHS skipped |
| `SEM007` | error / semantic | Duplicate declaration in one lexical scope/parameter. | nested shadowing allowed |
| `SEM008` | error / semantic | Explicit return presence/type mismatch. | explicit returns only |
| `SEM009` | error / semantic | Duplicate jump label in one function/event. | labels per code scope |
| `SEM010` | error / semantic | Missing jump target or jump into child scope. | inaccessible nested labels |
| `SEM011` | error / semantic | Value-returning function may fall through without return. | bounded CFG; see [SEM011](Control-Flow-SEM011) |
| `SEM012` | warning / semantic | Unresolved variable reference in ordinary context. | unknown extension calls/events skipped |
| `SEM013` | warning / lint | Call to canonical deprecated built-in. | SLua-only metadata excluded |
| `SEM014` | error / semantic | Unsupported explicit cast for known types. | unknown source type skipped |
| `SEM015` | error / semantic | Incompatible global/local initializer type. | integer→float, string→key allowed |
| `SEM016` | error / semantic | Incompatible plain assignment type. | compound/component separate |
| `SEM017` | error / semantic | Unsupported arithmetic compound assignment operands/result. | unknown RHS skipped |
| `SEM018` | error / semantic | Invalid vector/rotation component write or type. | unknown base skipped |
| `SEM019` | error / semantic | Invalid vector/rotation component read. | writes are SEM018 |
| `SEM020` | error / semantic | Duplicate canonical event handler in one state. | unknown extension events ignored |
| `SEM021` | error / semantic | Duplicate named state or state/global/function/built-in collision. | god-only built-ins excluded; `default` is PAR014 |
| `SEM022` | error / semantic | Undefined state target in known event handler. | function state changes/unknown event bodies skipped |
| `SEM023` | warning / lint | Standalone comparison expression result is discarded. | standalone statements including unbraced control bodies; conditions, calls/side effects and syntax errors skipped |

## Source and tests

* Lexer/parser: [`src/lexer.rs`](https://github.com/mindwork64/neolint/blob/main/src/lexer.rs), [`src/parser.rs`](https://github.com/mindwork64/neolint/blob/main/src/parser.rs).
* Semantic: [`src/semantic.rs`](https://github.com/mindwork64/neolint/blob/main/src/semantic.rs).
* Integration: `tests/cli.rs`, `tests/corpus.rs`, `tests/grammar_inventory.rs`, `tests/state_change_contexts.rs`, `tests/vector_literal_contexts.rs`.
* User-facing explanations and examples: repository `docs/diagnostics.md`.
