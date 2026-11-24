# Repository structure

The current main branch uses the following layout:

~~~text
src/
  ast/                  typed AST nodes, types and recursive-descent parser
  ast_semantic/         AST scopes, facts, call graph, flow and rules
  diagnostic/           source-aware diagnostic resolution
  engine/               Legacy, AST and Compare dispatch
  preprocessor/         identity/full preparation, macros, includes, dialect
  source/               AnalysisUnit, SourceManager, SourceMap and indexes
  builtins.rs           builtin metadata lookup
  config.rs             lint configuration
  lexer.rs              shared tokenizer
  parser.rs             Legacy parser
  semantic.rs           Legacy semantic analyzer
  pipeline.rs            analysis run/unit orchestration
  main.rs                CLI argument handling and renderers
tests/                    integration and regression suites
scripts/                  repository maintenance and document checks
docs/                     canonical user and architecture documentation
bench/                    reproducible performance harness and evidence
.github/workflows/        CI and release automation
data/                     builtin/deprecated function metadata
~~~

## Important source ownership

- AST parsing belongs to src/ast/.
- AST semantic passes belong to src/ast_semantic/.
- The historical parser and semantic implementation remain in parser.rs and semantic.rs.
- Engine selection and differential behavior belong to engine/.
- Source identity and source mapping belong to source/.
- Preprocessing belongs to preprocessor/.
- The public API is assembled in lib.rs.

Do not infer current architecture from historical phase notes inside old commits. The current source tree and the top-level [repository docs](https://github.com/mindwork64/neolint/tree/main/docs) are authoritative.
