# Execution pipeline

## Run flow

~~~mermaid
sequenceDiagram
    participant User
    participant CLI
    participant Run as AnalysisRun
    participant Unit as AnalysisUnit
    participant Prep as Preparation
    participant Lexer
    participant Engine
    participant Resolver
    User->>CLI: options and input paths
    CLI->>CLI: parse arguments / load LintConfig
    CLI->>Run: create run
    loop each root input
        Run->>Unit: create source unit
        Unit->>Prep: identity or full preparation
        Prep-->>Unit: PreparedSource + SourceMap
        Unit->>Lexer: tokenize selected source buffer
        Lexer->>Engine: tokens and lexical findings
        Engine->>Engine: Legacy, AST or Compare
        Engine-->>Resolver: engine findings
        Prep-->>Resolver: PRE findings in original coordinates
        Resolver-->>CLI: rendered diagnostics
    end
    CLI->>CLI: filter, cap and render
    CLI-->>User: human / JSON output and exit code
~~~

## Preparation selection

| Selection | Behavior |
| --- | --- |
| Default AST, preprocessing off | Identity preparation; bytes unchanged, source map created |
| Explicit --engine ast, preprocessing off | Identity preparation |
| Explicit --engine compare, preprocessing off | Identity preparation |
| Explicit --engine legacy, preprocessing off | Historical direct Legacy path; no prepared source/map |
| Any engine with --preprocess | Full preprocessing with selected dialect and include directories |
| Any engine with --dialect firestorm | Full Firestorm preprocessing |

Identity preparation is not preprocessing: it does not expand macros, include files or conditional blocks.

## Unit stages

1. Allocate a run identity and deterministic dense unit index.
2. Load the root source into its unit-owned SourceManager.
3. Select direct Legacy, identity preparation or full preprocessing.
4. Lex the selected source buffer once.
5. Dispatch tokens to the selected analysis engine.
6. Resolve prepared spans through the unit's SourceMap. PRE findings already point at original files.
7. Apply configured rule suppression and severity overrides, then enforce display bounds.
8. Render human or JSON v1 output.

## Exit codes

- 0: no remaining error-severity diagnostic.
- 1: at least one error-severity diagnostic remains.
- 2: CLI, configuration, input, read or preparation failure.
- 3: Compare found unmatched semantic findings, unless exit code 2 takes precedence.

## Invariants

A source span belongs to one analysis unit. A prepared span must not be interpreted as an original file range without the corresponding source map. Display suppression happens before rendered-diagnostic caps, so disabled findings do not consume the display budget.

See [Diagnostic model](Diagnostic-Model) and [Preprocessor and source mapping](Preprocessor-and-Source-Mapping).
