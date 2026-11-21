# Parser

`src/parser.rs` is a hand-written recursive-descent/parser state machine over tokens. It validates syntax but deliberately does not construct a full AST.

## Structure

`Parser` tracks `current`, emitted diagnostics, state/default ordering, and whether an EOF diagnostic has already been reported. `run` dispatches top-level declarations/states; helper methods parse parameters, blocks, statements, expressions, call suffixes, components, and delimiters.

## Grammar strategy

* Declarations and functions are distinguished by type/name/`(` lookahead.
* Statements cover blocks, empty statements, locals, expressions, `if/else`, `for`, `while`, `do-while`, `return`, `jump`, labels, and state changes.
* Expressions use precedence climbing. Assignment is right-associative; other binary operators use the verified LSL precedence table.
* Vector/rotation `<...>` parsing uses context and a precedence floor to avoid confusing relational operators.
* Assignment/increment targets are validated with token-range lvalue helpers.

## Diagnostics

`PAR001`, `PAR003`–`PAR014` are syntax errors. `PAR002` is intentionally unused. A missing token normally becomes `PAR007`; a missing expression is `PAR006` or `PAR005` depending on whether an operator was already consumed.

The parser is syntax-only: symbol resolution, typing, return reachability, and semantic state/event rules belong to `semantic.rs`.
