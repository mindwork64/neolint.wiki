# Architecture

## Current component graph

~~~mermaid
flowchart TB
    CLI[main.rs / CLI] --> CFG[LintConfig]
    CLI --> RUN[AnalysisRun]
    RUN --> UNIT[AnalysisUnit]
    UNIT --> SRC[SourceManager]
    SRC --> PREP[Identity or full preprocessor]
    PREP --> PS[PreparedSource + SourceMap]
    PS --> LEX[Shared lexer]
    LEX --> SEL{AnalysisEngine}
    SEL --> LEG[Legacy parser + semantics]
    SEL --> AST[Typed AST parser + AST semantics]
    SEL --> CMP[Compare: both engines]
    LEG --> RES[Diagnostic resolution]
    AST --> RES
    CMP --> RES
    RES --> OUT[Configuration, limits and output]
~~~

CLI process handling and language analysis are separated. Language rules live in the Rust library; the CLI parses arguments, loads configuration, constructs runs and renders output.

## Main layers

| Module | Responsibility |
| --- | --- |
| source/ | Analysis units, source identity, file loading, line indexes |
| preprocessor/ | Identity/full preparation, macros, includes and dialect behavior |
| lexer.rs | Shared tokenization |
| parser.rs / semantic.rs | Legacy syntax and token-based semantic implementation |
| ast/ | Typed AST data model and independent parser |
| ast_semantic/ | AST scopes, expressions, call graph, flow and rules |
| engine/ | Legacy/AST/Compare dispatch and differential fingerprints |
| diagnostic/ | Diagnostic provenance and prepared-to-original range resolution |
| pipeline.rs | Run and unit orchestration |

## Important invariants

- Each root input is an independent AnalysisUnit with its own source namespace and preprocessing state.
- PreparedSource and SourceMap are created together and belong to the same unit.
- Prepared-buffer spans are not original-file spans; they must be resolved through the owning SourceMap.
- Preprocessor diagnostics already carry original-file spans and bypass prepared-span mapping.
- The direct plain Legacy path is used only for explicit Legacy without preprocessing.
- Compare uses one prepared token stream and executes both engines against it.
- Unknown semantic facts stay unresolved rather than receiving guessed types.

## Compatibility policy

AST is the stable default. Legacy remains available and intentionally separate. It has not been removed or implicitly deprecated by v1.1.0.

See [Execution pipeline](Execution-Pipeline), [Preprocessor and source mapping](Preprocessor-and-Source-Mapping) and [Engine selection and Compare](Engine-Selection-and-Compare).
