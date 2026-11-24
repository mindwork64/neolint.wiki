# Legacy parser

> This page documents the historical token-based parser only. It is not the default parser in v1.1.0.

The Legacy parser remains available for compatibility through --engine legacy. It consumes the shared lexer token stream and produces the historical syntax diagnostics. Its implementation is in src/parser.rs.

The stable default is the independent typed AST parser in src/ast/parser.rs. The AST parser preserves the common PARxxx syntax contract and adds AST001/AST002 safety diagnostics.

Compare mode runs the Legacy and AST engines over the same prepared token stream and reports semantic differences in the SEM001–SEM023 parity range.

See [AST parser](AST-Parser), [Engine selection and Compare](Engine-Selection-and-Compare) and [Execution pipeline](Execution-Pipeline).
