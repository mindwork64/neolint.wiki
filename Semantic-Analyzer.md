# Legacy semantic analyzer

> This page documents the historical token-based semantic analyzer only. It is not the default semantic implementation in v1.1.0.

The Legacy semantic analyzer remains selectable with --engine legacy. It performs its semantic checks over the historical token/scope representation and is retained as an independently maintained compatibility path.

The default AST semantic analyzer operates on a typed AST and has separate scope, expression, call, flow and usage passes. SEM024–SEM026 exist only in AST.

Compare mode fingerprints common semantic diagnostics SEM001–SEM023; it does not merge both analyzers or compare the AST-only rules.

See [AST semantic analyzer](AST-Semantic-Analyzer), [Engine selection and Compare](Engine-Selection-and-Compare) and [Diagnostic reference](Diagnostic-Reference).
