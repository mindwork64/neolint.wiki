# Overview

NeoLint is a deterministic, offline-by-default static analyzer for Linden Scripting Language (LSL). The current stable release is v1.3.0. The independent typed-AST engine is the default; the token-based Legacy engine remains available for compatibility, and Compare runs both engines to expose differences.

## Current analysis model

~~~text
root script (or one project-manifest entry)
  -> AnalysisRun / AnalysisUnit
  -> identity preparation OR full LSL / Firestorm preprocessing
  -> PreparedSource + SourceMap
  -> AST | Legacy | Compare
  -> source-map diagnostic rendering
  -> config filtering and bounded display
  -> human or JSON v1 output
~~~

A project manifest coordinates multiple roots but does not merge their globals, functions, states or symbol tables. Each root has independent preprocessing, parsing, semantic analysis and effective configuration.

## User-facing components

- **CLI** — lint individual scripts, directory trees, standard input and manifest-driven multi-script projects.
- **Language server** — neolint-lsp communicates through LSP over stdio and reuses the same Rust analysis API.
- **VS Code extension** — live diagnostics, hover, definition, context-aware completion and the safe SEM041 quick fix. It is distributed as a VSIX.

## Analysis coverage

- LSL lexer, parser, typed AST and semantic checks.
- Standard LSL and opt-in Firestorm preprocessing, macros and local includes.
- Runtime target profiles for Second Life and pinned OpenSim API catalogues.
- Lexical, syntax, preprocessor, semantic and lint diagnostics (see complete [Diagnostic Reference](Diagnostic-Reference)).
- Source maps, related locations, rule suppression, severity overrides and JSON v1.

## Boundaries

NeoLint is not the official compiler and does not guarantee simulator acceptance. Unknown extension APIs and unresolved types are treated conservatively. Cross-file include navigation and workspace-wide symbol indexing are not implemented in the current LSP; each root is analyzed independently. Incremental parsing/AST reuse is not implemented.

## Related pages

- [Architecture](Architecture)
- [Execution pipeline](Execution-Pipeline)
- [Engine selection and Compare](Engine-Selection-and-Compare)
- [Project model](Project-Model)
- [Language server and VS Code](Language-Server-and-VS-Code)
