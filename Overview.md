# Overview

Neolint is a local static analyzer for Linden Scripting Language. In v1.1.0, the independent typed-AST engine is the default. The token-based Legacy engine remains available as a compatibility option, and Compare runs both engines to expose differences.

## Current analysis model

A root input is analyzed as an independent unit:

~~~text
root input
  -> SourceManager / AnalysisUnit
  -> identity preparation OR full LSL / Firestorm preprocessing
  -> PreparedSource + SourceMap (prepared paths)
  -> shared lexer
  -> AST | Legacy | Compare
  -> resolve findings to original source locations
  -> config filtering and display limits
  -> human or JSON v1 output
~~~

Preprocessing is optional. The default AST path uses identity preparation when preprocessing is disabled. Identity preparation preserves source bytes and creates source mapping; it does not expand macros or includes. Full preprocessing is enabled by --preprocess or --dialect firestorm.

## Engines

- **AST** — independent typed syntax tree and AST semantic passes; stable default.
- **Legacy** — historical token-based parser and semantic analyzer; available with --engine legacy.
- **Compare** — runs both implementations on the same prepared token stream and reports semantic differences. It is a maintainer tool, not a third merged analyzer.

Compare fingerprints SEM001–SEM023. AST-only SEM024–SEM026 are outside the parity comparison.

## Analysis coverage

- LSL lexer, declarations, expressions, statements, states and events.
- Standard LSL preprocessing, macros, conditionals and local includes.
- Firestorm preprocessing profile and separately gated syntax extensions.
- Lexical, syntax, preprocessor, semantic and lint diagnostics.
- Source maps for transformed input and original-file related locations.
- Rule suppression, severity overrides, human output and JSON v1.

## Boundaries

Neolint is not the official compiler and does not guarantee simulator acceptance. Unknown extension APIs and unresolved types are treated conservatively rather than guessed. Network includes, GUI, autofix, incremental analysis and runtime simulation are outside the current product scope.

## Related pages

- [Architecture](Architecture)
- [Execution pipeline](Execution-Pipeline)
- [Engine selection and Compare](Engine-Selection-and-Compare)
- [AST parser](AST-Parser)
- [AST semantic analyzer](AST-Semantic-Analyzer)
- [Legacy parser](Parser)
- [Legacy semantic analyzer](Semantic-Analyzer)
