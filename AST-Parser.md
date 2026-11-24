# AST parser

The AST engine uses an independent recursive-descent parser over the shared lexer token stream. Its output is a typed AST in src/ast/node.rs, with explicit expression, statement, declaration, state and event nodes.

## Parser contract

- Ordinary syntax diagnostics retain the PARxxx codes used by the established syntax contract.
- Recovery is delimiter-aware and parser loops must always make progress.
- The parser is independent from the Legacy parser implementation.
- Firestorm syntax additions are controlled by AstParseOptions; selecting the Firestorm preprocessing profile alone does not enable every optional syntax extension.
- Recovered or malformed structures are represented conservatively; downstream rules must not assume a complete AST where parser diagnostics indicate damage.

## Resource safety

| Code | Meaning |
| --- | --- |
| AST001 | Maximum recursive nesting depth (256) exceeded. |
| AST002 | Bounded AST worker stack could not be created or terminated safely. |

AST001 is emitted once per parse invocation; the over-deep branch is skipped. AST002 is a safe failure: the parser returns an empty AST rather than retrying recursive parsing on the caller's stack.

## Main source

- src/ast/parser.rs — parser implementation.
- src/ast/node.rs — AST data model.
- src/ast/types.rs — typed operators and LSL types.
- src/ast/ext.rs — Firestorm extension nodes and parse options.
- tests/ast_parser.rs and tests/ast_firestorm.rs — parser behavior and boundaries.

For full grammar support boundaries, see [LSL support and diagnostics](LSL-support-and-diagnostics) and the repository [language support guide](https://github.com/mindwork64/neolint/blob/main/docs/language-support.md).
