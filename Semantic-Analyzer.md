# Semantic analyzer

`src/semantic.rs` is a collection of deterministic, bounded token-based passes. It is not a complete compiler symbol table and does not build an AST.

## Pass order

1. Duplicate global declarations (`SEM001`).
2. Build `ScopeModel`: block scopes, parameters, globals/locals, initializer ranges.
3. Explicit-cast checks (`SEM014`).
4. Variable initializer/assignment/compound/component checks (`SEM015`–`SEM018`).
5. Component reads (`SEM019`).
6. Built-in calls/arity/types (`SEM002`, `SEM004`), deprecation (`SEM013`).
7. User-function calls (`SEM005`, `SEM006`).
8. Explicit return checks (`SEM008`).
9. Jump labels/scopes (`SEM009`, `SEM010`).
10. Missing-return CFG (`SEM011`).
11. Event signatures (`SEM003`).
12. State topology/state-change checks (`SEM020`–`SEM022`).
13. Unresolved variable warnings (`SEM012`).
14. Discarded standalone comparisons (`SEM023`), including unbraced if/else/while/for/do bodies; conservative around conditions, calls, side effects, used results and syntax errors.

`ScopeModel` diagnostics are merged after construction; all other passes append to the same source-ordered vector.

## Conservative policy

Unknown extension functions and unknown extension event bodies are treated as environment-provided and skipped. Unknown types/values never become guessed diagnostics. Type inference covers proven literals, constants, casts, declarations, returns, and selected binary expressions only.

## Resource bounds

SEM011 skips a function if body tokens exceed 16,384, nodes exceed 4,096, edges exceed 8,192, or CFG depth exceeds 128. Constant condition evaluation is capped at 128 tokens and 64 nested levels. Invalid jump structures suppress SEM011 for that function to avoid cascades.
