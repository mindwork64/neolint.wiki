# Legacy parser error recovery

> This page describes recovery in the historical token-based parser. The AST parser has its own recovery implementation; see [AST parser](AST-Parser).

Recovery is delimiter-aware and designed to preserve later independent constructs.

## Boundaries

* **Top level** — skip balanced braces/parens/brackets until a type, `void`, `default`, or `state` at depth zero.
* **Event** — after a malformed handler header/body, skip balanced delimiters and stop at the containing state `}` or the next `identifier "("` at state depth.
* **Parameters** — stop at comma, `)`, `{`, `}`, or `;`; function/event callers then recover at their level.
* **Statement** — after a partial expression failure, synchronize at the enclosing `;` or `}` without crossing nested delimiters.
* **Arguments** — consume through a matching `)` when present; a top-level `;` not followed by `)` ends recovery so the next statement survives.
* **Conditions/returns/for lists** — synchronize at the relevant `)`, `;`, or statement boundary.

## Progress and EOF

Every loop consumes a token, returns, or reaches a boundary. The first EOF error suppresses subsequent missing-closing-token cascades for that parse. Recovery is heuristic for unbalanced outer braces; it does not reconstruct missing syntax.

## Tests

`Legacy parser unit tests` covers malformed handlers/functions/states, malformed arguments/expressions/lists/vectors, conditions/returns/for clauses, repeated malformed statements, and deep nesting. `tests/grammar_inventory.rs` covers cross-construct recovery and EOF cases.


For the AST parser, inspect src/ast/parser.rs and its dedicated parser tests. Do not assume the two recovery implementations share synchronization behavior.
