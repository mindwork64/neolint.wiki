# AST semantic analyzer

The AST semantic analyzer is the default semantic engine in v1.1.0. It analyzes the typed AST and does not reuse the Legacy token-walking rule implementation.

## Pass structure

The implementation is organized around reusable facts and scoped information:

1. Build a lexical ScopeTree from declarations and bindings.
2. Collect user function signatures and expression facts.
3. Collect direct call sites.
4. Run semantic rule families for declarations, calls, event signatures, types, assignments, components, unresolved names, state targets, jumps and returns.
5. Derive variable and parameter reads for usage diagnostics.
6. Build a bounded call graph for unreachable-function analysis.

## Diagnostic ownership

| Codes | Area |
| --- | --- |
| SEM001, SEM007, SEM020, SEM021 | Duplicate declarations, scope and namespace rules |
| SEM002–SEM006 | Built-in/event/user-function call checks |
| SEM008–SEM011 | Return and jump/control-flow checks |
| SEM012–SEM019 | Name resolution, deprecated calls, types and components |
| SEM022–SEM023 | State targets and discarded comparisons |
| SEM024–SEM026 | AST-only unused and unreachable-code lint rules |

Exact conditions and conservative boundaries are maintained in the [Diagnostic reference](Diagnostic-Reference).

## Reliability and conservative behavior

Some AST lint rules fail closed on malformed or incomplete input. In particular, SEM024–SEM026 are suppressed when parser recovery, error nodes, missing/unclosed bodies, lexical/preprocessor errors or bounded-analysis overflow make the analysis unreliable.

Unknown extension calls and unresolved values are not guessed. The analyzer prefers a missed warning over a false claim.

## Main source

- src/ast_semantic/mod.rs
- src/ast_semantic/scopes.rs
- src/ast_semantic/expressions.rs
- src/ast_semantic/calls.rs
- src/ast_semantic/flow.rs
- src/ast_semantic/usage.rs
- src/ast_semantic/rules/

See [Scope and type system](Scope-and-Type-System) and [Legacy semantic analyzer](Semantic-Analyzer).
